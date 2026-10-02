This is the canonical Cimatron **entity-picking** snippet — the pick-tool entity filter, the document selection get/set, the pick-event plumbing, runtime filter swapping, and the read-only "Locate" query mode. It is loaded by the `pick-tool-scaffold` agent verbatim when adding entity picking to a plugin. Edit here, not in the agent.

Derived from the verified working `TrimAngleV4` project — `helpers/FeatureGuide.cs` (`FG_Stage`), runtime-confirmed in Cimatron 2026. The filter cast chain crosses three interop namespaces and is impossible to guess; the pick events carry no click coordinates; and `((ISelection)doc).Selection` wants a `CimMdlrAPI.ICimEntityList` even though you build a `CimBaseAPI` one. Those three are the load-bearing findings — do not simplify them out.

## When to use

Any interactive command where the user picks model entities (bodies, faces, edges, curves) in the viewport, and you need to (a) restrict *what* is pickable, (b) track the running selection, and (c) optionally query "what did the user just click" without disturbing the selection.

Picking runs **inside a pick tool** — an object that implements `interop.CimBaseAPI.IPickToolEvents` (plus `Tool` / `IToolEvents`). In the `/new-cimatron-api` world the pick tool is a **Feature Guide stage** (`FeatureGuideStage`); the FG hands your stage the live `IPickTool` through `OnToolPushed`. This snippet is the picking *mechanics* that sit on top of that stage. For the stage/tool scaffolding and the connection-point wiring that makes a stage a tool, see [feature-guide-wiring]; scaffold the whole guide with `feature-guide-scaffold` first, then add this.

## Build the entity filter (the cross-namespace cast chain)

An entity filter restricts which entity types the pick tool will accept. It is built off the **model** (`IMdlrModel`) re-cast to `IEntityQuery`. `CreateFilter` returns a `CimBaseAPI.FilterType` whose `Add` takes a **`CimBaseAPI.EntityEnumType`**, and the finished object is used as a **`CimServicesAPI.IEntityFilter`** — three namespaces in four lines. Getting any one cast wrong is a compile error or a silent no-filter:

```csharp
// model = (IMdlrModel)((IModelContainer)doc).Model
interop.CimServicesAPI.IEntityFilter Createfilter(
    List<interop.CimServicesAPI.EntityEnumType> types, interop.CimMdlrAPI.IMdlrModel model)
{
    var query  = (interop.CimServicesAPI.IEntityQuery)model;
    var filter = (interop.CimBaseAPI.FilterType)query.CreateFilter(
                     interop.CimServicesAPI.EFilterEnumType.cmFilterEntityType);
    foreach (var t in types)
        filter.Add((interop.CimBaseAPI.EntityEnumType)t);   // NOTE: cast to the CimBaseAPI enum
    return (interop.CimServicesAPI.IEntityFilter)filter;
}
```

**Pick precedence:** if you put both `cmEdge` and `cmBody` in one filter, Cimatron prefers edges and you can never pick the body. For an object-then-curves flow use a **narrow filter per phase** and swap it (below), don't union the types.

## Apply the filter to the live pick tool

The tool arrives in `OnToolPushed`; cast it to `IPickTool` and push the filter with `SetFilter(filter, 0)`:

```csharp
private interop.CimServicesAPI.IPickTool m_pick;
private interop.CimServicesAPI.IEntityFilter m_filter;

public void OnToolPushed(object iToolHelper)
{
    m_pick = (interop.CimServicesAPI.IPickTool)iToolHelper;
    if (m_filter != null) m_pick.SetFilter(m_filter, 0);   // second arg 0 = replace
}
```

## Read the picks (the events carry no coordinates)

`OnEntityPicked(ICimEntity)` fires with the picked entity **and nothing else** — no click position. If you need the pixel location (for hit-testing / Locate, see below), stash it from *every* event that does carry coordinates, so it is current by the time `OnEntityPicked` runs:

