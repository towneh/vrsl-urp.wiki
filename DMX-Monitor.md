# DMX Monitor

A live view of every channel in a universe, shaded by value, read from whichever DMX route is actually driving the scene. **VRSL → URP → DMX Config → DMX Monitor**. It is an ordinary editor window, so it docks beside the Inspector or floats.

## Why it exists

A lit scene hides most DMX faults. A patch off by one lights every fixture and moves every head, reading its neighbour's values, and it looks like a design decision. A universe that has stopped arriving keeps its last values on screen, so a static look and a dead feed are the same picture. A source that registered but never heard anything looks like no source at all.

The monitor separates those. It shows the values, where they came from, and how long ago each universe was last heard from. It never writes a channel.

It works in play mode only, because neither manager runs while the scene is stopped, and it says so rather than showing an empty grid.

## Reading it

The header names the route the fixtures are reading: a channel source publishing bytes, the video grid, or a warning that a source is registered but publishing no universes, in which case the fixtures have fallen back to the grid. That last state is the one worth a tool, because from the lights it is indistinguishable from having no source.

Three views:

- **Fixture**, 13 wide, one row per 13-channel fixture. A patch off by one shears diagonally across the page.
- **Desk**, 32 wide, with channel numbers on round boundaries, for finding a specific channel by eye.
- **Overview**, every universe at once, to see which are live before choosing one.

The last eight addresses of each universe are padding no desk can address, drawn in their own colour so a zero there is not mistaken for a dark fixture.

Three ramps: **Heat**, where lightness follows value; **Grey**, the byte as a grey level, for comparing against a desk; and **Change**, which shades by movement since the last sample. Change detects motion, not arrival: a source republishing the same values looks dark, exactly like one that stopped. For liveness read `last heard` in the status bar.

Hover a cell for the universe, channel, flat address, the value as a byte and as a fraction, and, where a fixture is patched there, which fixture and what the channel does for it.

## Verify

On the bytes route, **Verify** reads the channels back through the compute shader and compares them with what the source published, so an indexing or packing fault shows against live data. It costs a dispatch and a readback per sample and is off by default. A constant offset is an indexing fault; a value that looks like a neighbouring byte is a packing fault.

## Cost and limits

Nothing runs while the window is shut. Open, it samples at 30 Hz; on the bytes route without Verify that is a read of an array the manager already keeps. On the grid route it reads through the same decode the fixtures use, which does not implement the legacy or nine-universe grid modes; the window says so when it is on that route.

The reference for the window is [DMX-Monitor.md](https://github.com/towneh/vrsl-urp/blob/main/Documentation~/DMX-Monitor.md).
