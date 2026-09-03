# Mirrors and Secondary Cameras

Every camera that renders into a texture rather than to the player's view runs the whole light path again: the surface prepass, the tile cull, the lighting pass and the beams. Mirrors, portals and camera props all count. A world with two mirrors facing the stage draws the rig three times. This is the control that decides what those cameras get, and it is where a world with mirrors spends or saves.

## The policy

`secondaryCameraMode` on the manager, one of four values. It is decided per camera, per frame, from the camera alone, so mirrors that appear and disappear at runtime need nothing reset.

| Value | What a mirror gets | Cost against the main view |
|---|---|---|
| `Match` | Lit exactly like the main view, at the scene's level. | The same again per mirror. |
| `Reduced` (default) | Lit one level below the scene. A scene at `High` renders mirrors at `Standard`; a scene at `Standard` renders them at `Low`, a level only mirrors get, with beams at half the samples and no contact shadows. | Beams stay in the mirror at a lower price. At `High` this returns about a quarter of what mirrors cost; at `Standard` the saving is small unless the rig is dense. |
| `SurfaceOnly` | Surface lighting only. No beams in the mirror. | Removes the larger of the two passes. |
| `Skip` | Nothing. | Nothing, and a mirror pointed at the rig shows it. |

The `Low` level does not appear in the quality dropdown; it is reachable only through this policy. `Validate Renderer Setup` names the level each camera in the open scene would render at, so there is no need to work it out.

## What is always skipped

Whatever the policy says, VRSL never renders into reflection probes, editor previews, or a camera that feeds VRSL's own DMX decode. The last matters for correctness rather than cost: the lighting pass adds light onto whatever the camera is drawing, and on a camera whose target is the DMX grid that would brighten the channel values and arrive as nonsense DMX.

## A texture camera that is the player's view

A stream camera or a spectator view renders into a texture but is not a mirror. Register it with `VRSLCameraFilter.RegisterMainView(camera)` and it is lit in full at the scene's level whatever the policy says. Unregister it when it goes away.

## Choosing

Start at `Reduced`, which is the default. If mirrors are still the largest cost in **Analyse This Scene**, try `SurfaceOnly`: the room still looks lit in the mirror and the beams are the part people notice least there. Use `Match` only where a mirror is part of the look, and `Skip` where the mirror never sees the rig.
