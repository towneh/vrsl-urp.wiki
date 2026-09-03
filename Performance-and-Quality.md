# Performance and Quality

What the package costs, the one control that sets it, and how to measure your own scene rather than guess.

## The quality level

`quality` on the manager is the cost control. Its three levels have fixed costs, set in code, so a level costs the same in every scene and there is no hidden knob to find later.

| Level | What you get | What it costs |
|---|---|---|
| `Off` | Surfaces still lit. No beams, no contact shadows, and nothing allocated for either. | The surface pass alone. |
| `Standard` | Beams and contact shadows at the budget the package shipped with. The default. | Suits most worlds. |
| `High` | The same look with a finer march through the beams and a longer contact-shadow trace. | More per pixel. Wide cones, long throws and dense haze are where it shows. |

Everything else on the manager under **Volumetrics** changes the look at a fixed price: density, anisotropy, tint, intensity and scene-fog coupling. Set those freely. At `Off` the inspector greys them out and says why, rather than hiding them.

**Contact shadow strength** is separate, and off by default. Each fixture traces the depth buffer towards itself from every lit pixel, so it scales with fixtures per screen tile and is the most expensive part of the surface pass. It only shadows from geometry the camera can see, within a short distance: an avatar standing in a beam shadows the floor at its feet; a wall across the room does not.

## What costs what

- **Surfaces** cost by lit pixels times the fixtures that reach each screen tile. A rig of fifty fixtures all pointed at one floor costs more than fifty spread around a venue, because every tile carries all fifty.
- **Beams** cost by the pixels inside cones times the fixtures crossing each, times the samples along each crossing. The march samples only where a cone crosses the view ray, so a beam seen from the side costs little and a camera standing inside a cone costs the most.
- **Each extra camera** runs the whole light path again. Mirrors are the usual source; see [[Mirrors and Secondary Cameras]].
- **The surface prepass** is one extra opaque draw per camera, or none where URP already draws its own normals. In a scene full of avatars this is the part that grows with occupancy rather than with rig size. The **Lit surfaces** layer mask leaves expensive layers out of it; they still light, as plain mid-grey.
- **The decode** is one compute dispatch per frame and is not worth thinking about.

A screen tile lights with up to 256 fixtures. Past that, the extra ones contribute nothing and the scene is not lit as it was built. **Analyse This Scene** says when a rig is that dense from the current camera angle.

## Measuring your scene

**VRSL → URP → Performance → Analyse This Scene** needs no setup. It enters play mode, measures the scene at each quality level, and reports what the package costs in milliseconds and what turning things down would give back, in the form "volumetrics are costing 4.2 ms of an 11.0 ms frame, and quality Off returns that". It also says whether the scene fits a refresh-rate budget at each level.

The cost is measured by difference, with the managers enabled against disabled over the same frames, so the figure is what you get back by removing the package rather than a sum of pass timings. Every result carries its spread; a difference smaller than the spread is a reading of the machine, and the report says so.

For anyone changing the package, **Run Standard Sweep** and **Build Sweep Player** measure a fixed matrix in a built player, where there is a real GPU clock; the editor's batch mode reports none. Runs are compared with a stored baseline and refused across different hardware. `TESTING.md` covers that side.

## Diagnostics that read cost

**VRSL Diagnostics** on the manager reports, beside the health checks, how many fixtures reach the busiest screen tile, how many steps the beams took per fixture on average, how many fixtures were marched per pixel, and what share were skipped as too faint to see. A rig that reads dense there is one to spread out or point elsewhere; a step count sitting at the level's ceiling is one where `High` will show.
