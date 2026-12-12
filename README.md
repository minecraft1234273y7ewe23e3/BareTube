# BareTube

A zero-bloat, single-file HTML YouTube player. Paste any YouTube link or 11-character video ID to watch it in a clean embed without algorithms, comments, or heavy UI.

## Features

- **Single-File & Zero Dependencies:** Pure HTML and vanilla JavaScript. No frameworks, build steps, or tracking.
- **Flexible Input Parsing:** Accepts standard `watch?v=` links, `youtu.be` short links, `/shorts/`, `/live/`, `/embed/`, mobile links, or raw 11-character video IDs.
- **Timestamp & Playlist Preservation:** Automatically converts `?t=` or `#t=` timestamps (including `1h2m30s` formats) and keeps `?list=` playlists intact.
- **Privacy Mode Toggle:** Uses `youtube-nocookie.com` by default, with a one-click toggle to switch to standard `youtube.com` if a video restricts cookie-less embeds.
- **Instant Clear:** Unloads the iframe immediately to stop audio and video playback.

## Quick Start

### Option 1: GitHub Pages (Recommended)
1. Fork or clone this repository.
2. Rename the HTML file to `index.html` if it isn't already.
3. Go to **Settings > Pages** in your repository.
4. Under **Build and deployment**, select **Deploy from a branch**, choose `main` (and `/root`), and click **Save**.
5. Open your live site at `https://<your-username>.github.io/baretube/`.

### Option 2: Run Locally
YouTube blocks many embedded videos when opened directly via the `file://` protocol (Error 153). Serve the folder locally over HTTP instead:

```bash
# Using Python 3
python -m http.server 8000
```

Then open `http://localhost:8000` in your browser.

## License

MIT
