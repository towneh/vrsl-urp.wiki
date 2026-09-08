# DMX Sources

How the desk's channel values reach the fixtures. Two routes exist, and a scene can carry both. The [DMX Monitor](DMX-Monitor) tells you which one the fixtures read at any moment. The full reference is in [DMX Channel Sources](DMX-Channel-Sources). It includes the maths for framing a grid, and how to write a source of your own.

## Route one: a video grid

A frame of video encodes channel values as coloured cells, the package decodes the frame on the GPU, and the fixtures read the result. This is the original VRSL route, and it exists because a video frame was once the only way to get DMX into a world.

Anything that ends up as a texture will feed it, whether a screen-capture sender in the editor or a video player showing a stream that carries the grid. The manager's texture slots point at the decode chain, and **Add Light Manager to Active Scene** fills them in.

What to know about it:

- The grid is lossy by construction. Values pass through video compression and back. The fixtures read a smoothed copy one frame behind.
- A 1080p frame carries three universes in horizontal mode. The strip costs a fifth of the picture.
- Where the grid is part of a larger picture, set the corner UVs on the video output so the strip lands on the decode texture. **VRSL → URP → DMX Config → Add Basis DMX Video Output (Horizontal)** sets them for a Basis media player. It includes the transpose that horizontal mode needs, which cannot be worked out by eye.

## Route two: bytes

Where the values already arrive as data, a channel source hands them to the manager with no encoding or decoding in between, and the fixtures read the exact bytes the desk sent.

[Truss](https://github.com/towneh/Truss) carries a desk's Art-Net inside a live H.264 stream. It stamps the data into each frame as the video passes through a relay. The lighting data arrives wherever the video arrives and stays locked to the picture. A Basis media player that shows that stream raises the data as it shows each frame.

To use it:

1. Have a `BasisMediaPlayer` showing the stream, which needs `com.basis.mediaplayer` in the project. The player also has to surface the stream's user data as it plays; the media player Basis ships today does not, and the source says so in the console once and stays idle. A player that does raises `UserDataReceived`.
2. Select an object and run **VRSL → URP → DMX Config → Add Basis DMX Record Source (SEI)**. It adds the source component and points it at the player on that object or above it.
3. Set `minimumUniverses` to the size of the show, so the first cue does not have to grow the buffers.
4. Patch fixtures as usual, bearing in mind that the stream's universe 0 is VRSL's universe 1.

The source takes over the moment it is enabled, whether or not data has arrived. If the stream reaches you through a service that re-encodes video, the data is stripped in transit and the fixtures go dark rather than falling back to the picture. The component's `RecordsDecoded` and `LastResult` fields say which of those you have, and the [DMX Monitor](DMX-Monitor) shows a registered source that is hearing nothing.

## Choosing

| | Bytes | Video grid |
|---|---|---|
| Fidelity | Exact | Lossy, and a frame behind |
| Survives a service that re-encodes video | No, silently | Yes |
| Needs the player to surface stream data | Yes | No |
| Integrity check | Every record carries a CRC. The package drops damaged records and counts them | None |
| Capacity | Whatever the bitrate allows | Three universes per 1080p frame |
| Cost to the picture | None | A strip of the frame |

Use bytes wherever the player supports it. Keep the grid where the video path is not yours to control.

## Writing your own source

A component that implements `IVRSLDMXChannelSource` hands the manager blocks of channel values by universe and start address. Once assigned to `VRSL_URPLightManager.Instance.ChannelSource`, the manager reads it every frame until it is cleared. The reference covers the interface, the timing rules for movement smoothing, and the menu that reads the buffer back through the shader.
