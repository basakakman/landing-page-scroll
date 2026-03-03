# Scroll Video Landing Page

Apple-style scroll-driven video landing page.

## How it works

- `scroll-video-landing.html` — the full page (single file, no build step)
- `frames/` — 192 JPEG frames extracted from the source video (1280×720)
- `In_a_locked_1080p_202602251305.mp4` — original source video

The page uses a canvas + image sequence approach (the same technique Apple uses internally) for smooth, lag-free scrubbing in both directions. There is no `video.currentTime` seeking — frames are preloaded into memory and swapped instantly.

## Running locally

Just open `scroll-video-landing.html` in Chrome. Both the HTML file and the `frames/` folder must be in the same directory.

> **Note:** Safari may block local file access. Use Chrome or serve via a local server:
> ```
> npx serve .
> ```

## Deploying

Drag the entire folder to [Netlify Drop](https://app.netlify.com/drop) — no account needed.
