---
name: fusion360-api
description: Autodesk Fusion 360 Python API scripting. Use when writing, debugging, or reviewing code against adsk.core, adsk.fusion, or adsk.cam, whether run in Fusion's script editor, an add-in, or through an MCP bridge. Encodes verified API idioms and the recurring gotchas (units, constructors, construction planes, booleans, fillets, stale handles, CAM strategy names, toolpath polling) that cost the most rework in practice.
---

# Fusion 360 API field notes

Working notes from ~400 live code iterations against the Fusion API. Read the relevant file BEFORE writing Fusion Python; the whole point is to not rediscover these bugs.

- [api-gotchas.md](api-gotchas.md): read before any design/geometry scripting. Contains the standard preamble (start scripts from it) and the gotcha bestiary.
- [cam.md](cam.md): read before any CAM/Manufacture work. Real strategy names, product activation, tool library iteration, toolpath polling, post-processing.
- [mcp-bridge-notes.md](mcp-bridge-notes.md): read only if driving Fusion through an MCP server. Timeouts, retry duplication, workspace deadlocks.

Non-negotiables that apply everywhere:

1. The API is in centimeters. Convert mm explicitly.
2. `Point3D` / `Vector3D` have no constructors; use `.create()`.
3. `TemporaryBRepManager.booleanOperation` mutates its first argument and returns a bool. Never reassign from its return value.
4. After any timeline edit, re-fetch body handles by name; old references are dead.
5. After programmatic sketch edits, call `design.computeAll()` and verify the geometry actually changed.
6. Verify features after adding them (`feature.faces.count`, body volumes). A feature can land in the timeline and do nothing.
