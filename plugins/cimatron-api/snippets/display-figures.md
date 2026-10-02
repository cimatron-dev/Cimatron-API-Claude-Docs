This is the canonical Cimatron **display-figure primitive** snippet. It is loaded by the `display-figure-scaffold` agent verbatim when adding a viewport overlay to a plugin. Edit here, not in the agent.

Derived from the verified working `DisplayFiguresGallery` project — `helpers/DisplayFigureGallery.cs` + `helpers/GalleryWindow.cs` (runtime-confirmed in Cimatron 2026; `PrimitiveType` / `RenderOption` / `PointStyle` values ildasm-verified). Two findings cost the most time and are baked in: display figures **vanish** unless a live UI owner keeps the interaction alive, and they **don't appear at all** until `Refresh()`. Do not simplify those out.

## When to use

Display figures are **transient viewport overlays** drawn by `IDisplayFigureFactory` — a preview/analysis graphic (a cone, box, sphere, marker, …) rendered on screen. They are **display-only**: the factory "doesn't create any CAD procedure; the results are only for the display", so **nothing is added to the model tree**. Use them for previews, pick affordances, and analysis overlays. If you need a persistent modeled solid (added to the tree), that's a modeler procedure, not this.

The seven primitives (all `PrimitiveType` in `interop.CimServicesAPI`):

| Primitive | `PrimitiveType` (value) | Cast to | Dimension properties |
|---|---|---|---|
| Cone | `cmDisplayFigureCone` (30) | `DisplayFigureCone` | `Radius1`, `Radius2` (0 = sharp tip), `Height` |
| Box | `cmDisplayFigureBox` (31) | `DisplayFigureBox` | `XLength`, `YLength`, `ZLength` |
| Sphere | `cmDisplayFigureSphere` (32) | `DisplayFigureSphere` | `Radius` |
| Torus | `cmDisplayFigureTorus` (33) | `DisplayFigureTorus` | `InnerRadius` (tube), `OuterRadius` (ring) |
| Disk | `cmDisplayFigureDisk` (34) | `DisplayFigureDisk` | `InnerRadius` (0 = solid disk), `OuterRadius` |
| Cylinder | `cmDisplayFigureCylinder` (35) | `DisplayFigureCylinder` | `Radius`, `Height` |
| Point | `cmDisplayFigurePoint` (36) | `DisplayFigurePoint` | `Type` (`PointStyle`, e.g. `cmSquarePoint`), `Size` (screen px) |

The whole family — the factory, the figures, `PrimitiveType`, `RenderOption`, `PointStyle`, `IModelTransformation`, plus `InteractionType` / `IInteractionSink` / `CimApplicationProvider` — lives in `interop.CimServicesAPI`. Importing **only** that namespace resolves the shared names (`InteractionType`, `IInteractionSink`, `IModelTransformation`) unambiguously and sidesteps the interop namespace-overlap trap.

## Create the factory (once)

The `cmDisplayFigureFactory` interaction is created on the document's interaction sink. The document arrives as `interop.CimBaseAPI.ICimDocument`, so double-cast the sink up to the `CimServicesAPI` one:

```csharp
// doc is the active Part, as interop.CimBaseAPI.ICimDocument
var bSink = (interop.CimBaseAPI.IInteractionSink)doc;
var sink  = (interop.CimServicesAPI.IInteractionSink)bSink;   // CimBaseAPI -> CimServicesAPI
var interaction = sink.CreateInteraction(InteractionType.cmDisplayFigureFactory);
var factory = (DisplayFigureFactory)interaction;
```

## Draw one primitive

Every primitive follows the same shape: `NewFigure()` → `CreatePrimitive(type)` (returns the base `IDisplayFigureAttribute`) → cast to the concrete type → set its dimension properties → the shared tail (color, transform, show, render, push). Example — a truncated cone:

```csharp
DisplayFigure fig = factory.NewFigure();
IDisplayFigureAttribute attr = fig.CreatePrimitive(PrimitiveType.cmDisplayFigureCone);
var cone = (DisplayFigureCone)attr;
cone.Radius1 = 100;   // base radius
cone.Radius2 = 30;    // top radius (0 = sharp tip)
cone.Height  = 220;

// --- shared tail (identical for every primitive) ---
attr.Color = Rgb(220, 60, 60);                 // Win32 COLORREF (see below)
IModelTransformation trans = attr.Transform;   // get
trans.Move(x, 0, 0);                           // translate into place
attr.Transform = trans;                        // set back
fig.Show = 1;
fig.RenderMode = RenderOption.cmRenderWireFrame;
factory.PushFigure(fig);
// keep `fig` in a list so the owner can PopFigure it on teardown

factory.Refresh();   // REQUIRED — figures do not appear until Refresh (call once after pushing all)
```

