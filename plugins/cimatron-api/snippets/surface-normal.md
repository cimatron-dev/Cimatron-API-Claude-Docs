This is the canonical Cimatron **surface-normal / surface-evaluation** reference snippet — reading a face's analytic surface, evaluating a point + tangents at a parameter, and computing the normal as `du × dv`. It is a reference recipe loaded on demand by the geometry-consuming agents (e.g. `create-ucs-scaffold`, direction/analysis work); it has no dedicated scaffold agent. Edit here.

Derived from the verified working `TrimAngleV4` project — `TrimAngleAnalysis.cs` (`TryFaceSurfaceFrameB`), runtime-confirmed in Cimatron 2026; see also `docs/surface-normals.md`. Two findings are baked in: `Limit` and `Evaluate` return **boxed `double[]`** that must be cast, and `Evaluate` packs point + both tangents into **one 9-element array**. Do not simplify those out.

## When to use

You need the analytic surface normal (or a point/tangents) at a spot on a face — to align a UCS to a face ([create-ucs]), to build a draw/trim direction, to measure draft, to place a preview. This reads the exact B-rep surface, so it's more accurate and far cheaper than meshing. If you instead need the whole surface as triangles (ray-casting, area, a heavy walk), use [face-tessellation].

## Read the surface and evaluate at a parameter

`face.Geometry` is an `IGeometry3D`; when the face is a surface it also implements `interop.CimServicesAPI.IGeom3DSurface`. `Limit` gives the parameter domain `[uMin, vMin, uMax, vMax]`; `Evaluate(u, v)` returns a 9-element array: `[0..2]` the point, `[3..5]` the `du` tangent, `[6..8]` the `dv` tangent. The normal is `du × dv`:

```csharp
static bool TryFaceNormal(interop.CimBaseAPI.ICimEntity face,
                          out System.Numerics.Vector3 point,
                          out System.Numerics.Vector3 normal,
                          out bool planar)
{
    point = default; normal = default; planar = false;

    var surf = face.Geometry as interop.CimServicesAPI.IGeom3DSurface;
    if (surf == null) return false;                       // face isn't a surface (e.g. a wire edge)

    try { planar = surf.IsPlanar() != 0; } catch { }

    double[] lim = (double[])surf.Limit;                  // boxed double[]: [uMin, vMin, uMax, vMax]
    if (lim == null || lim.Length < 4) return false;
    double u = 0.5 * (lim[0] + lim[2]);                   // domain centre (pick any (u,v) you need)
    double v = 0.5 * (lim[1] + lim[3]);

    double[] e = (double[])surf.Evaluate(u, v);           // boxed double[9]
    if (e == null || e.Length < 9) return false;

    point   = new System.Numerics.Vector3((float)e[0], (float)e[1], (float)e[2]);
    var du  = new System.Numerics.Vector3((float)e[3], (float)e[4], (float)e[5]);
    var dv  = new System.Numerics.Vector3((float)e[6], (float)e[7], (float)e[8]);

    var n = System.Numerics.Vector3.Cross(du, dv);        // surface normal up to sign
    if (n.LengthSquared() < 1e-12f) return false;         // degenerate parameter point
    normal = System.Numerics.Vector3.Normalize(n);
    return true;
}
```

## Normal orientation (the sign)

`du × dv` gives the normal **up to sign** — it is the parametric normal, which is not guaranteed to be the *outward* normal of the solid. When outward sense matters (draft, punch direction), reconcile the sign against the face's tessellation vertex normals (`NormalX/Y/Z` from [face-tessellation], which are outward) or against a known point-inside/outside test, and flip `normal` if they disagree. Don't assume `du × dv` already points outward.

## Why it goes wrong

| Symptom | Cause | Fix baked into the snippet |
|---|---|---|
| `NullReferenceException` on `surf` | The face's geometry isn't a surface (wire edge / curve) | `as IGeom3DSurface` and null-check before use |
| `InvalidCastException` on `Limit` / `Evaluate` | Used the return as `object` / wrong type | Cast to `(double[])` — both return boxed arrays |
| Only the point is right; tangents look wrong | Read `Evaluate` as 3 numbers | It's **9**: `[0..2]` point, `[3..5]` du, `[6..8]` dv |
| Normal points *into* the solid | Assumed `du × dv` is outward | Reconcile sign vs tessellation normals / inside-outside test and flip |
| Zero-length / NaN normal | Evaluated at a degenerate parameter (pole/seam) | Reject `n.LengthSquared() < 1e-12`; evaluate slightly off the singular param |

## Enum / signature values (ildasm-verify against your interop before shipping)

- `interop.CimBaseAPI.ICimEntity.Geometry` → `IGeometry3D`; `.Type` is `interop.CimBaseAPI.GeomType` (`cmGeomSurface`, `cmGeomCurve`, …).
- `interop.CimServicesAPI.IGeom3DSurface` (the face's geometry when it's a surface): `Limit` (boxed `double[4]` = `[uMin,vMin,uMax,vMax]`), `Evaluate(double u, double v)` → boxed `double[9]` = `[point.xyz, du.xyz, dv.xyz]`, `IsPlanar()` (nonzero = planar).
- For a curve edge the analogue is `interop.CimBaseAPI.IGeom3DCurve` with `CurveType` (`GeomCurveType.cmGeomCurveStraight`, …) — different interface; this snippet is surfaces only.

## Variable names this snippet uses

| Name | Type | Role |
|---|---|---|
| `surf` | `interop.CimServicesAPI.IGeom3DSurface` | The face's analytic surface. |
| `lim` | `double[4]` | Parameter domain `[uMin, vMin, uMax, vMax]`. |
| `e` | `double[9]` | `Evaluate` result: point + du + dv. |
| `du` / `dv` | `System.Numerics.Vector3` | Surface tangents; `normal = normalize(du × dv)`. |

`Logger.LogInfo` / `LogException` are the project's helpers — mirror whatever the host plugin uses.
