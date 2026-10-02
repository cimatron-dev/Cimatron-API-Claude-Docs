This is the canonical Cimatron **known-failures** reference: API calls that hang the application, fail with a bare `E_FAIL`/`E_INVALIDARG`, or need a precondition nothing in their signature mentions. It is loaded on demand by the `cimatron-api` reference skill and by any agent that writes modeling code. Check it **before** writing a procedure call, and before debugging one that "just returns E_FAIL". Edit here.

Every entry below was hit for real on CimatronE 2026.0 (SP2P1) and cost time to diagnose. Most were found by driving Cimatron through the API from outside the process, so the hang / E_FAIL behaviour is confirmed there. Where an entry has not also been reproduced inside a plugin, it says so. Do not remove an entry because the docs page for the call looks harmless; the docs are exactly where these are missing.

## Calls that hang the application

| Call | What happens | Do this instead |
|---|---|---|
| `cmHoleProcedure` (`IMdHole`) → `Execute` | Never returns. Cimatron pegs one core at 100% and the UI thread stops pumping, even for a d5 hole in a small slab, with Entities (points list), ReferenceEntity (face), Direction, Diameter and HoleOption all set. Cancelling the caller does not free the app; only killing `CimatronE.exe` recovers it, and unsaved work is lost. | Sketch a circle (`cmCircleProcedure` or a sketcher circle) at the hole position and **extrude-remove** it. Exact, and it works. |
| `IMdlrModel.GetQuickSplitManager().RunQuickSplitTool(...)` | Opens the interactive QuickSplit tool. Cimatron stops servicing API calls while the tool is open, so the caller blocks indefinitely. | Never call it from code. The QuickSplit manager is read-only for scripting (`get_QuickSplitIds`, `QuickSplitParams`); there is no API to create a QuickSplit. See the mold API limits page. |

Recovering from a hang: the app does not come back on its own. Save often in any test session that exercises an unfamiliar procedure.

## Calls that fail with a bare HRESULT

| Call | Symptom | Cause / fix |
|---|---|---|
| `IMdExtrude` → `Execute` | Bare `E_FAIL`. The single most common modeling failure. | **`Direction` must be set explicitly**, e.g. `new double[] { 0, 0, 1 }`. Nothing in the signature marks it required. |
| `IMdVolumeText.RefEntity = <entity>` | The **setter itself** returns `E_FAIL`, for a face from `IBody.GetFaces`, a face from a `cmFace` select, and the solid body alike. `cmVolumeTextProcedure` is unusable. Confirmed out-of-process; not yet tried in-process. | Use **`cmTextCurveProcedure`**: give it a `Plane` (an ordinary XY plane works) and a `Point`. It produces **one wire body per character**, with each glyph's counters (the holes in A, O, R) as extra wires in the **same** body. One extrude-add per letter renders the counters correctly; no separate hole subtraction is needed. |
| Any feature whose `BaseEntity` was bound before a boolean | `E_INVALIDARG` (not `E_FAIL`). Liveness checks (`IsAlive`, handle checks) do **not** catch it. | **Every add/remove rebuilds the solid**, so a body handle taken before it is stale. Re-select the solid immediately before each extrude/cut. There is no solid-body filter (`EFilterEnumType` has `cmFilterWireBody` but no solid twin): filter `cmBody` and pick by stable creation order. |
| Creating the main XY plane on a **new part** | *"Creating the XY main plane failed: The selected entity is not a UCS"*, even after `IMdlrModel.ActivateUcs`. | **A fresh part already contains an identity-matrix XY plane.** Select `cmPlane`, confirm `IPlane.Transformation.Matrix` is identity, and use that plane. (Building one with `cmPlaneProcedure`, `UcsEntity` = the raw `ICimEntity` from the UCS select, `Mode = cmPlaneModeMain`, `MainPlanesMode = cmXYMode` also works, but leaves a duplicate coincident plane.) |
| `cmDivideProcedure` with a **surface body** (runoff sheet) as the dividing tool | Bare `E_FAIL`, reproducibly, even with a correct pull vector and a runoff that clears the block on every side. Feeding loose faces instead "succeeds" and shatters the block. | No working API route found on 2026 or 2027. See the mold API limits page: script up to the impression, do the core/cavity split in the UI. |

## Before calling an unfamiliar member

- **Read the member's own doc page first**, not just the signature. Preconditions live in the prose ("created after the current selected node", "should not be in edit mode", "use RefEntity prior to RefPoint").
- **Boxed arrays.** Points, directions and limits are passed and returned as boxed `double[]` (`object`). Loose doubles or a `Vector3` fail.
- **Expect stale handles after any regenerate or boolean.** Re-query instead of caching entities across feature operations.

## Related

- [mold API limits] — what the mold/parting interops can and cannot build, and the procedure chain that does work.
- [display-figures], [viewport-hud-overlay] — interaction-teardown order (LIFO) is a separate, documented trap there.
