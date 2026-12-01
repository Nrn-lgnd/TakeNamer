# TakeNamer

**TakeNamer** is a desktop application built with PyQt6 and `faster-whisper` that automates media file organization for film and video production. It listens to the spoken slate/clapboard announcements at the beginning of video and audio clips, transcribes them locally using AI, extracts the **Scene**, **Shot/Setup**, and **Take** numbers via customizable regex presets, and copies/renames the files into a clean folder structure.

## Features

* **Automated Speech-to-Text Slating:** Extracts the first few seconds of audio (automatically mixing multi-track audio) and transcribes spoken slates locally using OpenAI's Whisper models via `faster-whisper`.
* **Customizable Regex & Prompts:** Includes built-in presets for English and German film sets (e.g., *"Scene 4, Shot 3A, Take 1"* or *"Szene 4, Einstellung 3, Klappe 1"*) and allows saving custom regex rules and initial prompts.
* **Batch Processing & Drag-and-Drop:** Drag and drop a folder of raw media (`.mp4`, `.mov`, `.mxf`, `.mkv`, `.avi`, `.webm`, etc.) directly into the table to batch-process clips safely (copies files rather than overwriting originals).
* **Manual Review & Correction:** Inspect transcripts directly in the UI and manually adjust Scene, Shot, or Take numbers for flagged files before updating their filenames.

## System Prerequisites (Manual Installation)

Before running TakeNamer, install the following system-level dependencies:

1. **FFmpeg & FFprobe (Mandatory for all setups):** Required for probing audio streams and extracting audio snippets from media files. Both `ffmpeg` and `ffprobe` must be accessible in your system's `PATH`.
2. **`uv` OR Python 3.13+:**
   * **Recommended (`uv`):** Install [uv](https://docs.astral.sh/uv/). You do **not** need to install Python manually—`uv` automatically downloads and manages Python 3.13+ for you.
   * **Alternative (`pip`/`venv` or `start.bat`):** If you choose not to use `uv`, you must manually install **Python 3.13+**.

### Windows

1. **Install FFmpeg (Required):**
   * Open Command Prompt or PowerShell and install via `winget`:
     ```powershell
     winget install Gyan.FFmpeg
     ```
   * *(Alternatively, download the full build from [gyan.dev](https://www.gyan.dev/ffmpeg/builds/), extract it, and add the `bin` folder containing `ffmpeg.exe` and `ffprobe.exe` to your System Environment Variables `PATH`).*
   * Restart your terminal and verify by running `ffmpeg -version` and `ffprobe -version`.

2. **Install `uv` (Recommended):**
   * Run the official installer in PowerShell:
     ```powershell
     powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
     ```
   * *(Or via `winget`: `winget install --id=astral-sh.uv -e`)*

3. ***(Alternative)* Install Python 3.13+ (Only if NOT using `uv`):**
   * Download the latest Python 3.13+ installer from [python.org](https://www.python.org/downloads/windows/).
   * **Important:** During installation, check the box that says **"Add python.exe to PATH"**.

### macOS

1. **Install Homebrew** (if not already installed):
   ```bash
   /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
   ```

2. **Install FFmpeg (Required):**
   ```bash
   brew install ffmpeg
   ```
   *(Note: Homebrew's `ffmpeg` formula automatically includes `ffprobe`.)*

3. **Install `uv` (Recommended):**
   ```bash
   brew install uv
   ```
   *(Or via the standalone installer: `curl -LsSf https://astral.sh/uv/install.sh | sh`)*

4. ***(Alternative)* Install Python 3.13+ (Only if NOT using `uv`):**
   ```bash
   brew install python@3.13
   ```

### Linux

1. **Install FFmpeg (Required):**
   * **Ubuntu / Debian:**
     ```bash
     sudo apt update && sudo apt install -y ffmpeg
     ```
   * **Fedora:**
     ```bash
     sudo dnf install -y ffmpeg
     ```
   * **Arch Linux:**
     ```bash
     sudo pacman -S ffmpeg
     ```

2. **Install `uv` (Recommended):**
   ```bash
   curl -LsSf https://astral.sh/uv/install.sh | sh
   ```
   *(On Arch Linux, you can also run `sudo pacman -S uv`.)*

3. ***(Alternative)* Install Python 3.13+ (Only if NOT using `uv`):**
   * **Ubuntu / Debian:** `sudo apt install -y python3 python3-venv python3-pip` *(Note: Older LTS releases may require the `deadsnakes` PPA for Python 3.13+).*
   * **Fedora:** `sudo dnf install -y python3.13`
   * **Arch Linux:** `sudo pacman -S python`

> **Linux GUI Note:** Because TakeNamer uses PyQt6, minimal Linux installations (e.g., headless or bare window-manager setups) may also require XCB/OpenGL system libraries such as `libxcb-cursor0` and `libegl1` (on Debian/Ubuntu: `sudo apt install -y libxcb-cursor0 libegl1`).

## Application Installation & Setup

1. **Clone or download the repository:**
   ```bash
   git clone https://github.com/your-username/takenamer.git
   cd takenamer
   ```

2. **Set up the environment and install dependencies:**

   * **Option A: Using `uv` (Recommended — No manual Python install needed)**
     `uv` will automatically download Python 3.13+ and install all dependencies from `pyproject.toml`:
     ```bash
     uv sync
     ```

   * **Option B: Windows Quick-Start Script (Requires manual Python 3.13+)**
     Simply double-click or run the included batch script. It will automatically detect your system Python, create a `.venv` virtual environment, install everything in `requirements.txt`, and launch the app:
     ```bat
     start.bat
     ```

   * **Option C: Standard `venv` + `pip` (Requires manual Python 3.13+)**
     ```bash
     # Create a virtual environment
     python3 -m venv .venv

     # Activate the virtual environment
     # On Linux/macOS:
     source .venv/bin/activate
     # On Windows (Command Prompt):
     .venv\Scripts\activate.bat

     # Upgrade pip and install dependencies
     pip install --upgrade pip
     pip install -r requirements.txt
     ```

## Running TakeNamer

Ensure you are in the project root directory (where `main.ui`, `add_preset.ui`, `presets.json`, and `style.qss` are located) and run:

* **With `uv`:**
  ```bash
  uv run main.py
  ```
* **With an activated `venv`:**
  ```bash
  python main.py
  ```
* **On Windows via batch script:**
  ```bat
  start.bat
  ```

## Basic Usage

1. **Configure Settings:** Select your desired **Renaming Regex** preset, **Whisper Model** (e.g., `turbo` or `base`), **STT Language** (`de` or `en`), and **Time to Scan (s)** (how many seconds from the start of each clip to analyze).
2. **Import Media:** Click **Select Folder** or drag and drop a folder containing your video/audio files into the main table.
3. **Output & Naming Format (Optional):**
   * **Output Folder:** Defaults to `$d/renamed` (creates a `renamed` subfolder inside your source directory `$d`).
   * **Filename Format:** Defaults to `$n1-$n2-$n3.file_ending` (mapping to Scene, Shot/Setup, and Take).
1. **Process:** Click **Rename**. Files that could not be matched will be prefixed with `error_` and highlighted in red so you can click the row, inspect the transcript, and fix the numbers manually using the **Update** button.