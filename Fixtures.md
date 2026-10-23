# Fixtures

The fixture types, how to patch a DMX fixture so it reads the desk, and how to set up an AudioLink fixture so it reads the music. Field-by-field detail for every inspector control is in the [Fixture Configuration Reference](Fixture-Configuration-Reference). This page is the order to do things in.

## The two components

| Component | Driven by | Manager |
|---|---|---|
| `VRSLDMXRealtimeLight` | Channel values from a desk | `VRSL_DMXURPLightManager` |
| `VRSLAudioLinkRealtimeLight` | AudioLink's audio analysis | `VRSL_AudioLinkURPLightManager` |

A scene can carry both paths, each with its own manager and its own fixtures. The prefabs under `Runtime/Prefabs/` are fixture bodies with the right component already on them. They are the quickest way to a working rig. A DMX fixture prefab works on any grid layout, since the layout is set once on the manager (see [[DMX Sources]]), so the one set under `Runtime/Prefabs/DMX/` serves whatever layout the world uses.

## Fixture types

`fixtureType` on either component decides which fields the inspector shows and how the package shapes the cone.

| Type | What it is |
|---|---|
| `MoverSpotlight` | A moving head with a tight beam. Pan and tilt. |
| `MoverWashlight` | A moving head with a broad, soft beam. The cone stays bright across most of its width and feathers at the edge. |
| `StaticBlinder`, `StaticParLight` | Fixed fixtures. No pan or tilt. The cone points where the body points. |
| `StaticPointLight` (DMX only) | A fixed fixture that lights in every direction, for practicals and bar lights. |
| `Discoball` | A mirror ball. A point light whose dots come from a cubemap on the manager, turning about the fixture's up axis at `discoballSpinSpeed`. On DMX it is one channel, the dimmer, with its colour from the fixture's tint; on AudioLink it follows its band like any other fixture. The dots land on surfaces; `discoballBeams` draws them in the haze as well, at a cost per raymarch step, so it is off unless asked for. |
| `Custom` | Everything shown, nothing assumed. |

## Fields every fixture has

- **`maxIntensity`** is the output at full DMX or full audio level. It is on the same scale as a URP spot light's Intensity. A fixture at full output matches a URP spot set to the same number. Calibrate against a reference light rather than by eye.
- **`range`** in metres, past which the light stops.
- **Cone angle.** `spotAngle` on AudioLink fixtures, and on DMX fixtures `minSpotAngle` and `maxSpotAngle`, with the zoom channel moving between the two.
- **`emitterDepth`** pushes the apex of the cone back inside the fixture, so the beam leaves the lens with a real width rather than from a point. Around 0.3 to 0.5 m tends to read well on an LED bar.
- **`lensTransform`** is where the light comes from. The DMX movers ship with one; on your own geometry, add an empty child at the lens and assign it. Without one a DMX light comes from the centre of its first body renderer, or the object's root if it has none; an AudioLink light comes from `panTransform` while pan/tilt is on, otherwise the root.
- **`fixtureShellRenderers`** are the body renderers, and a blinder's lens flare, that show the same colour and intensity as the light: dark at black, lit as the desk says. On your own geometry, list every renderer that should glow with the fixture.

DMX movers add `enablePanTilt` and the travel, offset and invert settings for each axis, and take pan and tilt from the desk. AudioLink movers add `enablePanTilt` with `panTransform` and `tiltTransform`, and read the transforms you animate.

## Patching a DMX fixture

1. Give the fixture the universe and start channel that the desk sends it on. Universes count the way a desk counts them, from 1.
2. Choose the layout. The prefabs use VRSL's 13-channel layout, which runs pan, pan fine, tilt, tilt fine, zoom, dimmer, strobe, red, green, blue, gobo spin, gobo select and movement smoothing. Five-channel statics use `use5ChannelMode` and read dimmer, red, green, blue and strobe from five consecutive channels. Patch those five channels apart and set the body shader to its five-channel mode too, so the light and the body read the same data.
3. Turn off what the fixture does not use. `enableConeWidth` off on pars and blinders stops unrelated traffic on the zoom channel flickering their cone, and `enableStrobe`, `enableGobo` and `enableGoboSpin` follow the same logic.
4. Open **VRSL → URP → DMX Config → DMX Monitor** in play mode and hover the fixture's cells. The status bar names the fixture patched at each channel and what that channel does for it, so a patch off by one shows up before it costs a rehearsal.

