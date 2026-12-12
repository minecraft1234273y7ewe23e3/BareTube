# BareTube

A zero-bloat, single-file HTML YouTube player. Paste any YouTube link or 11-character video ID to watch it in a clean embed without algorithms, comments, or heavy UI.

## Features

- **Single-File & Zero Dependencies:** Pure HTML, minimal CSS, and vanilla JavaScript. No frameworks, build steps, or tracking.
- **Flexible Input Parsing:** Accepts standard `watch?v=` links, `youtu.be` short links, `/shorts/`, `/live/`, `/embed/`, mobile links, or raw 11-character video IDs.
- **One-Click Paste & Play:** Reads directly from your clipboard to load and start playback immediately.
- **Shareable URL Hash (`#v=`):** Updates the browser address bar with `#v=VIDEO_ID` so you can refresh, bookmark, or share direct links to specific videos.
- **Auto-Detecting 9:16 Shorts Mode:** Automatically switches to a vertical aspect ratio when a `/shorts/` link is pasted, with a manual `9:16` toggle for any video.
- **Loop & Privacy Toggles:** Built-in checkboxes for single-video looping and switching between `youtube-nocookie.com` and standard `youtube.com`.
- **Timestamp & Playlist Preservation:** Automatically converts `?t=` or `#t=` timestamps (including `1h2m30s` formats) and keeps `?list=` playlists intact.

## Quick Start

### Option 1: GitHub Pages (Recommended)
1. Fork or clone this repository.
2. Go to **Settings > Pages** in your repository.
3. Under **Build and deployment**, select **Deploy from a branch**, choose `main` (and `/root`), and click **Save**.
4. Open your live site at `https://<your-username>.github.io/baretube/`.

### Option 2: Run Locally
YouTube blocks many embedded videos when opened directly via the `file://` protocol (Error 153). Serve the folder locally over HTTP instead:

```bash
# Using Python 3
python -m http.server 8000
```

Then open `http://localhost:8000` in your browser.

## License

MIT
