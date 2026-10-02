This is the canonical Cimatron **viewport HUD overlay** snippet — 2D screen-space graphics (number tiles, labels, markers) that track 3D model points over the viewport, built from a `cmDisplayUtils` world→screen projector plus a transparent, click-through overlay window. It is loaded by the `hud-overlay-scaffold` agent verbatim. Edit here, not in the agent.

Derived from the verified working `TrimAngleV4` project — `TrimAngleAnalysis.cs` (`ViewProjector`, `ZoneLabelOverlay` + its inner `OverlayForm`, `LocateNearestResult`), runtime-confirmed in Cimatron 2026. Three findings cost the most time and are baked in: the projector's `cmDisplayUtils` interaction must be **released before** any coexisting display-figure interaction (LIFO), the overlay window must be **click-through and non-activating** or it eats viewport picks/rotation, and Cimatron fires **no view-changed event** so positions must be **polled**. Do not simplify those out.

## When to use

You want flat 2D graphics — numbered badges, text labels, a HUD readout, a legend pinned to a point — drawn *on top of* the viewport and staying glued to 3D model locations as the user orbits/zooms/pans. This is **not** a 3D overlay: for cones/boxes/spheres/points rendered in the 3D scene use [display-figures] instead. Use this HUD approach when you specifically need crisp screen-space pixels (real text, GDI drawing) that don't scale with the model, or a click-to-nearest hit-test against known points.

Two pieces combine: (1) a **projector** that maps a world `double[3]` to viewport pixels via `IDisplayUtils`, and (2) a **transparent overlay window** that paints tiles at those pixels and reprojects on a timer.

## Part 1 — world→screen projection (`cmDisplayUtils`)

Create a `cmDisplayUtils` interaction on the document's interaction sink (same double-cast `CimBaseAPI → CimServicesAPI` sink pattern as display figures), cast to `IDisplayUtils`, and call `ConvertWorldPointToDrawablePoint`. The world point is passed as a **boxed `double[3]`** (`object`), and the drawable coords come back as `out double`s in the same pixel space as the pick events' `iXPos/iYPos`:

```csharp
sealed class ViewProjector : IDisposable
{
    readonly interop.CimServicesAPI.IInteractionSink _sink;
    readonly interop.CimServicesAPI.IInteraction _interaction;
    readonly interop.CimServicesAPI.IDisplayUtils _utils;

    public ViewProjector(interop.CimBaseAPI.ICimDocument doc)
    {
        var bSink = (interop.CimBaseAPI.IInteractionSink)doc;
        _sink = (interop.CimServicesAPI.IInteractionSink)bSink;                       // CimBaseAPI -> CimServicesAPI
        _interaction = _sink.CreateInteraction(interop.CimServicesAPI.InteractionType.cmDisplayUtils);
        _utils = (interop.CimServicesAPI.IDisplayUtils)_interaction;
    }

    public bool WorldToScreen(double x, double y, double z, out double sx, out double sy)
    {
        sx = 0; sy = 0;
        if (_utils == null) return false;
        object world = new double[] { x, y, z };                                      // MUST be a boxed double[3]
        _utils.ConvertWorldPointToDrawablePoint(world, out sx, out sy);
        return true;
    }

    public void Dispose()
    {
        try { if (_sink != null && _interaction != null) _sink.RemoveInteraction(_interaction); } catch { }
    }
}
```

**LIFO teardown (load-bearing):** `RemoveInteraction` only erases/releases cleanly when its interaction is the **top-most** one on the sink. If this projector's `cmDisplayUtils` interaction coexists with a display-figure interaction (an analysis overlay drawn with [display-figures]), you must `Dispose()` the projector **before** you `RemoveInteraction` the figure factory — otherwise the figure removal logs OK but leaves figures on screen. Release interactions in the reverse of the order you created them.

## Part 2 — the transparent, click-through overlay window

A borderless `Form` with a color-key `TransparencyKey`, made **click-through** (`WS_EX_TRANSPARENT`) and **never-activating** (`WS_EX_NOACTIVATE`) so it floats over the viewport but never steals focus or intercepts a pick/rotate. Paint pre-rendered opaque tiles with `DrawImageUnscaled` (1:1, no interpolation → no color-key fringe):

