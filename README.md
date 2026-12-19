# kk-dl

![PyPI](https://img.shields.io/pypi/v/kk-dl)
![Python](https://img.shields.io/badge/python-3.9%2B-blue)
![License](https://img.shields.io/badge/license-AGPL--3.0-blue)
![FFmpeg](https://img.shields.io/badge/requires-ffmpeg-green)
![Code Style](https://img.shields.io/badge/code%20style-ruff-000000)

A fast, modern CLI tool to download KodeKloud course videos, resources, and quizzes for offline personal study.

> [!IMPORTANT]
> **Personal Use Only:** This tool is intended strictly for personal, educational offline viewing of courses you are legitimately enrolled in. Do not redistribute, upload, or share downloaded course content.

---

## Features

- **One-Line Install** — Install directly from PyPI with `pip`, `pipx`, or `uv` — no cloning or forking required.
- **Automatic Browser Auth (`--browser`)** — Connects to Chrome via Playwright/CDP and automatically captures your live `Authorization: Bearer` token from `app.kodekloud.com` / `lms-api.kodekloud.com`.
- **Flexible Video Formats (`-f`)** — Output videos as `mp4`, `mkv`, or `webm` with lossless stream merging.
- **Selectable Quality (`-q`)** — Choose from `360p`, `480p`, `540p`, `720p`, or `1080p`.
- **Interactive Course Picker or Direct URL** — Browse and batch-select courses (`1,6-9,10-11`) or pass a single course URL directly.
- **Vimeo TLS Impersonation Built-In** — Includes `yt-dlp[curl-cffi]` out of the box to avoid Vimeo/Cloudflare TLS fingerprint blocks.
- **Clean Folder Structure** — Organizes downloads as `KodeKloud/<Course>/<Module>/<Lesson>` with cross-platform filename sanitization and safe path lengths.
- **Quiz Exporter (`dl-quiz`)** — Export KodeKloud quizzes to a combined or per-topic Markdown file.

---

## Prerequisites

- **Python 3.9+**
- **FFmpeg** (used by `yt-dlp` to merge video and audio streams)
- **Google Chrome** (for `--browser` authentication)
- An active KodeKloud account enrolled in the courses you want to download

<details>
<summary>Installing FFmpeg (macOS, Linux, Windows)</summary>

- **macOS (Homebrew):**
  ```bash
  brew install ffmpeg
  ```
- **Ubuntu / Debian:**
  ```bash
  sudo apt update && sudo apt install ffmpeg
  ```
- **Windows (Winget / Chocolatey / Scoop):**
  ```powershell
  winget install Gyan.FFmpeg
  # or: choco install ffmpeg
  # or: scoop install ffmpeg
  ```

Verify installation with `ffmpeg -version`.

</details>

---

## Installation

Install `kk-dl` directly from PyPI in one command — **no cloning or forking required**:

### With `pip` (Recommended)

```bash
pip install "kk-dl[browser]"
```

### With `pipx` (Isolated global CLI)

```bash
pipx install "kk-dl[browser]"
```

### With `uv`

```bash
uv tool install "kk-dl[browser]"
```

> **Tip:** If you don't need `--browser` auto-login and prefer passing a `--cookie` file manually, you can install the base package without Playwright via `pip install kk-dl`.

---

## Step-by-Step Usage Guide

### Step 1: Install & Verify the CLI

Install `kk-dl` with browser support and run `kk-dl dl --help` to confirm everything is ready:

```bash
pip install "kk-dl[browser]"
kk-dl dl --help
```

![Step 1 — Install kk-dl and verify CLI help](docs/images/01-install-and-help.png)

---

### Step 2: Sign In & Select Courses

You can let `kk-dl` launch Chrome automatically, or connect to a Chrome window you keep open with remote debugging enabled.

#### Option A: Auto-launch Chrome (simplest)

```bash
kk-dl dl --browser -f mp4 -q 1080p -o ~/Downloads
```

Chrome opens automatically. Sign in to `https://app.kodekloud.com` (and open your dashboard or any lesson if prompted) — `kk-dl` detects your Bearer token automatically and displays your course list.

#### Option B: Connect to an already-open Chrome window (keeps login across runs)

Start Chrome with remote debugging enabled:

- **macOS:**
  ```bash
  "/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" \
    --remote-debugging-port=9222 \
    --user-data-dir=/tmp/kk-chrome
  ```
- **Linux:**
  ```bash
  google-chrome --remote-debugging-port=9222 --user-data-dir=/tmp/kk-chrome
  ```
- **Windows:**
  ```powershell
  chrome.exe --remote-debugging-port=9222 --user-data-dir=%TEMP%\kk-chrome
  ```

Sign in at `https://app.kodekloud.com`, then run:

```bash
kk-dl dl --browser -f mp4 -q 1080p -o ~/Downloads
```

Select one or multiple courses (e.g. `1,3` or `1,6-9,10-11`) when the table appears:

![Step 2 — Browser auth and interactive course selection](docs/images/02-browser-auth-and-select.png)

> **Direct URL shortcut:** Skip the interactive table by passing a course URL directly:
> ```bash
> kk-dl dl --browser -f mp4 -q 1080p -o ~/Downloads "https://kodekloud.com/courses/docker-for-the-absolute-beginner/"
> ```

---

### Step 3: Download & Review Output Folder

`kk-dl` fetches each lesson's Vimeo stream, merges video + audio into your chosen format (`mp4`, `mkv`, or `webm`), and saves everything in a clean folder hierarchy (`KodeKloud/<Course>/<Module>/<Lesson>.<ext>`):

![Step 3 — Active download progress and organized output directory](docs/images/03-download-and-output.png)

---

### Step 4 (Bonus): Export Quizzes to Markdown

Download all KodeKloud quizzes into a single Markdown file or separate files per topic:

```bash
# Separate Markdown file per quiz
kk-dl dl-quiz -o ./KodeKloudQuiz --sep

# Or a single combined Markdown file
kk-dl dl-quiz -o ./KodeKloudQuiz
```

![Step 4 — Exporting quizzes to Markdown](docs/images/04-quiz-export.png)

---

## CLI Reference

### `kk-dl --help`

```console
$ kk-dl --help
Usage: kk-dl [OPTIONS] COMMAND [ARGS]...

Options:
  -v, --verbose  Increase log level verbosity
  --help         Show this message and exit.

Commands:
  dl
  dl-quiz
```

### `kk-dl dl --help`

```console
$ kk-dl dl --help
Usage: kk-dl dl [OPTIONS] [COURSE_URL]

Options:
  -q, --quality [360p|480p|540p|720p|1080p]
                                  Quality of the video to be downloaded.
  -f, --format [mkv|mp4|webm]     Output container format for downloaded
                                  videos.
  -o, --output-dir TEXT           Output directory where downloaded files will
                                  be stored.
  -c, --cookie TEXT               Cookie file exported from browser. Not
                                  needed with --browser.
  --browser                       Extract session token from running Chrome
                                  (requires playwright).
  -mdc, --max-duplicate-count INTEGER
                                  If same video is downloaded this many times,
                                  then download stops
  --help                          Show this message and exit.
```

### `kk-dl dl-quiz --help`

```console
$ kk-dl dl-quiz --help
Usage: kk-dl dl-quiz [OPTIONS]

Options:
  -o, --output-dir TEXT  Output directory where quiz markdown file will be
                         saved.
  --sep                  Write in separate markdown files.
  --help                 Show this message and exit.
```

---

## Troubleshooting

- **`401 Client Error: Unauthorized`**
  Your KodeKloud Bearer token expires after ~1 hour. Re-run `kk-dl dl --browser ...` to capture a fresh token.
- **`This request has been blocked due to its TLS fingerprint`**
  Ensure `yt-dlp`'s `curl_cffi` impersonation backend is installed and up to date:
  ```bash
  pip install -U "yt-dlp[curl-cffi]"
  ```
- **`WARNING: [vimeo] ... Failed to parse XML: not well-formed`**
  Harmless — Vimeo exposes multiple HLS/DASH manifests and `yt-dlp` automatically falls back to a working stream. Safe to ignore unless followed by an `ERROR:`.
- **`403 Client Error: Forbidden`**
  Make sure your KodeKloud plan includes access to the selected course (Free / Standard / Pro) and that you are enrolled in it.

---

## Development

```bash
# Clone for local development
git clone https://github.com/codenotfound-tech/kk-dl.git
cd kk-dl

# Create a virtual environment and install editable package with dev dependencies
python3 -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate
python -m pip install --upgrade pip
pip install -e ".[browser]" --group dev

# Lint & format
ruff check src/ tests/
ruff format --check src/ tests/

# Type check
mypy --ignore-missing-imports src/

# Run tests
pytest --cov=src/
```