```csharp
private int m_lastPickX, m_lastPickY;

public void OnMouseEvent(interop.CimBaseAPI.MouseEventType t, int x, int y) { m_lastPickX = x; m_lastPickY = y; /* ... */ }
public void OnEntityHighlighted(interop.CimBaseAPI.ICimEntity e, int x, int y) { m_lastPickX = x; m_lastPickY = y; }
public void OnEntityPressed   (interop.CimBaseAPI.ICimEntity e, int x, int y) { m_lastPickX = x; m_lastPickY = y; }
public void OnEntityReleased  (interop.CimBaseAPI.ICimEntity e, int x, int y) { m_lastPickX = x; m_lastPickY = y; }
public void OnEntityDraged    (interop.CimBaseAPI.ICimEntity e, int x, int y) { m_lastPickX = x; m_lastPickY = y; }

public void OnEntityPicked(interop.CimBaseAPI.ICimEntity iEntity)
{
    if (iEntity == null) return;
    // add/remove iEntity from your running list, then re-sync the viewport (below)
}
public void OnNoEntityPicked(int x, int y) { /* user clicked empty space */ }
```

## Get / set the document selection

Selection is a property on the document cast to `ISelection`. The setter wants an **`interop.CimMdlrAPI.ICimEntityList`** — build the list as a `CimBaseAPI.ICimEntityList` and cast it across:

```csharp
void SetSelection(interop.CimBaseAPI.ICimEntityList objects)
{
    var sel = (interop.CimServicesAPI.ISelection)m_aDoc;   // ISelection is on the doc
    sel.Selection = (interop.CimMdlrAPI.ICimEntityList)objects;
}

void ClearSelection()
{
    var sel = (interop.CimServicesAPI.ISelection)m_aDoc;
    sel.Selection = (interop.CimMdlrAPI.ICimEntityList)new interop.CimBaseAPI.CimEntityList();  // empty list
}
```

Build a list from picked entities with `var list = (ICimEntityList)new interop.CimBaseAPI.CimEntityList(); list.Add(entity);`. **Re-sync after every mutation** — call `SetSelection(list)` each time you add/remove, or multi-pick updates your list with no viewport highlight change. (If `new CimEntityList()` ever fails to activate, fall back to `Activator.CreateInstance(Marshal.GetTypeFromCLSID(new Guid("3A63FCB0-2CE0-11D4-B7FF-00105ACCAC8E")))` — same coclass by CLSID.)

## Swap the filter at runtime + reset stale pick state

Multi-phase stages (Object → Curves) change what's pickable mid-stage. Rebuild the filter and re-push it to the *already-live* pick tool; then clear the tool's internal "currently picked" state by toggling `SinglePick`, which `ClearSelection` alone does not reach:

```csharp
public void SetEntityFilters(List<interop.CimServicesAPI.EntityEnumType> types)
{
    m_filter = Createfilter(types, m_model);
    if (m_pick != null) m_pick.SetFilter(m_filter, 0);   // push to the live tool
}

public void ResetPickToolState()
{
    if (m_pick == null) return;
    m_pick.SinglePick(1);
    m_pick.SinglePick(0);                 // toggle drops stale highlights
    if (m_filter != null) m_pick.SetFilter(m_filter, 0);   // re-assert the filter
}
```

## Read-only "Locate" query (pick without changing the selection)

When a results panel is open you often want a pick to *answer a question* ("which result did the user click near?") without mutating the selection. Gate `OnEntityPicked` on a mode flag and route to a callback with the stashed pixel position instead:

```csharp
public bool LocateMode = false;
public Action<interop.CimBaseAPI.ICimEntity, int, int> OnLocatePick;
public Action OnLocateClear;

public void OnEntityPicked(interop.CimBaseAPI.ICimEntity iEntity)
{
    if (LocateMode)
    {
        if (iEntity != null) OnLocatePick?.Invoke(iEntity, m_lastPickX, m_lastPickY);
        return;                          // selection untouched
    }
    // ... normal add/remove/re-sync ...
}
public void OnNoEntityPicked(int x, int y) { if (LocateMode) OnLocateClear?.Invoke(); }
```

Feed `(entity, x, y)` into a nearest-hit search over your projected result points — see [viewport-hud-overlay] for the world→screen projection that makes "nearest to the click" work.

## Accepting the selection (middle mouse)

The tool's `OnBlockPop()` fires on the middle-mouse button. Return **`1` to block the pop** (the tool stays and *you* control advancement — invoke your "accept" handler here) or **`0` to allow it** (the tool exits normally). This is the standard MMB-accept gesture for a pick stage.

## Why it goes wrong

