This is the canonical Cimatron **GuideBar** snippet. It is loaded by the `guide-bar-scaffold` agent verbatim when adding a standalone guide bar to a plugin. Edit here, not in the agent.

Derived from the verified working `DesignApiPlayground/commands/GuideBarCommand.cs` implementation (runtime-confirmed in Cimatron 2026, enum values ildasm-verified 2026-06-25). The two load-bearing findings are baked in and must not be simplified out: the GuideBar interaction is created on the **application** sink (not a document), and the guide name is **session-global** so you build the bar once and toggle it thereafter.

## When to use

A GuideBar is a standalone, app-level horizontal step/action bar — a row of buttons Cimatron docks at the top of the graphics window, independent of any Feature Guide. Use it for a lightweight "do X, then Y" action strip that is **not** tied to a single interactive command's property panel. If you need a multi-stage property panel with Ok/Cancel/Apply and per-stage UI, that's a Feature Guide — use `feature-guide-scaffold` instead.

Buttons have two types: a **Father** (`cmGBFather`, a top-level entry) and a **Child** (`cmGBChild`, nested under the current father). Each button raises `OnPressed` as a plain `+=` .NET event.

## How it works

1. Get the application, cast it to `interop.CimServicesAPI.IInteractionSink` — the GuideBar interaction is **app-level**, so it is created on the *application*, not on a document. (Contrast with a Feature Guide / SPManager, which are created on the document sink.)
2. `CreateInteraction(InteractionType.cmGuideBar)` → cast to `GuideBar`.
3. For each button: `CreateButton()`, set `Id` / `Text` / `Tooltip` / `Type`, wire `OnPressed +=`.
4. **`Create("name")` first, then `AddButton(...)` per button** — this order matches the SDK example.
5. `Activate()` then `Show()`.

## The recipe

`GuideBar`, `GuideBarButton`, `GuideBarBtnType`, `IInteractionSink`, and `InteractionType` all live in `interop.CimServicesAPI`. This snippet assumes `using interop.CimServicesAPI;` at the top; if the file also imports `interop.CimBaseAPI` / `interop.CimMdlrAPI`, alias `InteractionType`/`IInteractionSink` per the project's CLAUDE.md.

```csharp
// The GuideBar name is registered globally for the session: a second
// Create("DapGuideBar") throws "The guide name already exists". So build the bar
// once, keep the handle static, and toggle visibility on later clicks.
private static GuideBar mGuideBar;
private static bool mCreated;

public bool OnCommand()
{
    try
    {
        if (!mCreated)
        {
            var appProvider = new interop.CimServicesAPI.CimApplicationProvider();
            object appObj = appProvider.GetApplication();

            // App-level UI: create the interaction on the APPLICATION sink, not a doc.
            var sink = (interop.CimServicesAPI.IInteractionSink)appObj;
            mGuideBar = (GuideBar)sink.CreateInteraction(InteractionType.cmGuideBar);

            GuideBarButton startBtn = mGuideBar.CreateButton();
            startBtn.Id = 1001;
            startBtn.Text = "Start";
            startBtn.Tooltip = "Father button (top-level)";
            startBtn.Type = GuideBarBtnType.cmGBFather;
            startBtn.OnPressed += () => Logger.LogInfo("GuideBarButton 1001 (Start) pressed.");

            GuideBarButton stepBtn = mGuideBar.CreateButton();
            stepBtn.Id = 1002;
            stepBtn.Text = "Step";
            stepBtn.Tooltip = "Child button";
            stepBtn.Type = GuideBarBtnType.cmGBChild;
            stepBtn.OnPressed += () => Logger.LogInfo("GuideBarButton 1002 (Step) pressed.");

            // Order per the SDK example: Create(name) before AddButton.
            mGuideBar.Create("DapGuideBar");
            mGuideBar.AddButton(startBtn);
            mGuideBar.AddButton(stepBtn);

            mGuideBar.Activate();
            mGuideBar.Show();
            mCreated = true;
        }
        else if (mGuideBar.IsShown() != 0)
        {
            mGuideBar.Hide();   // was shown -> hide (toggle)
        }
        else
        {
            mGuideBar.Show();   // was hidden -> show (toggle)
        }

        return true;
    }
    catch (Exception ex)
    {
        Logger.LogException(ex, "Guide Bar command failed");
        return false;
    }
}
```

## Why it goes wrong

| Symptom | Cause | Fix baked into the snippet |
|---|---|---|
| `"The guide name already exists"` on the second click | Called `Create("name")` again — the guide name is registered for the whole session | Keep the `GuideBar` handle in a `static` field, build it once behind an `mCreated` guard, and toggle with `IsShown()` / `Hide()` / `Show()` afterwards |
| Buttons never appear / `AddButton` throws | Called `AddButton` before `Create(name)` | `Create("name")` first, then `AddButton` per button |
| Bar created but nothing shows | Missing `Activate()` and/or `Show()` after adding buttons | Call `Activate()` then `Show()` once buttons are added |
| Bar shows but is empty when re-invoked in a new doc | Tried to re-create instead of re-showing | Same as row 1 — toggle the existing handle |
| Buttons stop firing after the command's method returns | The `GuideBar` + button objects were locals and got GC'd while the bar was still live | Root the live objects — a `static` handle (as here) or a session-roots holder — until the bar is torn down |

## Enum & member values (ildasm-verified, 2026.0)

- `InteractionType.cmGuideBar` = 6 (in `interop.CimServicesAPI`).
- `GuideBarBtnType`: `cmGBFather` = 1, `cmGBChild` = 2.
- `GuideBarButton` members: `Id` (int), `Text` (string), `Tooltip` (string), `Type` (`GuideBarBtnType`), `OnPressed` (`+=` .NET event — the coclass implements `_IGuideBarButtonEvents_Event`, so **no** `IConnectionPointContainer.Advise` is needed).
- `GuideBar` members used here: `CreateButton()`, `Create(string name)`, `AddButton(GuideBarButton)`, `Activate()`, `Show()`, `Hide()`, `IsShown()` (returns `short`; `!= 0` means shown).

## Variable names this snippet uses

| Name | Type | Role |
|---|---|---|
| `mGuideBar` | `interop.CimServicesAPI.GuideBar` | The guide bar. **Static** because the name is session-global — reused across invocations. |
| `mCreated` | `bool` | Static guard so the bar is built exactly once; later calls toggle visibility. |
| `sink` | `interop.CimServicesAPI.IInteractionSink` | The **application** cast as the interaction sink. Source of `CreateInteraction`. |
| `startBtn` / `stepBtn` | `interop.CimServicesAPI.GuideBarButton` | The Father and Child buttons. |

`Logger.LogInfo` / `LogException` are the project's logging helpers — swap them for whatever the host plugin uses (look it up; don't assume `LogError(ex.Message)`).
