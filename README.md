# Music_Player (SoundCloud Streamer & Downloader)

A simple, slightly buggy Flask + `yt-dlp` web app to search, stream, and download music from SoundCloud. Fork of [`Qarebaq/Music_Player`](https://github.com/Qarebaq/Music_Player).

![Python](https://img.shields.io/badge/Python-3.7%2B-3776AB?logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-Web%20App-000000?logo=flask&logoColor=white)
![yt-dlp](https://img.shields.io/badge/yt--dlp-SoundCloud-FF5500?logo=soundcloud&logoColor=white)
![Fork](https://img.shields.io/badge/Fork%20of-Qarebaq%2FMusic__Player-informational?logo=github)

---

## Overview

**Music_Player** is a lightweight web application built with **Flask** and **`yt-dlp`** that lets you search SoundCloud, stream tracks directly in your browser, and download audio into a local `downloads/` folder. In the spirit of the original Persian description: *"Calling it a music player might be generous — you can download and stream from SoundCloud with it (with a few bugs)."*

This repository is a **fork of [`Qarebaq/Music_Player`](https://github.com/Qarebaq/Music_Player)**. Aside from preserving the upstream app, `@sadranosaurusrex` added a playful test file (`sadra.py`: `print ("this is sadra speaking")`).

## Features

- **SoundCloud Search:** Queries up to 20 tracks via `yt-dlp` (`scsearch20:{query}`), returning title, uploader, duration, thumbnails, and SoundCloud URL.
- **Online Streaming:** Extracts the audio stream URL and renders `templates/player.html` for in-browser playback.
- **Track Downloading:** Downloads audio tracks via `yt-dlp` into `downloads/%(title)s.%(ext)s` and serves saved files via `/downloads/<filename>`.
- **Simple JSON API:** Exposes clean Flask endpoints for search, playback, downloading, and serving downloaded tracks.

## Project Structure

```text
Music_Player/
├── README.md
├── app.py                   # Flask server & routes
├── music_api.py             # yt-dlp SoundCloud search & audio URL extraction
├── sadra.py                 # Fork test script added by @sadranosaurusrex
├── downloads/               # Downloaded audio files directory
└── templates/
    ├── index.html           # Search UI
    └── player.html          # Audio player UI
```

## API Endpoints

Actual routes implemented in `app.py`:

```text
GET  /                          # Home / search page
POST /search                    # JSON body: {"query": "..."} → up to 20 results
GET  /play/<path:track_id>      # Stream track (accepts SoundCloud path or full URL)
GET  /download/<path:track_id>  # Download track to downloads/
GET  /downloads/<filename>      # Serve a downloaded file
```

### Example Requests

```bash
# Search
curl -X POST http://localhost:3000/search \
  -H "Content-Type: application/json" \
  -d '{"query": "eminem lose yourself"}'

# Download
curl http://localhost:3000/download/artist-name/track-name
```

## Tech Stack

- **Backend:** Python 3.7+, Flask, `yt-dlp`, `requests`
- **Media Tooling:** FFmpeg (for audio format conversion)
- **Templates:** HTML (`templates/index.html`, `templates/player.html`)

## Prerequisites & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/sadranosaurusrex/Music_Player.git
cd Music_Player
```

### 2. Create a Virtual Environment (Optional)

```bash
python -m venv venv
# Linux / macOS:
source venv/bin/activate
# Windows (PowerShell):
venv\Scripts\Activate.ps1
```

### 3. Install Python Dependencies

> [!NOTE]
> The upstream README references `requirements.txt`, which is not present in the repository. Install the packages directly instead:

```bash
pip install flask yt-dlp requests
```

### 4. Install FFmpeg

- **Windows:** Download from [ffmpeg.org](https://ffmpeg.org/download.html), extract it, and add its `bin/` folder to `PATH`.
- **Linux (Ubuntu/Debian):** `sudo apt update && sudo apt install ffmpeg`
- **macOS:** `brew install ffmpeg`

### 5. Run the Server

```bash
python app.py
```

The app runs at `http://localhost:3000` (`host='0.0.0.0'`, `port=3000`, `debug=True`).

## Known Quirks & Caveats

- **Missing files mentioned in upstream README:** `requirements.txt`, `static/style.css`, `static/script.js`, and `LICENSE` do not exist in this repository.
- **30-second previews:** Some SoundCloud tracks only expose 30-second previews; this is a SoundCloud limitation.
- **FFmpeg errors:** Ensure `ffmpeg` is installed and available on your `PATH`.
- **Development server only:** `app.py` runs Flask with `debug=True` and `host='0.0.0.0'`.
- **Tracked junk files:** `.DS_Store` files and `__pycache__/music_api.cpython-312.pyc` are present in the repository.
- **Educational / Personal Use:** Only stream or download content you are authorized to access under copyright laws.

## Credits & License

- **Upstream Author:** [`Qarebaq/Music_Player`](https://github.com/Qarebaq/Music_Player) — created the Flask + `yt-dlp` SoundCloud streamer and downloader.
- **Fork Addition:** `@sadranosaurusrex` added `sadra.py` (`print ("this is sadra speaking")`).
- **License:** The upstream README mentions MIT, but **no `LICENSE` file is present** in this repository.

---

<sub>Fork maintained by [@sadranosaurusrex](https://github.com/sadranosaurusrex) · Original by [@Qarebaq](https://github.com/Qarebaq/Music_Player)</sub>