| Symptom | Cause | Fix baked into the snippet |
|---|---|---|
| Filter code won't compile | Mixed the interop namespaces — `CreateFilter` is on `IEntityQuery`, `Add` takes `CimBaseAPI.EntityEnumType`, the result is `CimServicesAPI.IEntityFilter` | Use the exact cast chain in *Build the entity filter* |
| Can't pick the body — only edges get picked | Both `cmEdge` and `cmBody` in one filter; edges win precedence | One narrow filter per phase; `SetEntityFilters` to swap, don't union |
| `OnEntityPicked` has no click position | The event genuinely carries only the entity | Stash `x,y` from `OnMouseEvent`/`OnEntity*` into `m_lastPickX/Y` |
| `sel.Selection = list` throws `InvalidCastException` | Assigned a `CimBaseAPI.ICimEntityList` directly | Cast to `interop.CimMdlrAPI.ICimEntityList` on assignment |
| Multi-pick updates nothing visible | Mutated the internal list but never re-set `Selection` | Call `SetSelection(list)` after every add/remove |
| Stale highlights linger after a phase change | `ClearSelection` doesn't reset the pick tool's own state | `SinglePick(1)`→`SinglePick(0)`, then re-`SetFilter` (`ResetPickToolState`) |
| A results-panel pick wipes the user's selection | Handled the pick in normal mode | Gate on `LocateMode`, route to `OnLocatePick`, `return` early |

## Enum / signature values (ildasm-verify against your interop before shipping)

- `interop.CimServicesAPI.EFilterEnumType.cmFilterEntityType` — the filter kind for entity-type filters.
- `interop.CimServicesAPI.EntityEnumType` — pick-type list values: `cmBody`, `cmFace`, `cmEdge`, `cmCurve`, `cmVertex`, … (cast to `interop.CimBaseAPI.EntityEnumType` for `FilterType.Add`).
- `interop.CimServicesAPI.IEntityQuery.CreateFilter(EFilterEnumType)` → `FilterType`; `FilterType.Add(interop.CimBaseAPI.EntityEnumType)`; used as `interop.CimServicesAPI.IEntityFilter`.
- `interop.CimServicesAPI.IPickTool`: `SetFilter(IEntityFilter, int replace /*0*/)`, `SinglePick(int on)`.
- `interop.CimServicesAPI.ISelection.Selection` (get/set) — typed `interop.CimMdlrAPI.ICimEntityList`.
- `interop.CimBaseAPI.CimEntityList` (coclass, CLSID `3A63FCB0-2CE0-11D4-B7FF-00105ACCAC8E`) → `ICimEntityList.Add(ICimEntity)`.
- `interop.CimBaseAPI.IPickToolEvents`: `OnEntityPicked(ICimEntity)`, `OnNoEntityPicked(int,int)`, `OnEntityHighlighted/Pressed/Released/Draged(ICimEntity,int,int)`.
- `interop.CimBaseAPI.IToolEvents`: `OnToolPushed(object)`, `OnToolPoped()`, `OnMouseEvent(MouseEventType,int,int)`, `OnBlockPop()` (return 1=block, 0=allow).
- `interop.CimBaseAPI.MouseEventType`: `cmMouseMove`, `cmMButtonDown`, `cmMButtonUp`, `cmMButtonDblClk`, ….

## Variable names this snippet uses

| Name | Type | Role |
|---|---|---|
| `m_aDoc` | `interop.CimBaseAPI.ICimDocument` | The active document; re-cast to `ISelection` and (via `IModelContainer`) to `IMdlrModel`. |
| `m_model` | `interop.CimMdlrAPI.IMdlrModel` | `(IMdlrModel)((IModelContainer)doc).Model`; re-cast to `IEntityQuery` to build filters. |
| `m_pick` | `interop.CimServicesAPI.IPickTool` | The live pick tool handed in via `OnToolPushed`. |
| `m_filter` | `interop.CimServicesAPI.IEntityFilter` | The current entity-type filter; re-pushed on swap. |
| `m_lastPickX/Y` | `int` | Last click position, stashed from coordinate-carrying events for Locate. |
| `LocateMode` | `bool` | When true, picks query instead of mutating the selection. |

`Logger.LogInfo` / `LogException` are the project's helpers — mirror whatever the host plugin uses.
