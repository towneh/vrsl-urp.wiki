# Migrating from Built-in

Moving a world from the original [VR Stage Lighting](https://github.com/AcChosen/VR-Stage-Lighting) package, which targets the Built-in pipeline, to this one. The two can be installed at the same time, and that is what makes the move incremental rather than all at once.

## Why both can coexist

Everything that could collide is named differently: asset GUIDs, shader names (`VRSL-URP/…` here against `VRSL/…` there), C# namespaces (`VRSL.URP` against `VRSL`), and the DMX shader globals (`_VRSLU_DMX*` against `_Udon_DMX*`). Each package runs its own decode chain and its own render passes, side by side. The cost of having both is two decode chains running; the benefit is comparing the old and new fixture in the same scene before committing.

## The two menu items

Both appear only while the original package is present, both match fixtures by the prefab they came from, and both can be run again safely.

- **VRSL → URP → Migrate Scene Fixtures (Add URP Siblings)** places the matching URP fixture beside each original at the same world transform and leaves the original in place. The URP fixture lights the scene under URP while the original keeps rendering under the old path. Compare, then delete the originals.
- **VRSL → URP → Convert Custom Fixtures In-Place (Component + Material)** swaps the component and the material on fixtures you built yourself rather than from a stock prefab.

## Afterwards

Removing the original package leaves missing-script slots on any fixture that still referenced it. Those are cleaned up in memory whenever a scene opens, without marking the scene dirty, so there is no save prompt and nothing to do.

Two things that were true of the old package are not true here, and both remove a step:

- **No depth light.** The old package needed a scene light for depth and shipped a prefab for it. Depth comes from the pipeline now; a room with no lights in it at all still lights surfaces and renders beams.
- **No control panel for the shader globals.** The manager publishes the DMX grid textures itself and switches its decode textures to realtime, so the panel that used to do that is not needed on the URP path.

One thing changed on purpose: a DMX fixture at full output is now half as bright as it was, because `maxIntensity` is defined on the same scale as a URP spot light's Intensity. Double `maxIntensity`, or set `curveMod` to 1, on fixtures that looked right before.
