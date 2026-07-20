This is the canonical Cimatron **SP figure** (Screen-Prompt control) build-and-dispatch snippet. It is loaded by the `sp-figure-builder` agent when adding SP controls to a Feature Guide stage. Edit here, not in the agent.

Derived from the verified working `DesignApiPlayground/helpers/SpFigureController.cs` + `commands/FeatureGuideSpCommand.cs` (runtime-confirmed in Cimatron 2026; `SPControlType` / `T_SPEventType` values ildasm-verified against the shipped `interop.CimServicesAPI.dll`, 2026-06-25). This snippet shows the **standalone `+=` event style** — the SPManager coclass implements `_ISPEvents_Event`, so `spm.OnEvent += handler;` delivers the callback with no connection-point plumbing. The alternative — wiring `_ISPEvents` on a shared Feature-Guide events class via `IConnectionPointContainer.Advise` (GUID `4583B016-72A5-4A99-BF9E-49F22BA6B208`) — lives in `feature-guide-wiring.md`; both work, pick one per project.

## When to use

SP figures are panel-level controls — a numeric spinner, a text field, a push button — owned by an `SPManager` and surfaced while a Feature Guide stage is active. Use this snippet to build the figures when a stage is entered and to dispatch their events. For the surrounding Feature Guide plumbing, see `feature-guide-wiring.md` / `feature-guide-scaffold`.

The three control types (the only three the standard pattern uses):

| `SPControlType` (value) | Concrete control | Key properties |
|---|---|---|
| `cmSPValueButton` (2) | `SPValueButton` | `Text` (printf format, e.g. `"Value = %.3f"`), `Value` (double), `IsSpin` (0/1), `SpinStep` (double) |
| `cmSPStringValueButton` (1) | `SPStringValueButton` | `Text` (label), `Value` (string) |
| `cmSPButton` (5) | `SPButton` | `Text` |

## Building the figures

Create the SPManager on the **document** interaction sink (SP figures belong to a doc-level interaction), wire `OnEvent`, then build each figure: `CreateFigure(group, hasAttachment, deletable, hideShow)` → `AddControl(SPControlType)` (cast to the concrete type) → set properties → `AddFigure`. Capture each `SPFigure.Id` — that is how you tell which control fired in `OnEvent`.

All types live in `interop.CimServicesAPI`. This snippet assumes `using interop.CimServicesAPI;`.

```csharp
// One-time, at the command entry point (SPManager is a doc-level interaction):
var spSink = (interop.CimServicesAPI.IInteractionSink)doc;   // doc is interop.CimBaseAPI.ICimDocument
var spm = (SPManager)spSink.CreateInteraction(InteractionType.cmSPManager);
var controller = new SpFigureController(spm);                // ctor wires spm.OnEvent += ...
```

```csharp
public class SpFigureController
{
    private readonly SPManager mSpm;
    private bool mBuilt;

    private short mValueFigId = -1;
    private short mStringFigId = -1;
    private short mButtonFigId = -1;

    private SPValueButton mValueCtrl;
    private SPStringValueButton mStringCtrl;
    private SPButton mButtonCtrl;

    public SpFigureController(SPManager spm)
    {
        mSpm = spm;
        mSpm.OnEvent += OnSpEvent;   // += style: no IConnectionPointContainer.Advise
    }

    // Call from the stage's Pressed/OnPressed hook. Builds once, then shows the panel.
    // CreateFigure(iGroupID, iHasAttachment, iDeletable, iHideShow) — first arg is int16.
    public void BuildAndShow()
    {
        try
        {
            if (!mBuilt)
            {
                SPFigure valueFig = mSpm.CreateFigure(1, 0, 1, 0);
                mValueCtrl = (SPValueButton)valueFig.AddControl(SPControlType.cmSPValueButton);
                mValueCtrl.Text = "Value = %.3f";   // printf: %f is replaced by Value
                mValueCtrl.Value = 100.0;
                mValueCtrl.IsSpin = 1;
                mValueCtrl.SpinStep = 20.0;
                mSpm.AddFigure(valueFig);
                mValueFigId = valueFig.Id;

                SPFigure stringFig = mSpm.CreateFigure(2, 0, 1, 0);
                mStringCtrl = (SPStringValueButton)stringFig.AddControl(SPControlType.cmSPStringValueButton);
                mStringCtrl.Text = "Name";
                mStringCtrl.Value = "hello";
                mSpm.AddFigure(stringFig);
                mStringFigId = stringFig.Id;

                SPFigure buttonFig = mSpm.CreateFigure(3, 0, 1, 0);
                mButtonCtrl = (SPButton)buttonFig.AddControl(SPControlType.cmSPButton);
                mButtonCtrl.Text = "Click me";
                mSpm.AddFigure(buttonFig);
                mButtonFigId = buttonFig.Id;

                mBuilt = true;
            }

            mSpm.Show(1);   // idempotent; call every time the stage is entered
        }
        catch (Exception ex)
        {
            Logger.LogException(ex, "SpFigureController.BuildAndShow failed");
        }
    }

    public void Teardown()
    {
        try { mSpm.DeActivate(); }
        catch (Exception ex) { Logger.LogException(ex, "SpFigureController.Teardown failed"); }
    }
}
```

