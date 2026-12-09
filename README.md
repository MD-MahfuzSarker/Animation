# Animated Portrait

An interactive browser-based portrait renderer that turns a photo into a full-screen scene made from ASCII characters. It includes a camera-style reveal, breathing and hair motion, blinking and cursor-tracking eyes, drifting particles, film grain, spotlight effects, and click ripples.

There are no dependencies or build steps. Open the project in a browser and choose a photo, or drag and drop an image onto the page.

## Features

- Converts a local image into an animated ASCII portrait on a canvas
- Automatically removes transparent or plain white areas from the portrait
- Tracks the user's cursor with animated eyes
- Adds blinking, breathing, sway, drifting background characters, grain, and light effects
- Supports dark and paper themes
- Includes a calibration mode for defining the eyes and chin
- Exports the current canvas frame as a PNG
- Honors the browser's reduced-motion preference
- Keeps uploaded photos local to the browser

## Run Easily

### <a href="https://md-mahfuzsarker.github.io/Animation/" target="_blank" rel="noopener noreferrer">Tap Here</a>

## Run locally

The app can be opened directly from `index.html`, but a local web server is recommended:

```bash
cd Animation
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Using a photo

Choose **Choose a photo** or drop an image anywhere on the page. The image is read with the browser's `FileReader` API and is never uploaded.

For a portrait that loads automatically, set `window.PORTRAIT_SRC` in `portrait.js` to an image URL or data URL. The optional `my-portrait.js` file can also override `window.PORTRAIT_SETTINGS` and `window.PORTRAIT_SRC`; it is loaded automatically when present.

## Controls

| Key | Action |
| --- | --- |
| `C` | Start eye-and-chin calibration |
| `D` | Toggle debug overlays |
| `R` | Replay the reveal animation |
| `S` | Save the current frame as a PNG |
| `T` | Switch between dark and paper themes |
| `Esc` | Cancel calibration |

Move the pointer across the portrait to activate the spotlight and eye tracking. Click to create a ripple effect.

## Eye calibration

Press `C`, then click these areas in order:

1. The center of the left eye
2. The center of the right eye
3. The bottom of the chin

The app generates normalized settings and copies them to the clipboard. Paste the generated `eyes` and `face` values into `window.PORTRAIT_SETTINGS` in `portrait.js` or `my-portrait.js` to preserve them.

Press `D` while the canvas is running to show the configured eye and face overlays.

## Project structure

| File | Purpose |
| --- | --- |
| `index.html` | Page structure and script loading |
| `style.css` | Full-screen layout and welcome/toast styling |
| `portrait.js` | Default portrait source and facial layout settings |
| `animated-ascii.js` | Image processing, canvas rendering, and interactions |

## Browser support

Use a recent version of Chrome, Edge, Firefox, or Safari with Canvas 2D support. Camera controls and drag-and-drop are expected to work with a mouse, trackpad, or touchscreen.
