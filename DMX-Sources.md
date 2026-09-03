# DMX Sources

How the desk's channel values reach the fixtures. Two routes exist, a scene can carry both, and the [DMX Monitor](DMX-Monitor) tells you which one the fixtures are reading at any moment. The full reference, including the maths for framing a grid and how to write a source of your own, is in [DMX channel sources](https://github.com/towneh/vrsl-urp/blob/main/Documentation~/DMX-Channel-Sources.md).

## Route one: a video grid

A frame of video encodes channel values as coloured cells. The package decodes the frame on the GPU and the fixtures read the result. This is the original VRSL route, and it exists because a video frame was once the only way to get DMX into a world.

Anything that ends up as a texture will feed it: a screen-capture sender in the editor, a video player showing a stream that carries the grid. The manager's texture slots point at the decode chain and are filled in by **Add Light Manager to Active Scene**.

What to know about it:

- The grid is lossy by construction. Values pass through video compression and back, and the fixtures read a smoothed copy one frame behind.
- A 1080p frame carries three universes in horizontal mode, in a strip that costs a fifth of the picture.
- Where the grid is part of a larger picture, the corner UVs on the video output have to be set so the strip lands on the decode texture. **VRSL → URP → DMX Config → Add Basis DMX Video Output (Horizontal)** sets them up for a Basis media player, including the transpose that horizontal mode needs and that cannot be worked out by eye.

## Route two: bytes

Where the values already arrive as data, a channel source hands them to the manager and nothing is encoded or decoded. The fixtures read the exact bytes the desk sent.

[Truss](https://github.com/towneh/Truss) carries a desk's Art-Net inside a live H.264 stream, stamped into each frame as it passes through a relay, so the lighting data arrives wherever the video arrives and stays locked to the picture. A Basis media player showing that stream raises the data as it shows each frame.

To use it:

1. Have a `BasisMediaPlayer` showing the stream. The project needs `com.basis.mediaplayer`.
2. Select an object and run **VRSL → URP → DMX Config → Add Basis DMX Record Source (SEI)**. It adds the source component and points it at the player on that object or above it.
3. Set `minimumUniverses` to the size of the show, so the first cue does not have to grow the buffers.
4. Patch fixtures as usual. The stream's universe 0 is VRSL's universe 1.

The source takes over the moment it is enabled, whether or not data has arrived. If the stream reaches you through a service that re-encodes video, the data is stripped in transit and the fixtures go dark rather than falling back to the picture; the component's `RecordsDecoded` and `LastResult` fields say which it is, and the [DMX Monitor](DMX-Monitor) shows a registered source that is hearing nothing.

## Choosing

| | Bytes | Video grid |
|---|---|---|
| Fidelity | Exact | Lossy, and a frame behind |
| Survives a service that re-encodes video | No, silently | Yes |
| Needs the player to surface stream data | Yes | No |
| Integrity check | Every record carries a CRC; damaged ones are dropped and counted | None |
| Capacity | Whatever the bitrate allows | Three universes per 1080p frame |
| Cost to the picture | None | A strip of the frame |

Use bytes wherever the player supports it. Keep the grid where the video path is not yours to control.

## Writing your own source

A component implementing `IVRSLDMXChannelSource` hands the manager blocks of channel values by universe and start address. Assign it to `VRSL_URPLightManager.Instance.ChannelSource` and the manager reads it every frame until it is cleared. The reference document covers the interface, the timing rules for movement smoothing, and the validation menu that reads the buffer back through the shader.