To draw a different primitive, change only the `CreatePrimitive` argument, the cast type, and the dimension lines (see the table). The shared tail and `Refresh()` are the same. Point marker specifics: `pt.Type = PointStyle.cmSquarePoint; pt.Size = 15;` (a flat marker — it ignores `RenderMode`/transparency).

### The transform

`IDisplayFigureAttribute.Transform` is get-mutate-set: read `attr.Transform`, call `Move(dx,dy,dz)` (also `Rotate`, `ScaleFactor`, `Inverse`), then assign it back — assigning back is required for the change to take. Coordinates and dimensions are bare `double`s in model units.

### Aim a primitive along a direction

Cones and cylinders are built along their local **+Z**. To point one along an arbitrary unit direction `dir` (an arrow along a computed axis), rotate the transform by the axis-angle that carries `(0,0,1)` onto `dir`, then `Move` it to the base point. `IModelTransformation.Rotate` takes the **angle first, in degrees** — `Rotate(angleDeg, ax, ay, az)` — and the rotation axis degenerates when `dir` is parallel/anti-parallel to Z, so handle those two cases:

```csharp
// dir = (dx,dy,dz), unit length; xform is attr.Transform (mutate, then assign back as above)
static void AimZAlong(interop.CimServicesAPI.IModelTransformation xform, double dx, double dy, double dz)
{
    double cosA = Math.Max(-1.0, Math.Min(1.0, dz));                 // (0,0,1)·dir = dz
    if (cosA >=  1.0 - 1e-9) return;                                 // already aligned → no rotation
    if (cosA <= -1.0 + 1e-9) { xform.Rotate(180.0, 1.0, 0.0, 0.0); return; }  // opposite → 180° about any ⟂ axis
    double ax = -dy, ay = dx;                                        // axis = (0,0,1) × dir = (-dy, dx, 0)
    double len = Math.Sqrt(ax * ax + ay * ay); ax /= len; ay /= len;
    xform.Rotate(Math.Acos(cosA) * 180.0 / Math.PI, ax, ay, 0.0);  // Rotate(angleDeg, ax, ay, az) — angle FIRST, degrees
}
```

Feeding the axis-angle in radians, or with the angle in the wrong argument position, silently aims the figure the wrong way (no error).

### The color int — Win32 COLORREF

`attr.Color` is a packed Win32 **COLORREF** — `0x00BBGGRR`, R in the low byte — **not** `0xRRGGBB`. Same format as the [entity-color] snippet; build it explicitly, don't pass `Color.ToArgb()`:

```csharp
static int Rgb(int r, int g, int b) => (r & 0xFF) | ((g & 0xFF) << 8) | ((b & 0xFF) << 16);
```

Feeding `0xRRGGBB` swaps reds and blues.

## Keep the figures alive (mandatory)

Display figures persist **only while a live UI owner keeps the `cmDisplayFigureFactory` interaction active**. A fire-and-return command that draws and then returns makes the figures **flash on `Refresh()` and vanish** — the proven pattern (from the TrimAngle analysis overlay) is a modeless owner that holds the COM handles for its whole lifetime:

```csharp
internal sealed class OverlayOwner : System.Windows.Forms.Form
{
    // Held for the window's lifetime so the interaction is never released while showing.
    private readonly interop.CimServicesAPI.IInteractionSink _sink;
    private readonly interop.CimServicesAPI.IInteraction _interaction;
    private readonly DisplayFigureFactory _factory;
    private readonly System.Collections.Generic.List<DisplayFigure> _figures = new System.Collections.Generic.List<DisplayFigure>();
    private bool _cleared;

    public OverlayOwner(interop.CimBaseAPI.ICimDocument doc)
    {
        var bSink = (interop.CimBaseAPI.IInteractionSink)doc;
        _sink = (interop.CimServicesAPI.IInteractionSink)bSink;
        _interaction = _sink.CreateInteraction(InteractionType.cmDisplayFigureFactory);
        _factory = (DisplayFigureFactory)_interaction;

        // ... NewFigure/CreatePrimitive/... PushFigure per primitive, add each to _figures ...
        _factory.Refresh();

        TopMost = true;
        FormClosed += (s, e) => ClearFigures();   // tear down when the owner closes
    }
    // ...
}
```

Hold the interaction off any long-lived UI you already have (a Feature Guide, a docked pane) if you prefer — the requirement is only that *something live* keeps it open. A `static` handle to the owner in the command lets a repeat click toggle it off.

## Teardown

