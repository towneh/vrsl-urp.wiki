# Troubleshooting

Most faults in a lighting pipeline look the same from outside: nothing is lit. Four tools separate them, and the first one is the place to start.

## The tools

| Tool | What it answers |
|---|---|
| **VRSL Diagnostics** (select the manager in play mode, right-click the component header) | Did the shaders compile, did the decode produce fixture data, is the tile cull keeping it, is the prepass feeding the surfaces, and what did the beams take. One block in the Console. |
| **VRSL → URP → Validate Shaders** | Whether every package shader compiled. A full-screen shader that fails draws nothing rather than drawing wrong, so a compile error reads as a dark scene. |
| **VRSL → URP → Validate Renderer Setup** | Which renderer each camera uses, its depth-priming and MSAA modes, whether the prepass covers the layers your fixtures sit on, what each camera renders at under the secondary-camera policy, and any opaque shader in the scene missing a depth pass. It reads and reports; it changes nothing. |
| **VRSL → URP → DMX Config → DMX Monitor** | Every channel live, which DMX route the fixtures are reading, and how long ago each universe was heard from. See [[DMX Monitor]]. |

## Symptoms

| Symptom | Likely cause, and what to do |
|---|---|
| Nothing lit at all | A full-screen shader did not compile. Run **Validate Shaders**. If the shaders are fine, **VRSL Diagnostics** says whether any fixture decoded a value at all; none means the data is not arriving, so check the DMX route or that audio is reaching AudioLink. |
| Everything lit a flat mid-grey | The manager's `surfacePropertiesShader` is empty, so no surface data is captured, or the surfaces sit on a layer left out of **Lit surfaces**. |
| No beams | `volumetricShader` empty, `volumetricIntensity` at 0, or `quality` at `Off`. |
| Beams show visible stepping | Set `quality` to `High`. Wide cones, long throws and dense haze show it before a narrow spot does. If the stepping is a regular pattern rather than fine grain, say so in an issue. |
| Fixture bodies dark while the light they cast works | The bodies read the DMX grid textures the manager publishes. Check the manager's texture slots, including the strobe timer, and that it is switched on. |
| DMX values plausible but wrong | Addressing. A fixture patched one channel off reads its neighbour's values and still looks deliberate. Open the DMX Monitor: a patch off by one shears diagonally. Check `use5ChannelMode` matches how the fixture is patched, since a five-channel fixture read as thirteen picks up its neighbours. |
| A DMX fixture is half as bright as in an older version | Intended. `maxIntensity` is now on the same scale as a URP spot light's Intensity. Double it, or set `curveMod` to 1. |
| Fixtures lit, but a source that should be feeding them is not | The DMX Monitor's header says whether a channel source is publishing or has fallen back to the grid. A source that registered but hears nothing looks, from the lights, like no source at all. |
| Beams missing in a mirror | The secondary-camera policy on the manager. See [[Mirrors and Secondary Cameras]]. |
| A fixture body vanishes when depth priming is on | Under priming URP only draws geometry whose depth pass matches its forward pass. **Validate Renderer Setup** names any opaque shader in the scene without one. Every shader the package ships has both, so this points at a custom shader. |
| Surfaces light as if flat under priming with MSAA on | A known limitation on renderers that prime with MSAA, which stock URP does not do and some hosts patch in. The surfaces still light, without their own colour and gloss. Tracked in `TESTING.md` as S14. |
| Frame time worse than expected | In order: `quality` to `Standard` or `Off`; contact shadow strength to 0 if you do not need it; check `lightCullShader` is assigned, because without it both passes loop every fixture on every pixel. Then **Analyse This Scene**, which says what is costing what. |
| Par, blinder, laser or discoball bodies wrong in VR | Known issue, in `CHANGELOG.md`. Moving heads, surface lighting and beams are unaffected. |
| The manager's inspector says a reference is missing | **VRSL → URP → Repair Manager Wiring** fills every reference from the package's own assets. Four of them are optional and say "leave empty" in their tooltips. |

## Reporting a problem

Say which tools you ran and what they said, the Unity and URP versions, whether the renderer is Forward or Forward+, the depth-priming and MSAA modes from **Validate Renderer Setup**, and whether it was desktop or a headset. The `TESTING.md` rows are the language the package is verified in; naming one that fails is the fastest report there is.
