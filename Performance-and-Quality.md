# Performance and Quality

What the package costs, the one control that sets it, and how to measure your own scene rather than guess.

## The quality level

`quality` on the manager is the cost control. Its three levels have fixed costs, set in code. A level costs the same in every scene, and there is no hidden knob to find later.

| Level | What you get | What it costs |
|---|---|---|
| `Off` | Surfaces still lit. No beams, no contact shadows, and nothing allocated for either. | The surface pass alone. |
| `Standard` | Beams and contact shadows at the budget the package shipped with. The default. | Suits most worlds. |
| `High` | The same look with a finer march through the beams and a longer contact-shadow trace. | More per pixel. Wide cones, long throws and dense haze are where it shows. |

Everything else under **Volumetrics** on the manager changes the look at a fixed price: density, anisotropy, tint, intensity and scene-fog coupling. Set those freely. At `Off` the inspector greys them out and says why, rather than hiding them.

**Contact shadow strength** is separate, and off by default. Each fixture traces the depth buffer towards itself from every lit pixel. The cost scales with fixtures per screen tile. It is the most expensive part of the surface pass. The shadows come only from geometry the camera can see, within a short distance. An avatar in a beam shadows the floor at its feet. A wall across the room does not.

## What costs what

- **Surfaces** cost by lit pixels, times the fixtures that reach each screen tile. Fifty fixtures pointed at one floor cost more than fifty spread around a venue. Every tile then carries all fifty.
- **Beams** cost by the pixels inside cones, times the fixtures crossing each, times the samples along each crossing. The march samples only where a cone crosses the view ray. A beam seen from the side costs little. A camera standing inside a cone costs the most.
- **Each extra camera** runs the whole light path again. Mirrors are the usual source. See [[Mirrors and Secondary Cameras]].
- **The surface prepass** is one extra opaque draw per camera, or none where URP already draws its own normals. In a scene full of avatars this part grows with occupancy rather than with rig size. The **Lit surfaces** layer mask leaves expensive layers out of it. They still light, as plain mid-grey.
- **The decode** is one compute dispatch per frame. It is not worth thinking about.

A screen tile lights with up to 256 fixtures. Past that, the extra ones contribute nothing, and the scene is not lit as it was built. **Analyse This Scene** says when a rig is that dense from the current camera angle.

## Measuring your scene

**VRSL → URP → Performance → Analyse This Scene** needs no setup. It enters play mode and measures the scene at each quality level. It reports what the package costs in milliseconds, and what a lower level would give back. The form is "volumetrics are costing 4.2 ms of an 11.0 ms frame, and quality Off returns that". It also says whether the scene fits a refresh-rate budget at each level.

The tool measures cost by difference. It captures the same frames with the managers enabled and with them disabled. The figure is what you get back by removing the package, not a sum of pass timings.

Every result carries its spread. A difference smaller than the spread is a reading of the machine, and the report says so.

For anyone changing the package, **Run Standard Sweep** and **Build Sweep Player** measure a fixed matrix in a built player. A player has a real GPU clock. The editor's batch mode reports none. The tool compares runs with a stored baseline and refuses to compare across different hardware. `TESTING.md` covers that side.

## Diagnostics that read cost

**VRSL Diagnostics** on the manager reports the health checks and four cost figures:

- how many fixtures reach the busiest screen tile
- the average steps the beams took per fixture
- the fixtures marched per pixel
- the share of fixtures skipped as too faint to see

A rig that reads dense there is one to spread out or point elsewhere. A step count at the level's ceiling is one where `High` will show.
