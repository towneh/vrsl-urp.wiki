# Migrating from Built-in

Moving a world from the original [VR Stage Lighting](https://github.com/AcChosen/VR-Stage-Lighting) package, which targets the Built-in pipeline, to this one. The two can be installed at the same time. That is what makes the move incremental rather than all at once.

## Why both can coexist

Everything that could collide has a different name. Asset GUIDs differ. Shader names are `VRSL-URP/…` here against `VRSL/…` there. C# namespaces are `VRSL.URP` against `VRSL`. The DMX shader globals are `_VRSLU_DMX*` against `_Udon_DMX*`.

Each package runs its own decode chain and its own render passes, side by side. The cost of both is two decode chains. The benefit is comparing the old and new fixture in the same scene before you commit.

## The two menu items

Both appear only while the original package is present. Both match fixtures by the prefab they came from. You can run both again safely.

- **VRSL → URP → Migrate Scene Fixtures (Add URP Siblings)** places the matching URP fixture beside each original at the same world transform. It leaves the original in place. The URP fixture lights the scene under URP while the original keeps rendering under the old path. Compare them, then delete the originals.
- **VRSL → URP → Convert Custom Fixtures In-Place (Component + Material)** swaps the component and the material on fixtures you built yourself rather than from a stock prefab.

## Afterwards

If you remove the original package, any fixture that still referenced it keeps missing-script slots. The package cleans those up in memory whenever a scene opens. It does not mark the scene dirty, so there is no save prompt and nothing to do.

Two things that were true of the old package are not true here. Both remove a step:

- **No depth light.** The old package needed a scene light for depth and shipped a prefab for it. Depth now comes from the pipeline. A room with no lights in it at all still lights surfaces and renders beams.
- **No control panel for the shader globals.** The manager publishes the DMX grid textures itself and switches its decode textures to realtime. The panel that used to do that is not needed on the URP path.

One thing changed on purpose. A DMX fixture at full output is now half as bright as it was. `maxIntensity` is defined on the same scale as a URP spot light's Intensity. On fixtures that looked right before, double `maxIntensity`, or set `curveMod` to 1.
