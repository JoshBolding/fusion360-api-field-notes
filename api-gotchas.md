# Fusion 360 Python API: gotchas and verified idioms

Everything below was verified live against a running Fusion instance. Dates mark when a build-dependent behavior was last confirmed.

## The five that cost the most

If you read nothing else:

1. **The API is in centimeters.** Every dimension you pass is cm, no matter what the document units say.
2. **`booleanOperation` mutates arg1 and returns a bool.** Never reassign from its return value.
3. **Timeline edits kill your object handles.** After any `finishEdit` or feature add, re-fetch bodies by name.
4. **Features can "succeed" and do nothing.** Check `feature.faces.count` and body volumes after every add; the timeline entry proves nothing.
5. **A fillet that fails at one radius is not impossible, and a fillet error is not always geometric.** Inspect the exception before concluding anything; `createInput2` may simply not exist on your build.

## The preamble

Start scripts from this. It pre-empts the exact bugs that recur most.

```python
import adsk.core, adsk.fusion, traceback
app  = adsk.core.Application.get()
ui   = app.userInterface
des  = adsk.fusion.Design.cast(app.activeProduct)
root = des.rootComponent
tbm  = adsk.fusion.TemporaryBRepManager.get()

MM  = 0.1                                    # Fusion API is in CM; mm * MM = internal units
VI  = adsk.core.ValueInput.createByReal
PT  = lambda x, y, z: adsk.core.Point3D.create(x, y, z)    # NOT adsk.core.Point3D(x,y,z)
VEC = lambda x, y, z: adsk.core.Vector3D.create(x, y, z)

def plane_offset(ref, z_cm):                 # the ONLY reliable construction-plane idiom
    pin = root.constructionPlanes.createInput()
    pin.setByOffset(ref, VI(z_cm))
    return root.constructionPlanes.add(pin)

def union_temp(bodies):                      # tbm.booleanOperation MUTATES arg1 and returns a bool
    acc = bodies[0]
    for b in bodies[1:]:
        tbm.booleanOperation(acc, b, adsk.fusion.BooleanTypes.UnionBooleanType)
    return acc                               # NEVER: acc = (tbm.booleanOperation(...) or acc)

def body_by_name(name):                      # re-fetch after ANY finishEdit / timeline edit
    return next((b for b in root.bRepBodies if b.name == name), None)
```

## Plumbing gotchas

- **The API is in centimeters.** A 12 mm feature is `12 * MM`. This is the single most common source of geometry that is 10x the wrong size.
- **`Point3D` / `Vector3D` have no constructor.** `adsk.core.Point3D(x,y,z)` throws "No constructor defined." Always `.create(x,y,z)` (use `PT` / `VEC`).
- **Construction planes: the inline/short forms throw** `InternalValidationError` or a `ConstructionPlaneInput` type error. Use the `createInput` then `setByOffset` then `add` sequence in `plane_offset()` above. This was re-learned three times in one session.
- **Construction plane visibility is `isLightBulbOn`, not `isVisible`.** `plane.isVisible = False` throws `AttributeError: no setter`. Sketches use `isVisible`; planes use `isLightBulbOn`.
- **`TemporaryBRepManager.booleanOperation` returns a bool, not a body.** It mutates its first argument in place. Reassigning from the return value (`a = tbm.booleanOperation(...) or a`) silently turns `a` into `True` and explodes on the next iteration. Use `union_temp()`.
- **Stale handles after `finishEdit` / base features** throw `RuntimeError: 3 : input is null`. Body references captured before a timeline edit go dead. Re-fetch by name with `body_by_name()` afterward.
- **Never delete bodies mid-iteration.** You get "An API Object refers to a deleted Object." Collect targets into a list first, then delete after the loop.
- **Guard `None` from entity lookups before `.edges` / `.faces`.** `itemByName`, `findEntityByToken`, and face/edge filters return `None` (or empty) when nothing matches. Check before dereferencing, especially after a regen renamed or merged bodies.
- **Decoding SWIG errors:** `in method 'X', argument N of type 'Ptr< ... >'` means you passed the wrong type where an API object was expected, almost always `None` or a stray `bool`. Seen on `ConstructionPlanes_add` (a non-input) and `TemporaryBRepManager_booleanOperation` (the bool a prior op returned). It is a plumbing bug, not a geometry bug. Trace what that argument actually holds.
- **Library `Appearances.itemByName` THROWS `RuntimeError: 3 : invalid name` on a miss in some libraries**, unlike design-level collections that return `None`. Find appearances by scanning `ml.appearances.item(j).name` with a normalized compare, with try/except around each library.
- **Camera must be orthographic before extents/fit.** "Camera type must be orthographic for extents." Set `cam.cameraType = adsk.core.CameraTypes.OrthographicCameraType`, then reassign `viewport.camera = cam` before reading or setting `viewExtents` or fitting.