Popping the figures and refreshing is **not** enough to clear them — `RemoveInteraction` is what erases them. Then force an immediate repaint through a throwaway factory so they disappear at once instead of on the next camera move:

```csharp
private void ClearFigures()
{
    if (_cleared) return;
    _cleared = true;

    foreach (var fig in _figures)
    {
        try { _factory.PopFigure(fig); }
        catch (Exception ex) { Logger.LogException(ex, "PopFigure failed"); }
    }
    _factory.Refresh();

    _sink.RemoveInteraction(_interaction);   // this is what actually clears the viewport

    // Force an immediate repaint so the popped figures vanish now.
    var tmp = _sink.CreateInteraction(InteractionType.cmDisplayFigureFactory);
    ((DisplayFigureFactory)tmp).Refresh();
    _sink.RemoveInteraction(tmp);
}
```

## Why it goes wrong

| Symptom | Cause | Fix baked into the snippet |
|---|---|---|
| Figures never appear | Never called `factory.Refresh()` | `Refresh()` once after pushing all figures |
| Figures flash, then vanish immediately | Drawn from a fire-and-return command with no live owner | Keep the interaction open on a modeless owner (or other long-lived UI) for as long as the overlay should show |
| Solids are invisible (only a Point marker shows) | Set `Transparency = 0` together with `RenderMode = cmRenderShade` | Render `cmRenderWireFrame` and don't set `Transparency`; keep `Show = 1` |
| Figures won't clear on close | Called `PopFigure` + `Refresh` but not `RemoveInteraction` | Teardown must `RemoveInteraction`, then throwaway-factory `Refresh` to repaint now |
| Figures won't clear when another overlay is also open | `RemoveInteraction` only erases when its interaction is **top-most** on the sink; a later-created interaction (e.g. a `cmDisplayUtils` projector — see [viewport-hud-overlay]) sat above it, so the removal logged OK but no-oped | Remove interactions in **LIFO order** — tear down the later-created interaction(s) first, so this factory is the sole/top interaction when you `RemoveInteraction` it |
| Reds and blues swapped | Built the color as `0xRRGGBB` (or passed `Color.ToArgb()`) | Build the COLORREF with `Rgb(r,g,b)` = `r\|(g<<8)\|(b<<16)` (`0x00BBGGRR`) |
| Transform ignored | Mutated `attr.Transform` without assigning it back | Get `attr.Transform`, `Move(...)`, then set `attr.Transform =` back |
| `CS0104` ambiguous `InteractionType`/`IInteractionSink` | Imported more than one interop namespace | Import only `interop.CimServicesAPI` (or alias the shared names) |

## Enum values (ildasm-verified, 2026.0)

- `InteractionType.cmDisplayFigureFactory` (in `interop.CimServicesAPI`).
- `PrimitiveType`: `cmDisplayFigureCone`=30, `cmDisplayFigureBox`=31, `cmDisplayFigureSphere`=32, `cmDisplayFigureTorus`=33, `cmDisplayFigureDisk`=34, `cmDisplayFigureCylinder`=35, `cmDisplayFigurePoint`=36.
- `RenderOption`: `cmRenderShade`=1, `cmRenderWireFrame`=2, `cmRenderTransparency`=3.
- `PointStyle`: `cmSquarePoint` (and other marker styles).
- `DisplayFigureFactory`: `NewFigure()`, `PushFigure(fig)`, `PopFigure(fig)`, `Refresh()`, `GetFigureByID(int)`, `FigureList`.
- `DisplayFigure`: `CreatePrimitive(PrimitiveType)` → `IDisplayFigureAttribute`; `Id` (int), `Show` (int, set 1), `RenderMode` (`RenderOption`).
- `IDisplayFigureAttribute` (base of every concrete primitive): `Color` (int COLORREF), `Transform` (`IModelTransformation`).

## Variable names this snippet uses

| Name | Type | Role |
|---|---|---|
| `sink` | `interop.CimServicesAPI.IInteractionSink` | The document re-cast (from `CimBaseAPI`) as the services sink; source of `CreateInteraction`. |
| `factory` | `interop.CimServicesAPI.DisplayFigureFactory` | The display-figure factory. Held by the owner for its lifetime. |
| `fig` | `interop.CimServicesAPI.DisplayFigure` | One figure. Kept in a list so the owner can `PopFigure` it on teardown. |
| `attr` | `interop.CimServicesAPI.IDisplayFigureAttribute` | The figure's attribute (Color/Transform), cast to the concrete primitive to set dimensions. |
| `_figures` | `List<DisplayFigure>` | The pushed figures, so teardown can pop each. |

`Logger.LogInfo` / `LogException` are the project's helpers — mirror whatever the host plugin uses.
