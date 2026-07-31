# CAM (Manufacture) via the Fusion 360 API

Verified 2026-07-29 during a live modeling and CAM session that ran setup through posted G-code. The CAM API is thinner and less documented than the design API, and several documented-looking paths do not work. This is the path that does.

Scope note: setup creation in the tested sessions went through a bridge tool rather than raw scripting, so `SetupInput` specifics are not covered here. Everything below (operations, tools, generation, posting) is verified scripted code.

## Activating the CAM product

A fresh document has no CAMProductType, so anything that reaches for the CAM product fails with `failed to find product`. Create it by activating the Manufacture workspace once, then immediately return to Design, both in the SAME script:

```python
app.userInterface.workspaces.itemById('CAMEnvironment').activate()
app.userInterface.workspaces.itemById('FusionSolidEnvironment').activate()
```

Do not leave a script with CAMEnvironment as the active workspace. While Manufacture is active, `app.activeProduct` is a `CAM` object, not a `Design`, and any code that casts it to Design breaks (see [mcp-bridge-notes.md](mcp-bridge-notes.md) for how badly this can go through a bridge).

After activation, `cam = adsk.cam.CAM.cast(app.products.itemByProductType('CAMProductType'))` works from the Design workspace.

## Operation strategy names

The real strategy names on the tested build are NOT the `3d_adaptive` style names you may find elsewhere; `Operations.createInput()` rejects those. Working names include:

`adaptive`, `pocket_clearing`, `scallop`, `parallel`, `contour3d`, `steep_and_shallow`, `flat`, `horizontal`, `contour2d`, `pocket2d`, `adaptive2d`, `drill`, `bore`, `face`, `trace`, `slot`, `engrave`

Query `setup.operations.compatibleStrategies` for the authoritative list on your build.

Create operations like this:

```python
oi = setup.operations.createInput('adaptive')
oi.tool = tool
oi.displayName = 'Roughing'
op = setup.operations.add(oi)
```

Set parameters via `oi.parameters.itemByName('optimalLoad').expression = '4 mm'`. Wrap each parameter set in try/except; parameter names vary by strategy and a miss throws.

## Picking tools from the library

```python
toolLibs = adsk.cam.CAMManager.get().libraryManager.toolLibraries
folder = toolLibs.urlByLocation(adsk.cam.LibraryLocations.Fusion360LibraryLocation)
# walk child URLs, find the one containing 'milling' and 'metric'
lib = toolLibs.toolLibraryAtURL(url)
```

Filter tools by `t.parameters.itemByName('tool_type').value.value` (values like `'flat end mill'`, `'ball end mill'`) and `'tool_diameter'` (in cm, like everything else in the API).

## Generating toolpaths

`cam.generateAllToolpaths(False)` (and the per-operation variants) kicks off generation asynchronously. The returned `GenerateToolpathFuture` does NOT have a `wait()` method, so do not call it; if code crashes on `wait()` after the kickoff, generation is still running in the background, and re-triggering it duplicates work. Poll instead, per operation:

- `op.isGenerating` (still running)
- `op.hasToolpath` (done and produced something)
- `op.isGenerated` does NOT exist; referencing it throws

Keep each polling script short and sleep between polls outside Fusion rather than blocking inside a script.

## Post-processing

```python
pi = adsk.cam.PostProcessInput.create('1001', postPath, outFolder,
                                      adsk.cam.PostOutputUnitOptions.MillimetersOutput)
pi.isOpenInEditor = False
cam.postProcess(setup, pi)
```

Two traps:

- **Post configs live inside the webdeploy install**, at `<webdeploy production folder>\Applications\CAM360\Data\Posts\` (for example `fanuc.cps`). `cam.genericPostFolder` points at an empty cache directory, not the posts.
- **Fanuc posts require a NUMERIC program name.** A non-numeric name fails with `Program number 'NaN' is out of range`. Use something like `'1001'`.

## Simulation

There is no simulation API. Simulation is UI-only: select the operations in the browser, ACTIONS menu, Simulate (click the labeled menu item; the first icons in the dropdown post-process instead), enable Stock in the right panel, press play, scrub the timeline slider to jump ahead. "Simulate with Machine" renders the whole CNC machine. The machining-time stat shows at the bottom right of the status bar.