## Feature gotchas

- **Combine fails on empty tokens** with "Some input argument is invalid." `findEntityByToken` can return empties; filter to actual solid bodies before feeding a combine.
- **Fillet / chamfer "Compute Failed":** `InternalValidationError: !neutronCreatedFeatures.empty()` and/or `ASM_BL_CAP_COMPLEX - The fillet/chamfer could not be created at the requested size`. The radius is too large for the local geometry, or the edge chain ends mid-face. Do not re-run the same size. Shrink the radius, split one big fillet into several smaller per-edge ops, or extend the selection so the chain ends at a clean vertex.
- **`FilletFeatures.createInput2` may not exist on your build** (absent on the test build, verified 2026-07-03; throws `AttributeError`). Use the legacy path: `fin = filletFeatures.createInput(); fin.addConstantRadiusEdgeSet(edges, VI(r), False); filletFeatures.add(fin)`. A bare try/except around fillets will masquerade this API gap as "geometry won't fillet." Catch and inspect the exception before concluding the fillet is geometrically impossible.
- **`chamferFeatures.createInput2` DOES exist** (verified 2026-07-04, unlike the fillet one): `cin = chamferFeatures.createInput2(); cin.chamferEdgeSets.addEqualDistanceChamferEdgeSet(edgeCollection, VI(d), True); chamferFeatures.add(cin)`.
- **`filletFeatures.add` can "succeed" with 0 faces.** No exception, the feature lands in the timeline, and it cuts nothing. Always check `feature.faces.count` after adding; delete and retry (different radius or different edge) instead of trusting the add. Also verify you grabbed the right face first: boundary cuts (grooves, text) SPLIT planar faces, so an area or `next()` filter can select the wrong fragment. Pick by bounding-box extent.
- **Extrude cut may throw `No target body found to cut or intersect`** even when the tool volume clearly intersects the body. Set `input.participantBodies = [body]` explicitly on cut extrudes.
- **`thicken` / surface ops reject solid-body faces:** `RuntimeError: 3 : input face cannot be from solid body`. `ThickenFeatures.add` (and ruled/patch surfaces) need an open surface/patch body face, not a face of a solid. Build the surface first (loft or patch as a surface), then thicken that. Same family of restriction: a ruled surface needs a real open profile or sketch curve, and rejects a solid-body edge as "invalid profile."
- **Loft-station boundary edges are NURBS, not circles.** Profiles drawn as fitted splines produce spline edges, so `Circle3D`-based edge finders miss them. Find rim edges via face then outer loop (largest bounding box) instead.
- **API sketch edits do not auto-recompute downstream features.** Moving a sketch point or circle via `centerSketchPoint.move(...)` updates the sketch (worldGeometry confirms) but the dependent loft/combine/fillet keeps stale geometry and the body does not change. Call `design.computeAll()` after programmatic sketch edits, then re-verify with a probe. Do not trust the edit alone.
- **Editing an extrude's depth:** `extrude.extentOne.distance.value = <cm>` works directly and recomputes downstream.
- **STEP export needs a component, not a body.** `createSTEPExportOptions(path, body)` fails with `invlid argument geometry` (sic) on a body. Pass `des.rootComponent`.
- **`offsetFacesFeatures` on a `tbm.copy` of a body will REBIND to the source body's matching faces on the next recompute** (verified 2026-07-23). Offsetting the outer faces of a copy (pasted into a base feature) correctly shrank the copy immediately, but a later Combine's recompute re-resolved the face tokens and shrank the source body AND a second identical copy too, plus nicked an unrelated body. A volume ledger catches it: track each body's volume before and after every op, and a -18 cm3 total on a -6 cm3 op is the tell. Recovery that worked: bake the good result via `tbm.copy` into a fresh BaseFeature, then delete the offset/combine/work features; the source bodies snap back to their original volumes.
- **Inward-offset "core" of a hollow-shelled body** (for turning through-cuts into shallow surface recesses): copy body, then `offsetFacesFeatures.createInput(faces_list, VI(-depth))` on the outer faces only (classify outer vs cavity faces by ray-marching along face normals; internal faces re-enter material within ~12 mm), union the core with the cut body, bake, delete work features. A closed shell (`shellFeatures` with no face removed) FAILS on already-shelled bodies (`ASM_LOP_HOL_MULTI_SHELL`), so the offset-faces route is the one that works.
- **Surface-following groove/channel in ONE feature** (verified 2026-07-04): instead of a 50-section loft, sweep a fixed profile along a fitted spline of sampled surface points with `sin.orientation = adsk.fusion.SweepOrientationTypes.ParallelOrientationType` (the profile translates without rotating, so the cross-section stays in world XY) plus `sin.participantBodies = [body]` on the cut. Sample the surface via `pointContainment` bisection, subtract the desired depth per point, fit the spline through the offsets. The path must start on the profile plane at the profile's location.