```csharp
sealed class OverlayForm : Form
{
    internal struct Item { public Bitmap Tile; public int X, Y; }
    static readonly Color KeyColor = Color.FromArgb(1, 2, 3);   // a color NOT used by any tile
    const int WS_EX_TRANSPARENT = 0x20, WS_EX_LAYERED = 0x80000, WS_EX_NOACTIVATE = 0x8000000, WS_EX_TOOLWINDOW = 0x80;
    List<Item> _items = new List<Item>();

    public OverlayForm()
    {
        FormBorderStyle = FormBorderStyle.None;
        ShowInTaskbar = false;
        StartPosition = FormStartPosition.Manual;
        AutoScaleMode = AutoScaleMode.None;
        BackColor = KeyColor;
        TransparencyKey = KeyColor;     // pixels of KeyColor render fully transparent + click-through
    }

    protected override bool ShowWithoutActivation => true;

    protected override CreateParams CreateParams
    {
        get { var cp = base.CreateParams; cp.ExStyle |= WS_EX_TRANSPARENT | WS_EX_LAYERED | WS_EX_NOACTIVATE | WS_EX_TOOLWINDOW; return cp; }
    }

    public void SetItems(List<Item> items) { _items = items ?? new List<Item>(); Invalidate(); }
    protected override void OnPaintBackground(PaintEventArgs e) { e.Graphics.Clear(KeyColor); }
    protected override void OnPaint(PaintEventArgs e)
    {
        e.Graphics.Clear(KeyColor);
        foreach (var it in _items) if (it.Tile != null) e.Graphics.DrawImageUnscaled(it.Tile, it.X, it.Y);
    }
}
```

Render each tile once, up front, as a fully **opaque 24bpp** bitmap with sharp (non-antialiased) box edges so it composites cleanly against the transparency key. Choose ink color by luminance so the number reads on any tile color:

```csharp
static Bitmap MakeTile(int number, Color fill, int size = 46)
{
    double lum = 0.299 * fill.R + 0.587 * fill.G + 0.114 * fill.B;
    Color ink = lum < 140 ? Color.White : Color.Black;
    var bmp = new Bitmap(size, size, System.Drawing.Imaging.PixelFormat.Format24bppRgb);
    using (var g = Graphics.FromImage(bmp))
    {
        g.SmoothingMode = System.Drawing.Drawing2D.SmoothingMode.None;              // sharp edges for a clean key
        using (var b = new SolidBrush(fill)) g.FillRectangle(b, 0, 0, size, size);
        using (var pen = new Pen(ink, 3f)) g.DrawRectangle(pen, 1, 1, size - 3, size - 3);
        g.SmoothingMode = System.Drawing.Drawing2D.SmoothingMode.AntiAlias;
        g.TextRenderingHint = System.Drawing.Text.TextRenderingHint.AntiAliasGridFit;
        using (var font = new Font("Arial", 22f, FontStyle.Bold))
        using (var tb = new SolidBrush(ink))
        using (var sf = new StringFormat { Alignment = StringAlignment.Center, LineAlignment = StringAlignment.Center })
            g.DrawString(number.ToString(), font, tb, new RectangleF(0, 0, size, size), sf);
    }
    return bmp;
}
```

## Part 3 — the driver (poll, reproject, repaint-on-change)

An owner object holds the projector, the form, and the anchors (`{ World: double[3], Tile: Bitmap }`), and a **~30 Hz `System.Windows.Forms.Timer`** reprojects because Cimatron raises no view-changed event. Show the form owned by Cimatron's main window and **without activating it** (`Show(new NativeWindowOwner(hwnd))`), guarding on `Visible` because `Show()` throws on an already-visible form. Set the form `Bounds` to the viewport rect each tick, cull anchors that project off-screen, and only repaint when the item set actually changed (an idle view then costs nothing):

```csharp
// ctor: create the handle eagerly so Bounds/positioning work before the first paint
var _ = _form.Handle;
UpdatePositions();
_timer = new System.Windows.Forms.Timer { Interval = 33 };   // ~30 Hz
_timer.Tick += (s, e) => { if (!_disposed) UpdatePositions(); };
_timer.Start();

void UpdatePositions()
{
    if (!TryGetViewport(out Rectangle vp)) { _form.Visible = false; return; }        // no viewport → hide
    if (!_form.Visible) ShowFormNoActivate();
    if (_form.Bounds != vp) _form.Bounds = vp;

    var items = new List<OverlayForm.Item>();
    foreach (var lbl in _labels)
    {
        if (!_projector.WorldToScreen(lbl.World[0], lbl.World[1], lbl.World[2], out double sx, out double sy)) continue;
        int cx = ToClientX(sx, vp), cy = ToClientY(sy, vp);                          // see calibration note
        if (Culled(cx, cy, vp)) continue;
        items.Add(new OverlayForm.Item { Tile = lbl.Tile, X = cx - lbl.Tile.Width / 2, Y = cy - lbl.Tile.Height / 2 });
    }
    if (!SameItems(_lastItems, items)) { _lastItems = items; _form.SetItems(items); }  // repaint only on change
}
```

The viewport rect comes from Cimatron's window tree: find the main window, then its largest leaf child window (the graphics area) via `GetWindowRect` — the same rect a docked/placed dialog would use. `NativeWindowOwner` is a tiny `IWin32Window` wrapping the HWND.

