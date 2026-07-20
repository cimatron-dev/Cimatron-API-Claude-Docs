This is the canonical Cimatron **External Pane** (docked side pane) snippet. It is loaded by the `external-pane-scaffold` agent verbatim when adding a docked pane to a plugin. Edit here, not in the agent.

Derived from the verified working `DesignApiPlayground` external-pane surface — `pane/PlaygroundExternalPane.cs`, `hosted/PaneHostControl.cs`, `commands/ExternalPaneToggleCommand.cs` (runtime-confirmed in Cimatron 2026 across three passes; enum values ildasm-verified 2026-06-25). The hard-won findings below are the reason this works where a naïve attempt silently fails — do **not** simplify them out. The two that cost the most time: `GetApplicationMode()` **must** return `UserControlPane` (not `Part`) or the pane can't be hidden, and the hosted control **must** be COM-registered with `regasm` or Cimatron can't instantiate it.

## When to use

An external pane is a **persistent docked panel** (left/right/top/bottom) hosting a WinForms `UserControl` that stays up while the user keeps working — like the shipped Copilot/Grouping panes. Use it for a companion UI (a live info panel, a tool palette) that outlives a single command. For a **transient** dialog, do **not** use `IUserControlDialog` (see `user-control-dialog.md` — it's a dead end for managed controls); use a WPF/WinForms `Window.ShowDialog()`.

## The three pieces

An external pane needs three cooperating classes plus registration:

1. **`IExternalPane` implementation** — metadata Cimatron reads to place the pane. `GetControl()` returns the **ProgID** of the hosted control.
2. **A hosted WinForms `UserControl`** — `[ComVisible]` / `[Guid]` / `[ProgId]`, COM-instantiated by Cimatron from that ProgID.
3. **A toggle command** — drives `IExternalPaneManager` (from the application) to show/hide the pane.

### 1. The `IExternalPane` implementation

`IExternalPane`, `InitialPanePosition`, and `ApplicationMode` live in `interop.CimServicesAPI`. Cimatron COM-instantiates this class, so it is `[ComVisible(true)]` with a fixed `[Guid]`.

```csharp
using System.Runtime.InteropServices;
using interop.CimServicesAPI;

namespace <YourNamespace>
{
    [ComVisible(true)]
    [Guid("<fresh-guid>")]
    public class <Pane>ExternalPane : IExternalPane
    {
        public const string PaneDisplayName = "<Display Name>";
        // ProgID of the hosted control — MUST match the host control's [ProgId] exactly.
        public const string PaneControlTypeName = "<YourNamespace>.<Pane>HostControl";

        public string GetControl()  => PaneControlTypeName;   // ProgID Cimatron creates
        public string GetPaneName() => PaneDisplayName;

        public InitialPanePosition GetInitialPanePosition() => InitialPanePosition.cmRightPane;
        public int GetInitialWidth()  => 260;
        public int GetInitialHeight() => 600;

        // MUST be UserControlPane (4), NOT Part (0). In Part mode Cimatron owns the
        // pane's visibility (auto-shows it and IGNORES ClosePane), so the toggle can't
        // hide it. UserControlPane hands visibility to IExternalPaneManager — the mode
        // both shipped panes (CimatronCopilotReg, GroupingPaneReg) use.
        public ApplicationMode GetApplicationMode() => ApplicationMode.UserControlPane;
    }
}
```

### 2. The hosted WinForms UserControl

`[ComVisible]` + `[Guid]` + `[ProgId]`. The `[ProgId]` string **must** equal `PaneControlTypeName` above. A plain, unregistered `.NET` control cannot be created by Cimatron — this must be regasm-registered (see registration below).

```csharp
using System.Runtime.InteropServices;
using System.Windows.Forms;

namespace <YourNamespace>
{
    [ComVisible(true)]
    [Guid("<fresh-guid>")]
    [ProgId("<YourNamespace>.<Pane>HostControl")]
    public class <Pane>HostControl : UserControl
    {
        public <Pane>HostControl()
        {
            Dock = DockStyle.Fill;
            // TODO: build the panel UI (labels, buttons, etc.).
        }
    }
}
```

### 3. The toggle command

Get `IExternalPaneManager` from the application (`interop.CimAppAccess.IApplication.GetExternalPaneManager()`). **Key everything off the control name** (the `GetControl()` value, e.g. `"yournamespace.panehostcontrol"`) — the manager keys on the control name, **not** the display name, and `GetExternalPaneNames()` may report it lower-cased, so match case-insensitively and use the exact string Cimatron reports.

```csharp
using System;
using System.Collections;
using System.Collections.Generic;

// With the pane in UserControlPane mode it is NOT auto-shown at startup — the command
// owns visibility. Start hidden and TRACK state ourselves: IExternalPaneManager.IsVisible
// is unreliable (returns false while the pane is visibly docked), so never drive the
// toggle off it.
private static bool mShown = false;

public bool OnCommand()
{
    try
    {
        var appProvider = new interop.CimServicesAPI.CimApplicationProvider();
        object appObj = appProvider.GetApplication();
        var mgr = ((interop.CimAppAccess.IApplication)appObj).GetExternalPaneManager();

        // Resolve the exact registered key from what Cimatron reports.
        var known = ToStringList(mgr.GetExternalPaneNames());
        string key = <Pane>ExternalPane.PaneControlTypeName;
        string match = known.Find(n => string.Equals(n, key, StringComparison.OrdinalIgnoreCase));
        if (match != null)
            key = match;
        else
            Logger.LogWarning($"Pane '{key}' not registered — is the DLL regasm-registered and " +
                "loaded via the Cimatron Control Panel 'Reset All'?");

        // Mirror the shipped Copilot pane: show = CreatePane + ShowCreatedPane; hide = ClosePane.
        // The installed 2026.0 interop has NO HidePane/ShowPane (documented but absent).
        if (mShown)
        {
            mgr.ClosePane(key);
            mShown = false;
        }
        else
        {
            try { mgr.CreatePane(key); }
            catch (Exception ex) { Logger.LogException(ex, "CreatePane threw (may already exist)"); }
            mgr.ShowCreatedPane(key);
            mShown = true;
        }
        return true;
    }
    catch (Exception ex)
    {
        Logger.LogException(ex, "Toggle Pane command failed");
        return false;
    }
}

private static List<string> ToStringList(object namesObj)
{
    var result = new List<string>();
    if (namesObj == null) return result;
    if (namesObj is string s) { result.Add(s); return result; }
    if (namesObj is IEnumerable en) { foreach (var o in en) result.Add(o == null ? "null" : o.ToString()); return result; }
    result.Add(namesObj.ToString());
    return result;
}
```

## Registration (the part `dotnet build` won't do for you)

Three registration steps, all required:

1. **COM-register the DLL with `regasm /codebase`.** `dotnet build` does **not** honor `<RegisterForComInterop>` reliably for SDK-style net48, so add a post-build target to the csproj. This writes to HKCR and needs an **elevated** build:

   ```xml
   <Target Name="RegisterForCom" AfterTargets="Build" Condition="'$(OS)' == 'Windows_NT'">
     <Exec Command="&quot;$(WinDir)\Microsoft.NET\Framework64\v4.0.30319\RegAsm.exe&quot; &quot;$(TargetPath)&quot; /codebase"
           ContinueOnError="true" />
   </Target>
   ```

   `ContinueOnError="true"` so a non-elevated compile-check fails this step harmlessly. The pane control needs only plain regasm (unlike the UserControlDialog dead end, no ActiveX `Control` key is required for a pane).

2. **Add the `[External Pane]` entry to `ExternalCommands.ini`** (`C:\ProgramData\Cimatron\Cimatron\2026.0\Data\ExternalCommands.ini`), alongside the `[Plugin Ext Commands]` line for the toggle command's plugin:

   ```ini
   [Plugin Ext Commands]
   <YourNamespace>.<Pane>TogglePlugin=<YourNamespace>.<Pane>TogglePlugin@1

   [External Pane]
   <YourNamespace>.<Pane>ExternalPane=<YourNamespace>.<Pane>ExternalPane@1
   ```

3. **Load it via the Cimatron Control Panel "Reset All" command.** A new or changed pane is **not** picked up by a plain relaunch — run "Reset All" after the elevated build.

## Why it goes wrong

| Symptom | Cause | Fix baked into the snippet |
|---|---|---|
| Pane shows but **can't be hidden** (`ClosePane` ignored) | `GetApplicationMode()` returned `Part` — Cimatron owns visibility in Part mode | Return `ApplicationMode.UserControlPane` (4) |
| `GetExternalPaneNames()` doesn't list the pane; `CreatePane`/`IsVisible` throw "Wrong name" | DLL not COM-registered, or not loaded | `regasm /codebase` (elevated) + Control-Panel "Reset All" |
| Pane never appears even though it's registered | Keyed off the display name, or wrong casing | Key off the **control name** (`GetControl()`), matched case-insensitively against `GetExternalPaneNames()` |
| Toggle logic flips wrong (thinks shown when hidden) | Drove the toggle off `IsVisible`, which is unreliable | Track `mShown` yourself, seeded `false` (UserControlPane panes start hidden) |
| `CS...: no 'HidePane'/'ShowPane'` | Used methods the docs list but the shipped 2026.0 interop lacks | Hide = `ClosePane`; show = `CreatePane` + `ShowCreatedPane` |
| Cimatron can't create the host control | Plain `.NET` `UserControl` with no COM attributes / registration | `[ComVisible]` + `[Guid]` + `[ProgId]` (ProgId == `GetControl()`), regasm-registered |
| Changes to the pane don't take effect | Relaunched instead of resetting | Control-Panel "Reset All" after each elevated build |

## Enum & manager members (ildasm-verified, 2026.0)

- `InitialPanePosition`: `cmLeftPane` = 0, `cmRightPane` = 1, `cmTopPane` = 2, `cmBottomPane` = 3.
- `ApplicationMode`: `Part` = 0, `Assembly` = 1, `NC` = 2, `Drafting` = 3, `UserControlPane` = 4.
- `IExternalPane` (in `interop.CimServicesAPI`): `GetControl()`, `GetPaneName()`, `GetInitialPanePosition()`, `GetInitialWidth()`, `GetInitialHeight()`, `GetApplicationMode()`.
- `IExternalPaneManager` (from `interop.CimAppAccess.IApplication.GetExternalPaneManager()`), all keyed by control name: `GetExternalPaneNames()`, `CreatePane(name)`, `ShowCreatedPane(name)`, `ClosePane(name)`, `IsVisible(name)` (unreliable), `IsAutoHide(name)`, `AutoHidePane(name)`, `ShowAutoHiddenPane(name)`, `GetCurrentDimensions(name)`. There is **no** `HidePane`/`ShowPane`/`ViewPane`/`IsHidden` in the shipped DLLs.

## References the project needs

- `interop.CimServicesAPI` — `IExternalPane`, `InitialPanePosition`, `ApplicationMode`, `CimApplicationProvider` (usually already referenced).
- `interop.CimAppAccess` — `IApplication.GetExternalPaneManager()` → `IExternalPaneManager`. **Add this reference if the project doesn't have it** (`HintPath` `$(CimatronRootPath)interop.CimAppAccess.dll`, `EmbedInteropTypes=True`).
- `System.Windows.Forms` + `System.Drawing` for the host control.

## Variable names this snippet uses

| Name | Type | Role |
|---|---|---|
| `mgr` | `interop.CimAppAccess.IExternalPaneManager` | The pane manager from the application. Drives show/hide. |
| `key` | `string` | The registered control name (from `GetExternalPaneNames()`), used for every manager call. |
| `mShown` | `bool` (static) | Tracked visibility — the source of truth, since `IsVisible` is unreliable. |
| `PaneControlTypeName` | `const string` | The ProgID, shared between the `IExternalPane` (via `GetControl()`) and the host control's `[ProgId]`. |

`Logger.LogInfo` / `LogException` / `LogWarning` are the project's helpers — mirror whatever the host plugin uses.