## Sketch gotchas

- **Sketching on `xZConstructionPlane` maps sketch +y to world -Z.** A revolve profile drawn with +y as "up" comes out upside down. Either draw with negative y or flip afterward with a moveFeature rotation (pi about X through the origin).
- **NEVER add sketch dimensions to unconstrained script-drawn geometry** (verified 2026-07-04). One `addDistanceDimension` on a rectangle made of four loose lines let the solver mangle the sketch; the downstream extrude lost its profile and EDGE_REFERENCE_LOST cascaded across the timeline (recovered with two undos). A diameter dimension on a lone circle is safe (it pins one degree of freedom). For everything else, drive geometry by moving sketch points directly.
- **Parameters:** check `des.userParameters` BEFORE creating any; generative sessions often left a full set already. When setting values by script, prefer expressions with explicit units: `userParameters.itemByName(n).expression = '5.0 mm'`. Raw numeric values are interpreted as internal cm and land 10x off.
- **Repeated API delete/recreate of SketchText engrave features corrupts the document's DISPLAY** (verified 2026-07-22). Ghost text from deleted generations kept rendering (doubled glyphs) and SURVIVED save/close/reopen and document switching, while the BRep stayed provably clean (volume ledger plus glyph-floor-face count matched the character count). No amount of refresh, doEvents, or visibility toggling cleared it. Fix: rebuild in a FRESH document and engrave labels in ONE pass, then never edit them again. Verify text via geometry audit (floor faces at engrave depth == glyph count), not screenshots. Note that `saveAsImageFile` renders the same corrupted display the user sees.

## Verified working idioms (2026-07-04)

- `sketchEllipses.add(centerPt, majorAxisPt, pointOnEllipse)`: major axis = center to majorAxisPt, third point sets the minor.
- Resizing a fitted-spline station: move each `spline.fitPoints` point with `sketchPoint.move(Vector3D)`, wrapped in `sk.isComputeDeferred = True/False`, then `des.computeAll()`. A 127-item timeline recomputed healthy this way.
- In-viewport render for visual checks: set an orthographic camera (eye/target/upVector plus `viewExtents`, `isSmoothTransition = False`), `vp.refresh()`, then `vp.saveAsImageFile(path, w, h)`. Script-created sketches default to visible; set `isVisible = False` before shooting.
- **Section analysis is not exposed on current builds:** `root.analyses` does not exist (`'Component' object has no attribute 'analyses'`). For a cross-section view, point an orthographic camera down the axis and screenshot.

## Working practices

- **Checkpoint with exports.** STL and F3D exports are cheap; export after each accepted milestone so a rejected experiment rolls back without re-deriving the good geometry.
- **Keep a volume ledger.** Record each body's volume before and after every mutating op. It is the fastest way to catch a feature that silently did nothing, did too much, or hit the wrong body.
- **Re-establish helpers per document.** Helper bindings (camera/render, etc.) are lost on a new document or major rollback. Re-run the preamble rather than assuming state persists.
