# VRSL for URP

Stage lighting for Unity 6 worlds on the Universal Render Pipeline: moving heads, washes, pars and blinders that light the room and put beams in the air, driven from a lighting desk over DMX or from the music through AudioLink.

This wiki holds the guides: how to do things, in order, in plain language. The reference that lists every field and explains how the package works ships with the package itself under `Documentation~/`, and each guide links to the part of it that applies. If a guide and the reference ever disagree, the reference is the one that moves with the code; say so in an issue.

## Guides

| Guide | What it covers |
|---|---|
| [[Getting Started]] | Install, a first rig in ten minutes, and how to tell it is working |
| [[Fixtures]] | The fixture types, patching DMX fixtures, setting up AudioLink fixtures, movers |
| [[DMX Sources]] | Getting DMX into the world: as a video grid, or as bytes inside a live stream |
| [[DMX Monitor]] | Seeing every channel live, and which path the fixtures are reading |
| [[Performance and Quality]] | The quality level, what things cost, and measuring your own scene |
| [[Mirrors and Secondary Cameras]] | What mirrors, portals and camera props get, and what each choice costs |
| [[Troubleshooting]] | Symptoms, causes, and the four tools that separate them |
| [[Migrating from Built-in]] | Moving a world from the original VR Stage Lighting package |
| [[Architecture]] | Where to read about how it works inside |

## Reference, shipped with the package

- [Fixture configuration guide](https://github.com/towneh/vrsl-urp/blob/main/Documentation~/URP-Fixture-Configuration-Guide.md): every inspector field on both managers and both fixture components
- [DMX channel sources](https://github.com/towneh/vrsl-urp/blob/main/Documentation~/DMX-Channel-Sources.md): the two DMX paths in depth, framing a grid, writing a source
- [DMX Monitor](https://github.com/towneh/vrsl-urp/blob/main/Documentation~/DMX-Monitor.md): the window, view by view
- [Realtime and volumetric lights](https://github.com/towneh/vrsl-urp/blob/main/Documentation~/URP-Realtime-Volumetric-Lights.md): the pipeline, its GPU data, the performance model, depth requirements, known limitations
- [CHANGELOG](https://github.com/towneh/vrsl-urp/blob/main/CHANGELOG.md) and [TESTING](https://github.com/towneh/vrsl-urp/blob/main/TESTING.md)
