# Migrating from Built-in

Moving a world from the original [VR Stage Lighting](https://github.com/AcChosen/VR-Stage-Lighting) package, which targets the Built-in pipeline, to this one. The two can be installed at the same time, which is what makes the move incremental rather than all at once.

## Why both can coexist

Everything that could collide has a different name: the asset GUIDs, the shader names (`VRSL-URP/…` here against `VRSL/…` there), the C# namespaces (`VRSL.URP` against `VRSL`) and the DMX shader globals (`_VRSLU_DMX*` against `_Udon_DMX*`).

Each package runs its own decode chain and its own render passes, side by side. Having both costs two decode chains, and what it buys is the chance to compare the old and new fixture in the same scene before you commit.

## The two menu items

Both appear only while the original package is present, both match fixtures by the prefab they came from, and both can be run again safely.

- **VRSL → URP → Migrate Scene Fixtures (Add URP Siblings)** places the matching URP fixture beside each original at the same world transform and leaves the original in place. The URP fixture lights the scene under URP while the original keeps rendering under the old path, so you can compare them before deleting the originals.
- **VRSL → URP → Convert Custom Fixtures In-Place (Component + Material)** swaps the component and the material on fixtures you built yourself rather than from a stock prefab.

The sibling pass recognises every stock fixture prefab in Horizontal and Vertical mode, on both the DMX and AudioLink sides: the spot and wash movers, the blinder and par (13 and 5 channel), the laser, the discoball, the flasher, the light bars and the 6x4 strobe. Movers, blinders, pars and the discoball come across as realtime lights; the rest keep the same component they had, since those fixtures are still shader-driven here. The discoball is recognised in Legacy mode too, since its URP prefab serves every mode. Other Legacy-mode fixtures beyond the movers, blinder and par have no URP prefab and are left where they are; the summary names them so nothing is passed over silently.

The in-place pass recognises the DMX Static, AudioLink Static and AudioLink Laser components.

## Afterwards

If you remove the original package, any fixture that still referenced it keeps missing-script slots. The package cleans those up in memory whenever a scene opens, without marking the scene dirty, so there is no save prompt and nothing to do.

Two things that were true of the old package are not true here, and both remove a step:

- **No depth light.** The old package needed a scene light for depth and shipped a prefab for it. Depth now comes from the pipeline, so a room with no lights in it at all still lights surfaces and renders beams.
- **No control panel for the shader globals.** The manager publishes the DMX grid textures itself and switches its decode textures to realtime, so the panel that used to do that is not needed on the URP path. The panel that ships is an optional overlay for the local user, adjusting the managers' quality and intensity; see *The control panel* in [Fixture Configuration Reference](Fixture-Configuration-Reference).

One thing changed on purpose: a DMX fixture at full output is now half as bright as it was, because `maxIntensity` is defined on the same scale as a URP spot light's Intensity. On fixtures that looked right before, double `maxIntensity` or set `curveMod` to 1.
