# Session Summary — Scroll Video Landing Page

## What Was Built
An Apple AirPods Pro-style scroll-driven video landing page using a canvas + image sequence architecture (the same technique Apple uses internally). The page is a single HTML file with a `frames/` folder of extracted video frames.

## Repo
**GitHub:** https://github.com/basakakman/landing-page-scroll
**Files:** `scroll-video-landing.html` + `frames/frame_0001.jpg` … `frame_0192.jpg`

---

## How It Works

### Core Architecture
- **No `<video>` element** — avoids `currentTime` seek lag and inability to reverse
- **Canvas + image sequence** — 192 JPEG frames preloaded into memory as `Image` objects; playback = swapping which frame is drawn to canvas
- **Velocity-based animation loop** — single `requestAnimationFrame` loop runs always; `velocity` defaults to `BASE_VELOCITY=1` (forward autoplay); wheel events push velocity up/down; exponential decay pulls it back to BASE

### Key Constants
```js
const TOTAL_FRAMES  = 192;   // frames extracted from video
const FPS           = 24;    // source video framerate
const BASE_VELOCITY = 1;     // autoplay speed (frames/tick)
const DECAY         = 0.94;  // how fast velocity returns to BASE
const SENSITIVITY   = 0.20;  // scroll → velocity multiplier
const MAX_VELOCITY  = 48;    // cap on scroll speed
```

### Progressive Loading
- Phase 1: First 30 frames load in parallel — blocks until done, then starts autoplay
- Phase 2: Remaining 162 frames load via 8 concurrent background workers while user watches

### Page Behavior
- Full-screen canvas hero, `overflow: hidden` on body (no page scroll)
- Wheel/touch events intercepted with `preventDefault()` — scroll only controls video
- Retina-aware: canvas sized at `window.innerWidth * devicePixelRatio`
- Cover-fill: `scale = Math.max(cw/iw, ch/ih)` to fill screen without letterboxing

### Frame Extraction Command
```bash
ffmpeg -i video.mp4 -vf "scale=1280:720" -q:v 5 frames/frame_%04d.jpg
```
Source: `In_a_locked_1080p_202602251305.mp4` (1920×1080, H.264, 8s, 24fps, 18MB)
Output: 192 frames at 1280×720, ~91KB each, ~18MB total

---

## Git Setup
- Repo initialized in outputs folder
- `.gitignore`, `README.md` included
- Committed 199 objects (~33.75MB)
- **Push fix needed:** Run these two commands if push fails with HTTP 400:
  ```bash
  git config http.postBuffer 524288000
  git push -u origin main
  ```

---

## Pending / Next Steps
- [ ] Confirm git push succeeded (was in progress at end of session)
- [ ] Optional: Enable GitHub Pages (Settings → Pages → Branch: main → Save)
  - Will be live at: `https://basakakman.github.io/landing-page-scroll`
- [ ] Continue development work (new session)

---

## File Locations (in repo)
| File | Purpose |
|------|---------|
| `scroll-video-landing.html` | Main page — all HTML/CSS/JS in one file |
| `frames/frame_0001–0192.jpg` | Extracted video frames (1280×720 JPEG) |
| `In_a_locked_1080p_202602251305.mp4` | Original source video (kept as asset) |
| `README.md` | Project documentation |
| `.gitignore` | Ignores .DS_Store, logs, IDE files |
| `SESSION_SUMMARY.md` | This file |
