# Fixtures

What the fixture types are, how to patch a DMX fixture so it reads the desk, and how to set up an AudioLink fixture so it reads the music. Field-by-field detail for every inspector control is in the [fixture configuration guide](https://github.com/towneh/vrsl-urp/blob/main/Documentation~/URP-Fixture-Configuration-Guide.md); this page is the order to do things in.

## The two components

| Component | Driven by | Manager |
|---|---|---|
| `VRStageLighting_DMX_RealtimeLight` | Channel values from a desk | `VRSL_URPLightManager` |
| `VRStageLighting_AudioLink_RealtimeLight` | AudioLink's audio analysis | `VRSL_AudioLinkURPLightManager` |

A scene can carry both paths, each with its own manager and its own fixtures. The prefabs under `Runtime/Prefabs/` are fixture bodies with the right component already on them, and are the quickest way to a working rig.

## Fixture types

`fixtureType` on either component decides which fields the inspector shows and how the cone is shaped.

| Type | What it is |
|---|---|
| `MoverSpotlight` | A moving head with a tight beam. Pan and tilt. |
| `MoverWashlight` | A moving head with a broad, soft beam. The cone stays bright across most of its width and feathers at the edge. |
| `StaticBlinder`, `StaticParLight` | Fixed fixtures. No pan or tilt; the cone points where the body points. |
| `StaticPointLight` | A fixed fixture that lights in every direction, for practicals and bar lights. |
| `Custom` | Everything shown, nothing assumed. |

## Fields every fixture has

- **`maxIntensity`** is the output at full DMX or full audio level, on the same scale as a URP spot light's Intensity. A fixture at full output matches a URP spot set to the same number, so you can calibrate against a reference light rather than by eye.
- **`range`** in metres, past which the light stops.
- **Cone angle.** `spotAngle` on AudioLink fixtures; `minSpotAngle` and `maxSpotAngle` on DMX fixtures, where the zoom channel moves between them.
- **`emitterDepth`** pushes the apex of the cone back inside the fixture so the beam leaves the lens with a real width rather than from a point. Around 0.3 to 0.5 m reads well on an LED bar.
- **`lensTransform`** is where the light comes from. The prefabs ship with one; on your own geometry, add an empty child at the lens and assign it, or the light will come from the object's root.
- **`fixtureShellRenderers`** are the body renderers whose lit lens should show the same colour and intensity as the light.

Movers add `enablePanTilt` and the travel, offset and invert settings for each axis. DMX movers take pan and tilt from the desk and rotate on the GPU; AudioLink movers read the transforms you animate.

## Patching a DMX fixture

1. Give the fixture the universe and start channel the desk sends it on. Universes count the way a desk counts them, from 1.
2. Choose the layout. The prefabs use VRSL's 13-channel layout: pan, pan fine, tilt, tilt fine, zoom, dimmer, strobe, red, green, blue, gobo spin, gobo select, and a movement smoothing channel. Five-channel statics (`use5ChannelMode`) read dimmer, red, green, blue and strobe from five consecutive channels; patch those five channels apart and set the body shader to its five-channel mode too, so the light and the body read the same data.
3. Turn off what the fixture does not use. `enableConeWidth` off on pars and blinders stops unrelated traffic on the zoom channel flickering their cone. `enableStrobe`, `enableGobo` and `enableGoboSpin` likewise.
4. Open **VRSL → URP → DMX Config → DMX Monitor** in play mode and hover the fixture's cells. The status bar names the fixture patched at each channel and what that channel does for it, so a patch off by one shows up before it costs a rehearsal.

Where the values come from, as a video grid or as bytes, is in [[DMX Sources]].

## Setting up an AudioLink fixture

1. Pick a **band**: bass, low mids, high mids or treble.
2. Pick a **colour source**. A fixed `emissionColor`, one of AudioLink's theme colours, ColorChord, or a colour read from a texture at `textureSamplingCoordinates`. Texture modes read the manager's `samplingTexture`, or AudioLink's own texture when that is empty.
3. Set `bandMultiplier` for how readily the fixture reaches full output from quiet audio, and `maxIntensity` for how bright full output is. Play a loud section and set `maxIntensity` first, then `bandMultiplier`.
4. `delay` reads the band's history rather than its present value. A row of fixtures with rising delays chases along the row.

Setting `enableAudioLink` off holds a fixture at full output regardless of the music, which is how a static fixture lives in an AudioLink scene.

## Gobos

Both managers hold a gobo wheel, a list of textures packed into one array. A DMX fixture selects a slot from its gobo channel; an AudioLink fixture selects one with `goboIndex`, where 1 is an open beam. `goboSpinSpeed` rotates it, negative for the other direction. The stock wheel is loaded onto a new manager automatically.

## Fixtures added at runtime

The manager collects its fixtures when it is enabled. After adding or removing fixtures while playing, call `RefreshFixtures()` on the manager; after changing a DMX fixture's settings by script, call `MarkConfigDirty()`. AudioLink fixtures are read every frame and need neither.