## Dispatching events

`OnEvent(SPFigure figure, ISPControl control, T_SPEventType eventType, object value)` fires for every SP interaction. **Dispatch by `figure.Id`** — figure IDs are runtime-assigned, so match against the IDs you captured at build time, never a hard-coded number. Then cast `control` to the concrete type to read its `Value`.

```csharp
private void OnSpEvent(SPFigure figure, ISPControl control, T_SPEventType eventType, object value)
{
    try
    {
        short id = figure != null ? figure.Id : (short)-1;
        // eventType distinguishes activation from commit; value is null on cmSPButtonPressed.

        if (id == mValueFigId)
        {
            double v = ((SPValueButton)control).Value;
            if (mButtonCtrl != null) mButtonCtrl.Text = $"Apply ({v:F3})";
        }
        else if (id == mStringFigId)
        {
            string s = ((SPStringValueButton)control).Value;
        }
        else if (id == mButtonFigId)
        {
            // SPButton: no Value to read — identity is the figure id.
        }
    }
    catch (Exception ex)
    {
        Logger.LogException(ex, "SpFigureController.OnSpEvent failed");
    }
}
```

## Event semantics (observed at runtime, 2026.0)

`T_SPEventType` has **only two** members in the shipped 2026.0 interop (ildasm-verified — the SDK docs list others like `cmSPClicked`/`cmSPActivated`/`cmSPDeactivated`, but those are **not** in the shipped enum and will not compile):

| `T_SPEventType` (value) | Fires for | Meaning | `value` (the `object` arg) |
|---|---|---|---|
| `cmSPButtonPressed` (1) | **all** control types | control activated (fires first on any click) | `null` |
| `cmSPValueChanged` (2) | value / string controls only | the edit was committed | the new value |

So clicking any SP control fires `cmSPButtonPressed`; value and string controls **also** fire `cmSPValueChanged` when the edit commits. `SPButton` fires only `cmSPButtonPressed`. Because of this:

- **Buttons-only stage:** don't filter on `eventType` — dispatch purely by `figure.Id`. (Filtering on `cmSPValueChanged` silently drops button clicks — the most common "my button does nothing" bug.)
- **Value/string-only stage:** filter on `cmSPValueChanged` to react on commit.
- **Mixed stage:** branch on `eventType`, then discriminate by `figure.Id`.

## Why it goes wrong

| Symptom | Cause | Fix |
|---|---|---|
| Control renders but `OnEvent` never fires | Forgot `spm.OnEvent += handler` (or Advised the wrong GUID in the FG-events variant) | Wire `OnEvent` before showing figures |
| `SPButton` click does nothing | Filtered `OnEvent` on `cmSPValueChanged` only | Buttons fire `cmSPButtonPressed`; dispatch by `figure.Id`, don't require `cmSPValueChanged` |
| `CS0117: 'T_SPEventType' has no 'cmSPClicked'` | Used an event-type name from the docs that isn't in the shipped enum | Only `cmSPButtonPressed` and `cmSPValueChanged` exist in 2026.0 |
| Figures pile up when re-entering the stage | Rebuilt figures on every `OnPressed` | Guard the build behind `mBuilt`; keep `Show(1)` outside the guard so the panel re-shows |
| Figures created but never visible | Missing `spm.Show(1)` | Call `Show(1)` after building |
| `InvalidCastException` reading a value in `OnEvent` | Cast `control` to the wrong concrete type | Match the concrete type to the figure id you captured at build |
| Events stop after the command method returns | The controller/SPManager got GC'd while the interaction was still live | Root the controller + SPManager (session-roots holder or a field) until the stage/FG ends |

## Variable names this snippet uses

| Name | Type | Role |
|---|---|---|
| `spm` / `mSpm` | `interop.CimServicesAPI.SPManager` | The SP interaction. Created on the **document** sink. |
| `m<Kind>FigId` | `short` | The runtime `SPFigure.Id` captured at build — the dispatch key in `OnEvent`. |
| `m<Kind>Ctrl` | `SPValueButton` / `SPStringValueButton` / `SPButton` | The concrete controls, kept so `OnEvent` can read/update them. |
| `mBuilt` | `bool` | Build-once guard so re-entering the stage doesn't duplicate figures. |

`Logger.LogInfo` / `LogException` are the project's helpers — mirror whatever the host plugin uses.
