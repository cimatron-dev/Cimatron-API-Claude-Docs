This is the canonical Cimatron **create-UCS** snippet — creating a User Coordinate System from an API plugin via the UCS *procedure* in 3-point geometry mode, so the new UCS's Z axis is exactly a target direction. It is loaded by the `create-ucs-scaffold` agent verbatim. Edit here, not in the agent.

Derived from the verified working `TrimAngleV4` project — `TrimAngleAnalysis.cs` (`CreateUCS`), runtime-confirmed in Cimatron 2026; see also `docs/ucs-matrix-orientation.md`. Two naming gotchas cost the most time and are baked in: `UCSName` must be set **after** the geometry and **before** `Execute()`, and `proc.Name` (the model-tree label) must be set **again after** `Execute()` — it is overwritten otherwise. Do not simplify those out.

## When to use

You want to create a real UCS (added to the model tree, listed under Coordinate Systems / selectable as the active WCS) whose Z axis points in a direction you computed — a draw/trim direction, a face normal, a best-fit axis. Prefer **3-point geometry mode** over Euler angles: you hand Cimatron three absolute model-space points and it derives Z = (P2−P1) × (P3−P1), so the axis matches your target **exactly** with no rotation-order or convention ambiguity. This is a modeler procedure (`IMdlrModel.CreateProcedure`), so the document must be a **Part** (it goes through the model, unlike entity color).

## Build an orthonormal frame from the target Z