Where the values come from, as a video grid or as bytes, is in [[DMX Sources]].

## Setting up an AudioLink fixture

1. Pick a **band**: bass, low mids, high mids or treble.
2. Pick a **colour source**: a fixed `emissionColor`, one of AudioLink's theme colours, ColorChord, or a colour read from a texture at `textureSamplingCoordinates`. The texture modes read the manager's `samplingTexture`, or AudioLink's own texture when that is empty.
3. Play a loud section and set `maxIntensity` for how bright full output should be. Then set `bandMultiplier` for how readily the fixture reaches full output from quiet audio.
4. Set `delay` to read the band's history rather than its present value. A row of fixtures with rising delays chases along the row.

Set `enableAudioLink` off to hold a fixture at full output regardless of the music. That is how a static fixture lives in an AudioLink scene.

## The gobo wheel

A gobo wheel is an asset listing the gobos your moving lights can project, slot 1 first. Every light in the scene uses one wheel: the managers link it from their **Gobo Wheel** field, and a gobo you add is there for DMX and AudioLink lights alike.

**Using the default.** The package ships a wheel with upstream VRSL's eight gobos in their usual order (Default, an open beam, then 5PointStar, 8PointStar, ApolloOrb, Spiral, Sticks, Swooshes and Triangles) and the Club Orion logo in slot 9. The manager prefabs link it, so a new scene needs nothing.

**How lights choose a slot.** A DMX light chooses from the first eight with its gobo channel, on upstream's ranges:

| Slot | DMX values |
|---|---|
| 1 | 0–44 |
| 2 | 45–74 |
| 3 | 75–104 |
| 4 | 105–134 |
| 5 | 135–164 |
| 6 | 165–194 |
| 7 | 195–224 |
| 8 | 225–255 |

A value exactly on the edge between two ranges (45, 75 and so on) may land on either; programme to the middle of a range. Slots past eight are for AudioLink lights, which pick any slot with `goboIndex` (1 for the first). `goboSpinSpeed` turns the gobo at 20° a second per unit, negative for the other way.

**Making your own.** Open **VRSL → URP → Gobo Wheel**. It shows which gobos each manager in the open scenes uses. From there:

- **Make an editable copy of the default…** puts a copy in your project, ready to add gobos to. The package's own wheel can't be edited, since it updates with the package.
- **New wheel…** starts one from upstream's eight.
- **Make a wheel from *manager*'s own gobos…** appears for a manager that keeps its own list.
- The slot list shows each gobo's thumbnail, name and DMX range; drag to reorder, and use + and − to add and remove. A gobo you add after slot 8 reads *AudioLink only*.
- **Use this wheel for every manager in the open scenes** links it from both managers at once. Undo puts them back.

Gobos are stored at the size of the largest one, so keep them all the same size: one 2048 gobo among 1024 ones makes every slot four times the memory, and the window names it when that happens. More slots cost memory, not frame time.

**Scenes made before gobo wheels.** A manager whose own gobo list isn't upstream's eight keeps using that list: the first time the editor looks at it, the default wheel comes off it and the Console says how to turn the list into a wheel. A manager holding upstream's eight takes the default wheel and gains slot 9. A manager with its Gobo Wheel empty always uses its own list, which is also what a world built before gobo wheels does.

**Both managers in one scene.** With a different wheel on each, the DMX manager's is the one every light uses (DMX shows are programmed against it), unless it has no gobos at all. The managers' inspectors and the window say so; link the same wheel from both to make it what you see.

## The discoball's dots and ball

Every discoball in a scene throws the same pattern, `discoballCubemap` on the manager. With both managers in a scene it's the DMX manager's, or the AudioLink manager's when the DMX one has none. The shipped prefabs carry the stock mirror-ball cubemap; any cubemap works, and a coloured one tints its dots. With no cubemap assigned a discoball lights as a plain point light. The prefabs are `VRSL-DMX-Discoball-1CH` and `VRSL-AudioLink-Discoball`.

The ball turns with its dots, about the fixture's up axis at the same speed, while the world runs. It is the fixture's `lensTransform`, shown as **Ball** in the inspector's Discoball section, and the prefabs set it to their sphere. On a discoball of your own, set it to the mesh that should turn; left empty, the ball stays still while the dots go on turning, from the fixture's own position. The prefabs' sphere is a mirror, so what it shows comes from the world's reflection probes: bake or place one around it, or it reads dark.

## Keeping light in a room: light zones

