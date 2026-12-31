# REVEAL Pause

A desktop Chrome extension (Manifest V3) that pauses a YouTube lecture, inspects nearby buffered frames locally using MediaPipe segmentation to reveal parts of a board blocked by a presenter, and resumes playback with the same button.

> **Version:** 1.6.0  
> **Target:** Desktop Chrome (`https://www.youtube.com/*`)

## Features

- **Local frame analysis:** All playback inspection and segmentation run locally inside Chrome via bundled MediaPipe WASM and TFLite models. No video frames are uploaded anywhere.
- **One-click pause & resume:** Click **Reveal** in the YouTube player controls to pause and inspect nearby buffered frames; click **Reveal · Resume** to return to the paused frame and resume (even during processing).
- **Hold-to-compare:** Hold `R` to toggle between the original frame and the composite result.
- **Shift-drag inspection:** Inspect regions from analyzed nearby frames.
- **Model warm-up (1.6):** Begins loading the local segmentation model (`selfie_multiclass_256x256` with `selfie_segmenter_landscape` fallback) when playback starts and keeps it in memory while attached.
- **Safety checks:** Checks stable board edges, compensates for small camera translations, and checks the composite for residual person detections before replacing the original frame.
- **Built-in synthetic test:** Test the overlay and local model offline via the extension options page (`check.html` + `sample.webm`).

## Installation (Load Unpacked)

1. Disable any older REVEAL extensions.
2. Clone or download this repository (or extract a release ZIP).
3. Open `chrome://extensions` in desktop Chrome.
4. Enable **Developer mode** (top right).
5. Click **Load unpacked** and select this repository folder.
6. Refresh any open YouTube tabs.

## Usage

### On YouTube

1. Open a recorded lecture on `https://www.youtube.com/*`.
2. Click **Reveal** in the player controls.
   - The video pauses and the original frame remains on screen while the player seeks across nearby buffered moments (the progress bar may briefly move).
3. Wait for processing to finish (CPU inference can take several seconds).
4. Hold **`R`** to compare with the original frame.
5. Click **Reveal · Resume** to resume playback at the original paused frame.

### Local Synthetic Check

1. Open `chrome://extensions`.
2. On **REVEAL Pause**, click **Details** → **Extension options**.
3. Wait for the sample video (`sample.webm`) to show the notebook blocking the equation, then click **Reveal**.
4. Hold **`R`** to compare and click **Reveal · Resume** to continue.

## Limitations

- Works best with a **fixed camera** and an **unchanged board** visible around the obstruction.
- Only pixels visible in nearby buffered frames can be recovered.
- Moving cameras, zooms, scene cuts, new handwriting, missed masks, or lighting changes can cause stale writing, artifacts, or prevent reconstruction (in which case the original frame stays visible).
- Live streams and ads are unsupported.
- Nearby frames may contain earlier or later writing—always verify against the original frame before relying on a composite result.

## Project Structure

```text
.
├── manifest.json          # Chrome Extension Manifest V3 configuration
├── inline.js              # YouTube content script, player UI, frame collection & compositing
├── vision.html            # Sandboxed extension page hosting MediaPipe Vision
├── vision.js              # MessageChannel bridge & ImageSegmenter loader
├── vision_bundle.mjs      # Bundled MediaPipe Vision JS module
├── check.html             # Extension options page (local synthetic check)
├── check.js               # Controller for the local synthetic check
├── sample.webm            # Sample video for the synthetic check
├── icons/                 # Extension icons (16, 48, 128 px)
├── mediapipe/
│   ├── models/            # Bundled TFLite segmentation models
│   └── wasm/              # Bundled MediaPipe WASM runtime files
├── LICENSE                # Apache License 2.0
├── NOTICE                 # Third-party license notices
└── README.txt             # Original release notes
```

## License

This project is distributed under the [Apache License 2.0](LICENSE). Third-party notices are listed in [NOTICE](NOTICE).
