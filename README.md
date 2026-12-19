# Music_Player (SoundCloud Streamer & Downloader)

A simple, slightly buggy Flask + `yt-dlp` web app to search, stream, and download music from SoundCloud. Fork of [`Qarebaq/Music_Player`](https://github.com/Qarebaq/Music_Player).

موزیک پلیر که چه عرض کنم — یک وب‌اپلیکیشن ساده با Flask و `yt-dlp` برای جستجو، پخش آنلاین و دانلود از SoundCloud (دارای اندکی باگ). فورک شده از [`Qarebaq/Music_Player`](https://github.com/Qarebaq/Music_Player).

![Python](https://img.shields.io/badge/Python-3.7%2B-3776AB?logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-Web%20App-000000?logo=flask&logoColor=white)
![yt-dlp](https://img.shields.io/badge/yt--dlp-SoundCloud-FF5500?logo=soundcloud&logoColor=white)
![Fork](https://img.shields.io/badge/Fork%20of-Qarebaq%2FMusic__Player-informational?logo=github)

[English](#english) · [فارسی](#persian)

---

<a id="english"></a>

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

<a id="persian"></a>
<div dir="rtl">

## معرفی پروژه

**Music_Player** یک وب‌اپلیکیشن سبک مبتنی بر **Flask** و **`yt-dlp`** است که امکان جستجو در SoundCloud، پخش آنلاین و دانلود فایل‌های صوتی در پوشهٔ `downloads/` را فراهم می‌کند. به قول توضیح اصلی مخزن: *«موزیک پلیر که چه عرض کنم؛ می‌تونید با این از توی ساندکلود دانلود و استریم کنید (دارای اندکی باگ).»*

این مخزن **فورک شده از [`Qarebaq/Music_Player`](https://github.com/Qarebaq/Music_Player)** است. در کنار کد اصلی، یک فایل آزمایشی طنزآمیز از `@sadranosaurusrex` با نام `sadra.py` (`print ("this is sadra speaking")`) نیز اضافه شده است.

## ویژگی‌ها

- **جستجو در SoundCloud:** دریافت تا ۲۰ نتیجه با `yt-dlp` (`scsearch20:{query}`) شامل عنوان، آپلودکننده، مدت زمان، تصویر بندانگشتی و لینک SoundCloud.
- **پخش آنلاین:** استخراج لینک استریم صوتی و نمایش آن در قالب `templates/player.html`.
- **دانلود آهنگ:** دانلود با `yt-dlp` در مسیر `downloads/%(title)s.%(ext)s` و سرو فایل‌ها از `/downloads/<filename>`.
- **API ساده با JSON:** مسیرهای روشن Flask برای جستجو، پخش، دانلود و دریافت فایل‌های ذخیره‌شده.

## ساختار پوشه‌ها

<div dir="ltr">

```text
Music_Player/
├── README.md
├── app.py                   # سرور و مسیرهای Flask
├── music_api.py             # جستجو و استخراج لینک صوتی SoundCloud با yt-dlp
├── sadra.py                 # فایل تست اضافه‌شده توسط @sadranosaurusrex
├── downloads/               # پوشه ذخیره فایل‌های دانلودشده
└── templates/
    ├── index.html           # صفحه جستجو
    └── player.html          # صفحه پخش‌کننده صوتی
```

</div>

## مسیرهای API

مسیرهای واقعی پیاده‌سازی‌شده در `app.py`:

<div dir="ltr">

```text
GET  /                          # صفحه اصلی و جستجو
POST /search                    # بدنه JSON: {"query": "..."} → تا ۲۰ نتیجه
GET  /play/<path:track_id>      # پخش آهنگ (مسیر SoundCloud یا URL کامل)
GET  /download/<path:track_id>  # دانلود آهنگ در پوشه downloads/
GET  /downloads/<filename>      # سرو فایل دانلودشده
```

</div>

### مثال‌های درخواست

<div dir="ltr">

```bash
# جستجو
curl -X POST http://localhost:3000/search \
  -H "Content-Type: application/json" \
  -d '{"query": "eminem lose yourself"}'

# دانلود
curl http://localhost:3000/download/artist-name/track-name
```

</div>

## پشتهٔ فناوری

- **بک‌اند:** Python 3.7+، Flask، `yt-dlp`، `requests`
- **ابزار صوتی:** FFmpeg (برای تبدیل فرمت فایل‌های صوتی)
- **قالب‌ها:** HTML (`templates/index.html`، `templates/player.html`)

## پیش‌نیازها و راه‌اندازی

### ۱. کلون کردن مخزن

<div dir="ltr">

```bash
git clone https://github.com/sadranosaurusrex/Music_Player.git
cd Music_Player
```

</div>

### ۲. ساخت محیط مجازی (اختیاری)

<div dir="ltr">

```bash
python -m venv venv
# Linux / macOS:
source venv/bin/activate
# Windows (PowerShell):
venv\Scripts\Activate.ps1
```

</div>

### ۳. نصب بسته‌های پایتون

> [!NOTE]
> در README مخزن اصلی به `requirements.txt` اشاره شده است، اما این فایل در مخزن وجود ندارد. بسته‌ها را مستقیماً نصب کنید:

<div dir="ltr">

```bash
pip install flask yt-dlp requests
```

</div>

### ۴. نصب FFmpeg

- **ویندوز:** از [ffmpeg.org](https://ffmpeg.org/download.html) دانلود کرده و پوشه `bin/` را به `PATH` اضافه کنید.
- **لینوکس (Ubuntu/Debian):** `sudo apt update && sudo apt install ffmpeg`
- **macOS:** `brew install ffmpeg`

### ۵. اجرای سرور

<div dir="ltr">

```bash
python app.py
```

</div>

برنامه روی `http://localhost:3000` (`host='0.0.0.0'`، `port=3000`، `debug=True`) اجرا می‌شود.

## نکات و محدودیت‌های شناخته‌شده

- **فایل‌های اشاره‌شده در README اصلی که وجود ندارند:** `requirements.txt`، `static/style.css`، `static/script.js` و `LICENSE` در مخزن نیستند.
- **پیش‌نمایش ۳۰ ثانیه‌ای:** برخی آهنگ‌ها در SoundCloud فقط پیش‌نمایش دارند که محدودیت سمت SoundCloud است.
- **خطای FFmpeg:** مطمئن شوید `ffmpeg` نصب و در `PATH` قرار دارد.
- **فقط برای توسعه و استفادهٔ شخصی:** `app.py` با `debug=True` و `host='0.0.0.0'` اجرا می‌شود.
- **فایل‌های اضافی ثبت‌شده:** فایل‌های `.DS_Store` و `__pycache__/music_api.cpython-312.pyc` در مخزن وجود دارند.
- **اخطار قانونی:** این ابزار فقط برای اهداف آموزشی و شخصی است؛ به قوانین کپی‌رایت احترام بگذارید.

## اعتبارسنجی و مجوز

- **نویسندهٔ اصلی:** [`Qarebaq/Music_Player`](https://github.com/Qarebaq/Music_Player) — سازندهٔ اصلی وب‌اپلیکیشن Flask + `yt-dlp`.
- **تغییر این فورک:** `@sadranosaurusrex` فایل `sadra.py` (`print ("this is sadra speaking")`) را اضافه کرده است.
- **مجوز:** README اصلی به مجوز MIT اشاره می‌کند، اما **فایل `LICENSE` در این مخزن وجود ندارد**.

</div>

---

<sub>Fork maintained by [@sadranosaurusrex](https://github.com/sadranosaurusrex) · Original by [@Qarebaq](https://github.com/Qarebaq/Music_Player)</sub>