3-point mode needs an origin plus points defining the X axis and the XY plane. Build a right-handed frame whose Z is your target direction; pick X by projecting a reference axis (e.g. the active UCS's X, or world X) into the plane perpendicular to Z so the roll about Z is stable rather than random:

```csharp
// z = normalized target direction; origin = model-space origin of the new UCS
System.Numerics.Vector3 z = System.Numerics.Vector3.Normalize(zWorld);

System.Numerics.Vector3 refX = new System.Numerics.Vector3(1, 0, 0);      // or the active UCS's X
System.Numerics.Vector3 x = refX - System.Numerics.Vector3.Dot(refX, z) * z;   // project refX ⟂ z
if (x.LengthSquared() < 1e-6f)                                              // refX ∥ z → pick another axis
{
    var alt = Math.Abs(z.X) < 0.9f ? new System.Numerics.Vector3(1, 0, 0) : new System.Numerics.Vector3(0, 1, 0);
    x = alt - System.Numerics.Vector3.Dot(alt, z) * z;
}
x = System.Numerics.Vector3.Normalize(x);
System.Numerics.Vector3 y = System.Numerics.Vector3.Normalize(System.Numerics.Vector3.Cross(z, x));  // Y = Z × X

// Three ABSOLUTE model-space points; a ~10 mm arm keeps the defining vectors well-scaled.
const double Arm = 10.0;
double[] p1 = { origin.X,             origin.Y,             origin.Z };
double[] p2 = { origin.X + x.X * Arm, origin.Y + x.Y * Arm, origin.Z + x.Z * Arm };  // defines +X
double[] p3 = { origin.X + y.X * Arm, origin.Y + y.Y * Arm, origin.Z + y.Z * Arm };  // defines the XY plane
```

Only Z is meaningful when Z is the thing you care about (trim/draw/normal direction); the X/Y roll is cosmetic, which is why stabilizing it against a reference axis is enough.

## Create the UCS procedure (order matters)

```csharp
var mdlrModel = (interop.CimMdlrAPI.IMdlrModel)((interop.CimMdlrAPI.IModelContainer)doc).Model;

var proc = mdlrModel.CreateProcedure(interop.CimMdlrAPI.MdProcedureType.cmUcsProcedure);
var ucs  = (interop.CimMdlrAPI.IMdUcs)proc;

// 1) Mode + geometry FIRST. Setting the mode-specific geometry resets any name already on the
//    procedure, so the name must come after this block.
ucs.Mode        = interop.CimMdlrAPI.UcsMode.cmUcsModeGeometry;
ucs.FirstPoint  = p1;    // origin
ucs.SecondPoint = p2;    // +X
ucs.ThirdPoint  = p3;    // XY plane  ⇒  Z = (p2−p1) × (p3−p1)

// 2) Activation: leave OFF if you're creating several / don't want to disturb the active WCS.
ucs.ActivateUCSOnOff = interop.CimMdlrAPI.ActivateUCSOnOff.cmUcsCopyActivateUCSOff;

// 3) Name AFTER geometry, BEFORE Execute — or it's silently discarded.
ucs.UCSName = ucsName;

proc.Execute();

// 4) Execute overwrites the model-tree feature label with an auto-generated name; set it AGAIN
//    so the requested name shows in the tree.
try { proc.Name = ucsName; }
catch (Exception ex) { Logger.LogException(ex, "CreateUCS: post-Execute proc.Name"); }
```

That's the whole recipe. To **activate** the new UCS instead, use `interop.CimMdlrAPI.ActivateUCSOnOff.cmUcsCopyActivateUCSOn`.

## Why it goes wrong

| Symptom | Cause | Fix baked into the snippet |
|---|---|---|
| The UCS gets an auto name, not the one you set | `UCSName` was set before the mode/geometry (which resets it), or you never re-set `proc.Name` after `Execute` | Set `UCSName` **after** geometry + **before** `Execute`; set `proc.Name` **again after** `Execute` |
| Z axis is off / rolled oddly | Used Euler angles / `RotationMode`, hitting order+convention ambiguity | Use 3-point geometry mode; Z = (p2−p1) × (p3−p1) is exact |
| Points rejected or UCS degenerate | Passed relative offsets or a zero-length arm | Points are **absolute** model-space `double[3]`; use a ~10 mm arm |
| Active WCS jumps unexpectedly | Created with activation on when you only wanted the UCS to exist | `cmUcsCopyActivateUCSOff` unless you explicitly want it active |
| `InvalidCastException` on `IMdUcs` / `CreateProcedure` throws | Document isn't a Part, or model not obtained via `IModelContainer` | `(IMdlrModel)((IModelContainer)doc).Model`; require an active Part |

## Enum / signature values (ildasm-verify against your interop before shipping)

- `interop.CimMdlrAPI.MdProcedureType.cmUcsProcedure` — the procedure kind.
- `interop.CimMdlrAPI.IMdUcs`: `Mode` (`UcsMode`), `FirstPoint` / `SecondPoint` / `ThirdPoint` (`double[3]`), `ActivateUCSOnOff` (`ActivateUCSOnOff`), `UCSName` (string).
- `interop.CimMdlrAPI.UcsMode.cmUcsModeGeometry` — 3-point geometry mode (there are other modes, e.g. angle-based; geometry is the unambiguous one).
- `interop.CimMdlrAPI.ActivateUCSOnOff`: `cmUcsCopyActivateUCSOff`, `cmUcsCopyActivateUCSOn`.
- `interop.CimMdlrAPI.IMdlrModel.CreateProcedure(MdProcedureType)` → procedure; the procedure exposes `Execute()` and `Name` (its model-tree label).

## Variable names this snippet uses

| Name | Type | Role |
|---|---|---|
| `mdlrModel` | `interop.CimMdlrAPI.IMdlrModel` | The Part's model, from `(IMdlrModel)((IModelContainer)doc).Model`. |
| `proc` | procedure (from `CreateProcedure`) | The UCS procedure; `Execute()` and post-Execute `Name`. |
| `ucs` | `interop.CimMdlrAPI.IMdUcs` | `proc` cast to the UCS interface; mode/points/name. |
| `p1`/`p2`/`p3` | `double[3]` | Absolute model-space origin / +X / XY-plane points. |
| `z`/`x`/`y` | `System.Numerics.Vector3` | The orthonormal frame; `z` is the target direction. |

`Logger.LogInfo` / `LogException` are the project's helpers — mirror whatever the host plugin uses.
