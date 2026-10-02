This is the canonical Cimatron **face-tessellation** reference snippet — turning a B-rep face into a triangle mesh (with per-vertex normals) via `ILmGenerator`. It is a reference recipe loaded on demand by the geometry-consuming agents (ray-casting / analysis / export work); it has no dedicated scaffold agent. Edit here.

Derived from the verified working `TrimAngleV4` project — `TrimAngleAnalysis.cs` (`GetTriangles`, `TryFaceFrameAPointNormal`), runtime-confirmed in Cimatron 2026. Two findings are baked in: there are **two** `ILmGenerator` interfaces (per-face is `interop.CimBaseAPI`), and the mesh comes back as an **XML string** whose floats must be parsed with `InvariantCulture`. Do not simplify those out.

## When to use

You need actual geometry — triangles and vertex normals — from a face or body: ray-casting / hit-testing against the surface, an undercut/overhang check, a custom export, area/curvature sampling, or anything that needs to walk the tessellation rather than the analytic surface. For a single analytic normal at a point (no mesh) use [surface-normal] instead — it's cheaper. For screen-space projection of the resulting points see [viewport-hud-overlay].

## Generate the mesh from a face

Cast the **face** (an `ICimEntity`) to **`interop.CimBaseAPI.ILmGenerator`**, set a chord tolerance, and `Generate` in XML mode. (Note: casting the *model* gives a different `interop.CimMdlrAPI.ILmGenerator` — for a single face use the `CimBaseAPI` one.)

```csharp
var lm = (interop.CimBaseAPI.ILmGenerator)face;   // face is an ICimEntity
lm.NormalTol = 1.0;                               // ~1 mm chord tolerance (mm-native; scale if units differ)
string xml = lm.Generate(interop.CimBaseAPI.ELMType.cmLmXML);
```

## Parse the XML mesh

The result is an XML document: root → `Body` → one or more `Face` nodes → `Vertex` nodes, each carrying position (`X/Y/Z`), normal (`NormalX/NormalY/NormalZ`), and surface params (`U/V`). Vertices are emitted in triangle order — **consecutive triples form triangles**. Parse floats with `InvariantCulture` so a comma-decimal locale doesn't corrupt them:

```csharp
// Sample vertex the generator emits:
// <Face ID="4013" Tolerance="0.0">
//   <Vertex ID="0" X="-152.741574" Y="-107.939343" Z="31.611007"
//           NormalX="-0.0" NormalY="-1.0" NormalZ="0.000011" U="1.0" V="9.531311"/>

var inv = System.Globalization.CultureInfo.InvariantCulture;
var xdoc = new System.Xml.XmlDocument();
xdoc.LoadXml(xml);

var tris = new List<System.Numerics.Vector3[]>();
foreach (System.Xml.XmlNode faceNode in xdoc.FirstChild.SelectSingleNode("Body").SelectNodes("Face"))
{
    var verts = new List<System.Numerics.Vector3>();
    foreach (System.Xml.XmlNode v in faceNode.SelectNodes("Vertex"))
    {
        verts.Add(new System.Numerics.Vector3(
            float.Parse(v.Attributes["X"].Value, inv),
            float.Parse(v.Attributes["Y"].Value, inv),
            float.Parse(v.Attributes["Z"].Value, inv)));
        // v.Attributes["NormalX"/"NormalY"/"NormalZ"] are the per-vertex normals if you need them.
    }
    for (int i = 0; i + 2 < verts.Count; i += 3)          // consecutive triples = triangles
        tris.Add(new[] { verts[i], verts[i + 1], verts[i + 2] });
}
```

To mesh a whole body/document, enumerate its bodies then faces (`IEntityQuery` → `cmBody` → `cmFace`) and tessellate each face — see [entity-picking] for the `IEntityQuery`/`EntityEnumType` query pattern.

## Why it goes wrong

| Symptom | Cause | Fix baked into the snippet |
|---|---|---|
| `InvalidCastException` casting to `ILmGenerator` | Cast the model (that's `interop.CimMdlrAPI.ILmGenerator`) when you wanted a face | Cast the **face** to `interop.CimBaseAPI.ILmGenerator` |
| Coordinates parse wrong / throw on some machines | Locale-sensitive `float.Parse` on a comma-decimal culture | Parse every float with `CultureInfo.InvariantCulture` |
| Empty / null node walk | Assumed a flat vertex list | Walk root → `Body` → `Face` → `Vertex`; triangles are consecutive vertex triples |
| Mesh too coarse / too heavy | Left `NormalTol` at a default | Set `NormalTol` to your chord tolerance (mm-native; scale for other units / small features) |

## Enum / signature values (ildasm-verify against your interop before shipping)

- `interop.CimBaseAPI.ILmGenerator` (cast from a **face** `ICimEntity`): `NormalTol` (double, mm chord tolerance), `Generate(ELMType)` → string.
- `interop.CimMdlrAPI.ILmGenerator` — the **model**-level generator (different interface, same name; don't confuse them).
- `interop.CimBaseAPI.ELMType`: `cmLmXML` (the parseable XML form), `cmLmSCB`, … — use `cmLmXML`.
- XML layout: root → `Body` → `Face` (attrs `ID`, `Tolerance`) → `Vertex` (attrs `ID`, `X`,`Y`,`Z`, `NormalX`,`NormalY`,`NormalZ`, `U`,`V`). Vertices are triangle-ordered.

## Variable names this snippet uses

| Name | Type | Role |
|---|---|---|
| `lm` | `interop.CimBaseAPI.ILmGenerator` | The face's mesh generator; `NormalTol` + `Generate`. |
| `xml` | `string` | The `cmLmXML` mesh document. |
| `tris` | `List<Vector3[]>` | Assembled triangles (three vertices each). |
| `inv` | `CultureInfo` | `InvariantCulture` for locale-safe float parsing. |

`Logger.LogInfo` / `LogException` are the project's helpers — mirror whatever the host plugin uses.
