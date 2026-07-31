# MCP bridge notes

Everything in this file is specific to driving Fusion through an MCP server (an agent bridge that injects Python into a running Fusion instance). None of it is Fusion API knowledge per se. It is kept because the failure patterns generalize to anyone building or using an agent-to-Fusion bridge; the specific tool names below belong to one home-grown server and will not match yours.

If you are scripting Fusion directly (script editor, add-in), skip this file.

## Route simple ops to dedicated tools

The single biggest token sink in agent sessions was large hand-written scripts that failed on a dumb API-plumbing bug and got regenerated nearly verbatim. If your bridge has validated one-shot tools for booleans, splits, holes, fillets, primitives, patterns, parameters, physical properties, and exports, use them instead of scripting. Reserve raw script execution for what actually needs it: multi-plane lofts of computed profiles, lattices and strut arrays, algorithmic point generation, bulk edge/face iteration with computed criteria, twist/morph forms, timeline surgery, and measurement sweeps.

## One script call = one transaction

The bridge wraps each script in a transaction, so a script exception rolls back the ENTIRE call (verified 2026-07-29). A late `AttributeError` after a successful extrude undid the extrude, its sketch, AND its construction plane; the timeline showed nothing. Do not "fix the last line and assume the rest landed." Re-run the whole script. This also means a harmless-looking mistake like setting `plane.isVisible` (no setter, throws) nukes everything the script just built.

## The Manufacture workspace bricks the bridge

While Manufacture is the active workspace, `app.activeProduct` is a `CAM` object. A bridge handler that unconditionally casts it to `Design` then fails on EVERY call, including raw script execution (`'CAM' object has no attribute 'designType'`), so no MCP call can recover the situation. The only way back is clicking Fusion's workspace dropdown by hand (or via desktop automation). Rule: any script that activates CAMEnvironment must switch back to FusionSolidEnvironment before it returns.

## Timeouts and retry duplication

- **A timeout (`-32001`) is not a failure.** Heavy ops (large lofts, big combines) can exceed the bridge's ~30 s call timeout while still completing inside Fusion. Do not blindly re-run. Ping the bridge, then re-query the scene to see whether the op actually landed. Retrying a combine that already ran double-applies it.
- **Worse: the MCP layer itself can RETRY a timed-out script, re-running the whole thing 1-2 more times** (verified 2026-07-03: duplicate `(1)`-suffixed sketches, doubled rim fillets, empty duplicate fillet features). After ANY timeout, audit for duplicates and delete the extras. Identical re-applied CUTS are geometric no-ops (safe), but re-applied fillets compound and re-run lofts double bodies. Where possible, write scripts idempotent (check-before-create by name).
- **The 30 s limit shapes polling.** Never write an in-script polling loop longer than ~25 s (relevant for CAM toolpath generation). Poll with short scripts and sleep between calls on the caller's side.

## Verify what the bridge actually did

Bridge handlers accumulate their own bugs on top of the API's. Examples from the tested server, kept as patterns to watch for in any bridge:

- A parameter-creation tool fed raw numbers as internal cm, so every created value landed 10x off. Fix on the caller side: set `expression = '5.0 mm'` with explicit units, then read the value back.
- Export tools ignored the requested output path and dumped to the user's Desktop with default names. Export, then check where the file actually is and move it.
- CAM tool handlers passed stale enum-style strategy names to `Operations.createInput()` (rejected), called a nonexistent `future.wait()` after kicking off toolpath generation (crashed AFTER starting it, so generation continued in the background; re-triggering would duplicate work), and built a bad post-processor path. The scripted equivalents in [cam.md](cam.md) are the working route.

The general lesson: after any bridge call, verify the result from the scene (body count, volumes, file on disk) rather than trusting the tool's success message.
