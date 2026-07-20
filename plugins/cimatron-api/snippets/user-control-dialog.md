This is a **caveat / anti-pattern** reference for Cimatron's `IUserControlDialog` (`interop.CimBaseAPI`). It has **no scaffold agent** — it exists to stop plugin authors from sinking time into a surface that does not work for managed controls. If a user asks for a "custom dialog hosting my WinForms/WPF control", point them here and steer them to `Window.ShowDialog()`.

Derived from the `DesignApiPlayground` `commands/UserControlDialogCommand.cs` + `hosted/DialogHostControl.cs` investigation (runtime-confirmed in Cimatron 2026, 2026-06-25).

## Verdict: do not use `IUserControlDialog` for a .NET control

`IUserControlDialog.SetControl(progId, dataPile)` returns **`E_FAIL`** for a managed (.NET WinForms) control **even when the control is fully ActiveX-registered** — the `Control` subkey, the `CATID_Control` implemented-category, `MiscStatus = 131473`, and `ThreadingModel = Both` were all written (verified present in HKCR) and `SetControl` still failed. `SetControl` needs a control that genuinely implements the OLE embedding interfaces (`IOleObject` / `IOleControl` / `IOleInPlaceObject` …) at runtime; registry marking alone isn't enough, and a plain .NET `UserControl` doesn't provide them for Cimatron's host. **No shipped Cimatron plugin uses `UserControlDialog` at all.** It is a legacy ActiveX/OCX surface.

**Use instead:** a standard WPF or WinForms `Window` / `Form` shown with `ShowDialog()` from the command's `OnCommand()`. This is what the other plugins in the ecosystem do for custom dialogs, and it has none of the COM-registration or OLE-embedding requirements.

```csharp
public bool OnCommand()
{
    try
    {
        using (var dlg = new MyDialogForm())   // a plain WinForms Form / WPF Window
        {
            dlg.ShowDialog();
        }
        return true;
    }
    catch (Exception ex)
    {
        Logger.LogException(ex, "MyDialog command failed");
        return false;
    }
}
```

(If you need a *persistent docked* panel rather than a transient dialog, that's a different surface — an external pane — and it **does** work; see `external-pane.md`.)

## What the API looks like (for recognition only — not a recommendation)

If you encounter existing code using it, this is the shape. `IUserControlDialog` / `UserControlDialog` / `ECoordinateMapping` are in `interop.CimBaseAPI`; the interaction is created on the document sink.

```csharp
var sink = (interop.CimBaseAPI.IInteractionSink)doc;
var dlg = (interop.CimBaseAPI.UserControlDialog)sink.CreateInteraction(
    interop.CimBaseAPI.InteractionType.cmUserControlDialog);

dlg.OnClose += () => Logger.LogInfo("UserControlDialog: OnClose fired.");
dlg.OnHelp  += () => Logger.LogInfo("UserControlDialog: OnHelp fired.");

dlg.Title = "My Dialog";
dlg.CoordinateMapping = interop.CimBaseAPI.ECoordinateMapping.cmCimatronWnd;
dlg.ControlWidth = 360;
dlg.ControlHeight = 220;
dlg.Titlebar = 1;
dlg.SetControl("MyNamespace.MyControl", null);   // <-- returns E_FAIL for a managed control
dlg.Create();
```

`InteractionType.cmUserControlDialog` = 3. Members: `SetControl(string iControl, IDataPile)`, `Create()`, `Close()`; properties `CoordinateMapping`, `Title`, `ControlXPos/YPos/Width/Height`, `XPos/YPos`, `Titlebar`; events `OnClose()`, `OnHelp()`.

## Why it goes wrong

| Symptom | Cause | What to do instead |
|---|---|---|
| `SetControl` returns `E_FAIL` | Passed a managed .NET control; it lacks the OLE embedding interfaces the host needs at runtime | Use `Window.ShowDialog()` — don't pursue `SetControl` |
| `E_FAIL` persists after regasm | regasm makes the type COM-creatable but doesn't make a .NET control a real ActiveX/OCX | Same — the ActiveX registry marking isn't sufficient; abandon this surface |
| Dialog needs a persistent dock, not a modal | Wrong surface | Use an external pane (`external-pane.md`) |
