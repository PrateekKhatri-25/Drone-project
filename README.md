# Celestial Birthday & Drone Magic

A single-file HTML interactive experience that opens with a **Celestial Birthday Symphony**—an audio-visual 3D particle observatory—and transforms into a **Night-Sky Drone Show** whenever you upload an image.

No build step, no external JavaScript libraries, and no server required. Everything runs directly in your browser inside a single HTML file.

## Features

- **Celestial Birthday Symphony (Default Mode):**
  - Interactive 3D particle formations morphing between a sacred orbital sphere, a structured 3D crown, a crisp **"HAPPY BIRTHDAY"** light sculpture, and a spiral galaxy finale.
  - Built-in polyphonic Web Audio synthesizer playing a celesta and warm string arrangement of *"Happy Birthday"*, plus interactive pentatonic chimes as you move or tap.
  - Volumetric aurora ribbons, floating lanterns, silk cursor trails, and a hold-to-make-a-wish finale.
- **Image-Driven Drone Show Mode:**
  - Triggered immediately when you click **Upload Image to See Magic** and choose any photo or artwork.
  - Up to `9,500` glowing drones rise from a city skyline, spin in a 3D Fibonacci sphere, and morph into a high-density, full-color dot-matrix recreation of your uploaded image.
- **Privacy-First & Responsive:**
  - Runs 100% locally in the browser; uploaded images are never uploaded to any server.
  - Automatically adapts resolution, particle/drone counts, and layout across desktop and mobile viewports.

## How to Use

| Control | Mode | What it does |
| --- | --- | --- |
| **Tap the Star / Canvas** | Celestial Wish | Ignites the birthday symphony, triggers fireworks, and chimes interactively on touch or movement. |
| **Hold Anywhere** | Celestial Wish | Charges the wish meter after the melody finishes to launch the spiral galaxy finale. |
| **Sound / Replay Icons** (top-right) | Celestial Wish | Mutes/unmutes the Web Audio chimes and melody, or replays the symphony from the start. |
| **Upload Image to See Magic** (top-left) | Both | Choose any image from your device to switch into Drone Show mode and form that image with drones. |
| **Replay** (top-left) | Drone Show | Restarts the drone launch, sphere rotation, and image formation sequence. |
| **Celestial Wish** (top-left) | Drone Show | Exits Drone Show mode and returns to the Celestial Birthday Symphony. |

### Choosing a Good Image for the Drone Show

- **Transparent PNGs or dark backgrounds** work best because dark pixels (`luminance < 24`) are left unlit so your subject stands out cleanly against the night sky.
- **High-contrast portraits and bold graphics** produce the sharpest facial features and shading.
- If your image has a bright white background and you want it omitted, set `const removeLight = true;` inside `buildDroneTargets(s)`.

## How It Works

### 1. Celestial Birthday Symphony
- **3D Projection & Formations:** Particles are spring-simulated in 3D space with gentle curl-noise drift and projected onto a high-DPI 2D canvas.
- **Synchronized Web Audio:** Uses the browser's `AudioContext` with a procedural stereo convolution reverb to schedule celesta notes, harp arpeggios, and string pads in sync with visual fireworks and sculpture morphs.

### 2. Drone Show Pipeline
1. **Target Sampling (`prepareDroneImage` & `buildDroneTargets`):** The uploaded image is drawn onto an offscreen canvas and sampled on an adaptive grid. A binary search selects the tightest grid spacing `s` that keeps the drone count within `dMaxN` (`4,200` to `9,500` drones depending on screen size).
2. **Launch & Sphere (`droneSphere`):** Drones launch from below the skyline with staggered delays onto a tilted, rotating 3D Fibonacci sphere.
3. **Nearest-Neighbor Morph (`freezeDrones`):** When the sphere freezes at `T_SPIN`, active drones and image target coordinates are sorted spatially so flight paths untangle smoothly.
4. **Hold & Twinkle (`renderDroneFrame`):** Once in position, drones switch to crisp `source-over` color rendering with a gentle twinkle so facial details and colors stay clear without blowing out to white.

## Browser Support

Works in all modern browsers with HTML5 Canvas and Web Audio API support (Chrome, Edge, Safari, Firefox, and mobile browsers).

## Troubleshooting

- **No sound plays in Celestial mode:** Browsers require a user gesture before starting audio—tap the central star or anywhere on the canvas to unlock audio and start the symphony.
- **The uploaded photo shows a rectangular frame around the subject:** The photo has a bright background. Use a PNG with a transparent/dark background, or change `const removeLight = false;` to `true` in `buildDroneTargets()`.
- **The image looks too dark or sparse:** Very dark pixels (`l < 24`) are skipped by default. Lower `24` (e.g., to `10`) in `buildDroneTargets()` to include darker shadow tones.
- **Animation feels slow on an older device:** Lower the upper bound `9500` in `dMaxN` inside `startDroneShow()` and `PARTICLE_COUNT` in the Celestial section.

## License

Free to use, modify, and share for personal or celebratory projects.