**Drawable-vs-screen calibration:** `ConvertWorldPointToDrawablePoint` returns coordinates that are usually **viewport-relative** (client == drawable), but can be **screen-space** (client == drawable − viewport top-left). Default to viewport-relative; if a point lands *outside* the viewport under that reading but *inside* after subtracting the viewport origin, lock screen-space for the session. One cheap runtime check settles it.

## Part 4 — click-to-nearest hit-test (Locate)

Because the projector maps every known 3D point to the same pixel space as the pick events, "which point did the user click near?" is just a nearest-search. Wire it to the pick tool's read-only Locate mode (see [entity-picking]): on a Locate pick you get `(entity, sx, sy)`; project every candidate point and pick the smallest squared pixel distance:

```csharp
int best = -1; double bestD2 = double.MaxValue;
for (int i = 0; i < points.Count; i++)
{
    if (!proj.WorldToScreen(points[i][0], points[i][1], points[i][2], out double px, out double py)) continue;
    double dx = px - sx, dy = py - sy, d2 = dx * dx + dy * dy;
    if (d2 < bestD2) { bestD2 = d2; best = i; }
}
// best is the row/point closest to what the user clicked — exactly what they see
```

## Teardown

Stop the timer, close + dispose the form, dispose the tile bitmaps, then `Dispose()` the projector (**before** removing any figure-factory interaction — the LIFO rule from Part 1). Guard with a `_disposed` flag so it's idempotent.

## Why it goes wrong

| Symptom | Cause | Fix baked into the snippet |
|---|---|---|
| `ConvertWorldPointToDrawablePoint` throws / wrong values | Passed three loose doubles or a `Vector3` instead of a boxed array | Pass `object world = new double[]{x,y,z}` |
| Labels don't follow the model on orbit/zoom | Relied on a view-changed event (there is none) | Poll with a ~30 Hz `Timer` and reproject |
| Overlay eats viewport picks / rotation, or steals focus | Plain top-most form | `WS_EX_TRANSPARENT` (click-through) + `WS_EX_NOACTIVATE` + `ShowWithoutActivation` + `Show(owner)` |
| Tiles show a colored halo / fringe | Antialiased tile edges against the color key, or scaled draw | Opaque 24bpp tile, `SmoothingMode.None` for the box, `DrawImageUnscaled` |
| Labels appear at the wrong offset | Drawable coords are screen-space but treated as viewport-relative (or vice-versa) | The one-shot in/out calibration in Part 3 |
| `Show()` throws "form already visible" | Called `Show` on a visible form each tick | Guard on `_form.Visible` |
| Figures/overlay won't clear on close | Removed the figure interaction while the `cmDisplayUtils` interaction still sat above it | Dispose the projector first — LIFO interaction teardown |
| Overlay flickers on a static view | Repainted every tick | Diff the item list; `SetItems` only when it changed |

## Enum / signature values (ildasm-verify against your interop before shipping)

- `interop.CimServicesAPI.InteractionType.cmDisplayUtils` — the interaction kind for the projector.
- `interop.CimServicesAPI.IDisplayUtils.ConvertWorldPointToDrawablePoint(object worldPoint /*double[3]*/, out double sx, out double sy)`.
- Sink: `(interop.CimServicesAPI.IInteractionSink)(interop.CimBaseAPI.IInteractionSink)doc`; `CreateInteraction(InteractionType)`, `RemoveInteraction(IInteraction)`.
- Win32 ex-styles: `WS_EX_TRANSPARENT=0x20`, `WS_EX_LAYERED=0x80000`, `WS_EX_NOACTIVATE=0x8000000`, `WS_EX_TOOLWINDOW=0x80`.
- The drawable pixel space equals the pick events' `iXPos/iYPos` space (see [entity-picking]).

## Variable names this snippet uses

| Name | Type | Role |
|---|---|---|
| `_sink` | `interop.CimServicesAPI.IInteractionSink` | Document re-cast as the services sink; source of the `cmDisplayUtils` interaction. |
| `_utils` | `interop.CimServicesAPI.IDisplayUtils` | The projector; `ConvertWorldPointToDrawablePoint`. |
| `_form` | `OverlayForm` | The click-through, non-activating overlay window. |
| `_labels` | `List<{World: double[3], Tile: Bitmap}>` | The anchored tiles reprojected each tick. |
| `_timer` | `System.Windows.Forms.Timer` | ~30 Hz reproject poll (no view-changed event exists). |
| `vp` | `System.Drawing.Rectangle` | Viewport rect in screen coords (Cimatron main window's largest leaf child). |

`LogInfo` / `LogError` are the project's helpers — mirror whatever the host plugin uses.
