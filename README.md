# Drone Show

A single-file HTML animation that imitates a night-sky drone show. Glowing dots rise from the bottom of the screen, spin as a 3D sphere, then fly into place to draw an image, with a name spelled out in dots underneath.

No build step, no dependencies, no external assets. Everything is in `drone-show.html`.

## Features

- Dots rise from the bottom, form a rotating sphere, then morph into an image and a name
- Upload your own image, or use the built-in default portrait
- Editable name shown below the image, drawn with the same dots
- Image colours are kept in the final dot picture
- Dot size and spacing adapt to the image, with a cap on the total number of dots to keep it smooth
- Night sky background with a purple glow, stars and a city skyline
- Responsive: rebuilds itself when the window is resized
- Runs entirely in the browser; uploaded images are never sent anywhere

## Quick start

1. Download `drone-show.html`.
2. Double-click it to open it in a modern browser (Chrome, Edge, Firefox, Safari).

If you prefer a local server (the reference screenshots used `localhost`):

```bash
# from the folder containing drone-show.html
python3 -m http.server 8767
# then open http://localhost:8767/drone-show.html
```

## How to use

| Control | What it does |
| --- | --- |
| Name box | Text shown below the image. Press Enter or click away to restart the show with the new name. Maximum 18 characters. |
| Upload image | Choose any image from your device. The show restarts with it. |
| Remove light background | Turns on for photos with a white or light background, so the background is left empty and only the subject becomes dots. |
| Replay | Restarts the animation from the beginning. |

### Choosing a good image

- Works best with a subject on a dark or transparent background (PNG with transparency is ideal).
- By default, very dark pixels are left empty. For a photo with a light background, tick **Remove light background**.
- High-contrast images with a clear subject give the best result.

## How it works

1. **Targets.** The chosen image and the name are drawn onto hidden canvases and sampled on a grid. Each visible grid cell becomes one target dot, with the colour of the pixel under it. A binary search picks the grid spacing so the total stays at or under `MAXN` dots.
2. **Rise.** Each dot starts below the screen at a random x position, with a random delay, and flies up to its place on the sphere.
3. **Sphere.** Dots are placed on a sphere using a Fibonacci spiral, rotated around the vertical axis with a slight tilt and simple perspective. Dots closer to the viewer are bigger and brighter.
4. **Morph.** At the moment the sphere freezes, dots and targets are both sorted by screen position and paired up, which keeps the flight paths from crossing too wildly. Each dot then eases to its target with a small random delay and sideways sway.
5. **Hold.** The finished picture twinkles gently.

Drawing uses a 2D canvas with additive blending (`lighter`) to get the glow.

## Customising

Open `drone-show.html` and edit the values in the `<script>` section.

| Setting | Where | Effect |
| --- | --- | --- |
| `MAXN` | top of the script | Maximum number of dots. Lower it for slower devices, raise it for more detail. |
| `T_SPIN` | top of the script | Seconds before the sphere breaks apart into the image (default 8.6). |
| `const a=t*1.25` | `sphere()` function | Sphere rotation speed. |
| `tilt=.35` | `sphere()` function | Tilt of the sphere's axis. |
| `R=Math.min(W,H)*.3` | `start()` function | Sphere size. |
| `H*.82` | `prepare()` function | Vertical position of the name. |
| `bw`, `bh` | `prepare()` function | Width and height of the area the image is fitted into. |
| `l<38` | `build()` function | Brightness cutoff below which pixels are ignored. |
| `[255,225,200]` | `frame()` function | Starting colour of the dots while they form the sphere. |
| `--accent`, `--bg` | CSS `:root` | Colours of the control panel and page background. |
| `value="YOUR NAME"` | name input in the HTML | Default name text. |

## Browser support

Any recent browser with HTML5 canvas support. On very large screens or older phones, lower `MAXN` if the animation stutters.

## Troubleshooting

- **The image shows as a solid rectangle of dots.** The photo has a light background. Tick **Remove light background**.
- **The image is mostly empty.** The photo is very dark. Try a brighter image, or raise the cutoff value (`l<38`) in `build()`.
- **The name looks too big or too small.** The text auto-fits to the screen width. Change the font size factor `H*.075` in `prepare()`.
- **The animation is choppy.** Lower `MAXN`, for example to `2000`.

## File structure

```
drone-show.html   the whole project: markup, styles and script
README.md         this file
```

## Licence

Use it, modify it and share it freely. If you publish it, a credit is appreciated but not required.
