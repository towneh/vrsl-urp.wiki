# Getting Started

From an empty project to a lit rig. Ten minutes if the example scene is enough, a little longer for a rig of your own.

## What you need

- Unity 6000.0 or newer.
- Universal Render Pipeline 17.0 or newer, in Forward or Forward+ mode. Deferred is not supported.
- AudioLink 3.1.2 or newer. The package depends on it, so it has to be installed even if your rig is DMX only.
- A desktop-class GPU. The beams are raymarched and the decode runs in compute shaders. Desktop VR and flatscreen are the targets; Quest is not.

## Install

In the Package Manager choose **Add package from git URL** and paste:

```
https://github.com/towneh/vrsl-urp.git
```

If you have cloned the repository, point `Packages/manifest.json` at the folder instead:

```json
"town.mr.vrsl-urp": "file:C:/path/to/vrsl-urp"
```

Nothing needs adding to your URP renderer. The package injects its render passes at runtime and never edits your pipeline asset. Run **VRSL → URP → Validate Renderer Setup** once after installing: it reads your pipeline asset and the open scene and reports, in plain terms, whether anything on your side needs changing. It is read-only.

## See it working first

Open one of the example scenes:

| Scene | Folder | Needs |
|---|---|---|
| `VRSL-ExampleScene-AudioLink-URPRealtimeLights` | `Runtime/Example Scenes/AudioLink-Scenes/` | Audio playing through AudioLink |
| `VRSL-ExampleScene-EditorViaOSC-Horizontal-URPRealtimeLights` | `Runtime/Example Scenes/DMX-EditorViaOSCScenes/` | A desk or DMX sender |
| `VRSL-ExampleScene-EditorViaOSC-Vertical-URPRealtimeLights` | `Runtime/Example Scenes/DMX-EditorViaOSCScenes/` | A desk or DMX sender |

The AudioLink scene lights up as soon as audio plays. The DMX scenes stay dark until something feeds them, which is correct rather than broken; see [[DMX Sources]] for the ways in.

## Build a rig of your own

1. **Add a light manager.** **VRSL → URP → Add Light Manager to Active Scene**. There is one manager per data path (DMX or AudioLink) and one of each per scene. It arrives with every shader and texture reference filled in. Its inspector opens with a single status line saying whether it is fully wired; if a reference ever goes missing, **VRSL → URP → Repair Manager Wiring** restores it.

2. **Add fixtures.** Drag prefabs in from `Runtime/Prefabs/DMX/` or `Runtime/Prefabs/AudioLink/`. Each is a fixture body with the light component already on it. To light from geometry of your own, add `VRStageLighting_DMX_RealtimeLight` or `VRStageLighting_AudioLink_RealtimeLight` to it and point `lensTransform` at where the light should come from.

   For an AudioLink rig, **VRSL → URP → AudioLink Config → Setup AudioLink Realtime Lights in Scene** adds and wires the component on every AudioLink mover in the scene in one go.

3. **Patch them.** A DMX fixture needs the universe and start channel the desk sends it on. An AudioLink fixture needs a frequency band and a colour source. [[Fixtures]] walks through both.

4. **Press play.** Surfaces light, and beams appear where a fixture points into the air.

## Tell whether it is working

Select the manager in play mode, right-click the component header and run **VRSL Diagnostics**. It prints one block saying whether the shaders compiled, whether the decode produced any fixture data, whether the tile cull is keeping it, whether the surface prepass is feeding the surfaces, and what the beams took. Most faults in a lighting pipeline look identical from outside, so this is the first thing to read when a scene is dark.

For DMX, **VRSL → URP → DMX Config → DMX Monitor** shows every channel of a universe live, which of the two DMX paths the fixtures are really reading, and how long ago each universe was last heard from. A patch that is off by one is obvious there and invisible in the lit scene.

## Where next

- [[Fixtures]] for the fixture types and their fields.
- [[Performance and Quality]] for the one cost control and how to measure your own scene.
- [[Mirrors and Secondary Cameras]] if your world has mirrors.
- [[Troubleshooting]] when something is dark.