Realtime light goes through walls. Nothing renders the scene from a fixture's point of view, so a spot aimed at a wall also lights whatever is behind it, beams included. A light zone stops that: its boxes mark the space a light may reach, and a light in the zone lights nothing outside them.

To set one up:

1. Add **VRSL → Light Zone** to an empty GameObject. It starts with one box, drawn as an orange wire box in the scene view.
2. Size and place the box to fill the room. Put each face that should stop the light **inside** the wall, not on its surface: half way through is right, and a wall 1 cm thick is enough. A face left on the surface lights some of the wall and not the rest.
3. For a room that isn't a box, add more **Light Zone Box** components on children of the zone. The zone is everything inside any of its boxes, so an L-shaped room is two boxes, and they can overlap.
4. Put the fixtures in the zone. Set **Zone** on each fixture, or put the zone on a GameObject above the rig: a fixture with no zone set takes the nearest one above it in the hierarchy. The fixture's inspector says which zone it ends up in.

Worth knowing:

- **Nothing inside a zone blocks light.** A pillar, a DJ booth or an avatar between a fixture and the wall behind it still lets the light through to the wall. The zone only stops light leaving the space.
- A zone limits the light a fixture casts: surface light, beams, the disco ball's dots on surfaces and in the haze, and gobos. The fixture's own lens flare and body glow aren't limited.
- A fixture is in one zone at a time. Fixtures that should share some spaces but not others take a zone each, with copies of the boxes they share.
- A zone switched off stops limiting its lights, and they light as if they had none. A zone that is on with every box switched off keeps its lights dark.
- A room that changes (a partition raised, a ceiling lowered) is boxes switched on and off. Moving the zone, switching boxes, animating a box's size and moving a box or a rig in or out of a zone are picked up by themselves, and so are edits made in the editor in Play mode. A script that moves or resizes one box on its own calls `Refresh()` on the zone afterwards. `SetZone()` on a fixture moves it to another zone while the world runs, and works from a UnityEvent.
- A scene with no zones costs what it did before. A zoned light costs a box test on each pixel it lights, and its beams are marched only across the part of the view inside its zone, which is often shorter.

## Lighting fixture bodies with LTCGI screens

With [LTCGI](https://github.com/PiMaker/ltcgi) 1.7.4 or newer in the project, a video wall can light the fixtures' housings as it lights the room. The par, blinder, flasher and light bar bodies and the spot and wash mover bodies take it; the multi-channel bar, the 6x4 strobe and the AudioLink bodies don't. It's off by default, and a project without LTCGI needs nothing.

To switch it on, leave the package's materials alone and make your own:

1. In the Project window, right-click the fixture's body material in the package (for example `VRSL-ParLight-FixtureMat-Horizontal` under `Runtime/Materials/Lights/DMX/`) and choose **Create > Material Variant**, saving it in your own `Assets` folder.
2. On the variant, tick **Lit by LTCGI Screens**. It's the variant's only change, so anything the package changes on the original later still reaches it.
3. Put the variant on your fixtures' body renderers in place of the original.

LTCGI's controller lights the renderers whose material has the toggle on; a screen set to light only listed renderers needs them on its list, as any other renderer would. Ticking the box in the inspector sets the `_VRSL_LTCGI` float and turns on the `_VRSL_LTCGI` keyword. A script has to do both. With the float alone, LTCGI lights the renderer but the shader draws without LTCGI, so the body gets none of the screen's light.

Each lit body runs LTCGI's work for every screen on its pixels. On desktop, a club with nine screens measured no difference in frame time with its bodies lit. Quest hasn't been measured, so leave it off there until you've checked the frame time.

## Switching fixtures on and off at runtime

The manager follows its realtime fixtures by itself. Switch a fixture's GameObject, or anything above it, off or on while the world runs, or spawn a fixture prefab, and its light and beam go or come back by the next frame. Switching off the fixture's component (`VRSLDMXRealtimeLight` or `VRSLAudioLinkRealtimeLight`) stops its light and beam too, but its body keeps glowing with the show; switch the GameObject off to hide the whole fixture. However many fixtures switch in one frame, the manager collects them once, so hiding a whole room at a time is fine. `RefreshFixtures()` is still there and does no harm, but nothing needs to call it.

After you change a DMX fixture's settings by script, call `MarkConfigDirty()`; after you change its address, call `ApplyAddress()` on the fixture. The manager reads AudioLink fixtures every frame, so they need neither.
