# ✂️ Video Clipper

Trims videos and cuts several clips from one file, entirely in the browser. Videos are never uploaded.

## Features

- Drop in MP4, WebM, MOV or MKV files, including recordings from the [HD Screen Recorder](../video-recorder)
- Timeline with thumbnails and draggable start/end handles, or type exact times (`1:23.5`)
- Frame-by-frame stepping, selection playback, and loop
- **Clip list:** mark several clips, then export them one at a time or all at once
- **⚡ Fast mode:** lossless stream copy, nearly instant. The cut snaps to the nearest keyframe
- **🎯 Precise mode:** frame-accurate cut that re-encodes with a quality setting you choose
- Optional resize (4K down to 480p), MP4 or WebM output, and audio removal

## Shortcuts

| Key | Action |
|-----|--------|
| `Space` | Play / pause |
| `I` / `O` | Set start / end at the playhead |
| `←` / `→` | Step 1 second (`Shift` = 1 frame) |
| `A` | Add the selection to the clip list |

## How it works

Built on [Mediabunny](https://mediabunny.dev) (loaded from a CDN), which reads and writes the video file directly in the browser and uses WebCodecs to re-encode. It needs an internet connection the first time the page loads.
