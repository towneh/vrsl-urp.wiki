# Architecture

How the package works inside is documented with the package, in [`Documentation~/URP-Realtime-Volumetric-Lights.md`](https://github.com/towneh/vrsl-urp/blob/main/Documentation~/URP-Realtime-Volumetric-Lights.md), so that it moves with the code. This page is the map of that document for someone deciding whether to read it.

## The shape of a frame

1. **Decode.** Once per frame, a compute shader turns the DMX grid or channel buffer, or AudioLink's texture, into one record per fixture: position, direction, colour, intensity, cone, gobo. Every camera in the frame reads the same records.
2. **Surface prepass.** Per camera, the opaque geometry is drawn once more with an override shader that captures each surface's own colour, gloss and metal values. Where URP already draws a normals prepass, VRSL reads that instead of drawing its own.
3. **Tile cull.** Per camera, a compute pass works out which fixtures reach each 16 by 16 pixel tile of the screen, so the two passes that follow loop only over those.
4. **Lighting pass.** A full-screen pass adds every reaching fixture's light to each pixel with a real BRDF against the captured surface data, and optionally traces contact shadows.
5. **Volumetric pass.** A half-resolution raymarch through each fixture's cone where it crosses the view ray, then a bilateral upsample onto the frame.

All of it is injected at runtime from the manager, so no renderer feature is needed and no project setting is touched.

## Sections of the reference, and who they are for

| Section | Read it if |
|---|---|
| Requirements, and where the normals come from | You are checking the package against your renderer configuration |
| Pipeline overview, GPU data structs, lighting library | You are writing a shader or a tool that reads the fixture records |
| Compute pass details | You are changing how DMX or AudioLink decodes |
| Surface lighting pass, contact shadows, tiled culling | You want to know what the surface response does and what it costs |
| Volumetric pass, quality levels, density model | You want to know what the beams do and why they cost what they cost |
| Depth requirements | You are authoring an opaque shader for a fixture and want it to survive depth priming |
| Camera selection | You have mirrors or camera props |
| Known limitations | Before filing an issue |

## What the package does not do

- No shadow maps. Contact shadows cover the near field off the depth buffer; a wall across the room does not block a beam.
- No ambient occlusion in the surface response.
- No smoothness or metallic maps, only the scalar material values.
- No light on transparent geometry.
- No support for the nine-universe DMX grid mode.
- The DMX and AudioLink paths cannot light the same camera at once; the last one scheduled wins.
