# Free Tools

Free tools that run entirely in your browser. There's nothing to install and no sign-up, and your files never leave your computer.

| Tool | What it does | Folder |
|------|--------------|--------|
| 🎥 **HD Screen Recorder** | Records screen, microphone and webcam together. The camera can be a circle, square, rounded or wide shape, placed anywhere | [`tools/video-recorder`](tools/video-recorder) |
| ✂️ **Video Clipper** | Trims videos and cuts several clips, either losslessly or frame-accurately | [`tools/video-clipper`](tools/video-clipper) |

## How to use

- **Online:** turn on GitHub Pages for this repo (Settings → Pages → Deploy from branch → `main` / root). The tools will then be at `https://220303bibekbharati.github.io/freeTools/`.
- **Offline:** download the repo and open `index.html` in Chrome or Edge. If the browser blocks the camera or screen capture on `file://`, run `npx serve` in the folder and open the `http://localhost` link it prints.

## Project structure

```
freeTools/
├── index.html              # landing page that links to every tool
├── README.md
└── tools/
    ├── video-recorder/
    │   ├── index.html      # the tool (one self-contained file)
    │   └── README.md
    └── video-clipper/
        ├── index.html
        └── README.md
```

### Adding a new tool

1. Create `tools/<tool-name>/` (lowercase, hyphenated) with an `index.html` and a `README.md`.
2. Add a card for it to the root `index.html` and a row to the table above.
3. Link back to the landing page from the tool with `href="../../"`.

## Browser support

Chrome and Edge (desktop) are recommended. Firefox can record but cannot capture system audio.
