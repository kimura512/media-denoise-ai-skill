---
name: media-denoise-ai
description: Remove background noise from local audio or video files using DeepFilterNet (full-band 48 kHz AI speech denoiser) on Windows, macOS, or Linux. Returns a denoised audio file for audio inputs and a denoised video file (lossless video copy with cleaned audio) for video inputs. Use when the user asks to denoise, remove background noise, suppress HVAC/fan/mic noise, or clean up voice in an audio or video file.
---
# Media Denoise AI

Remove background noise from speech in local audio or video files using DeepFilterNet (MIT license, full-band 48 kHz neural speech denoiser). Works on Windows, macOS, and Linux without requiring Python or PyTorch installation.

- Audio input (`.wav`, `.mp3`, `.m4a`, `.aac`, `.flac`, `.ogg`, `.opus`) -> Denoised audio file (`<stem>_denoised.<ext>`)
- Video input (`.mp4`, `.mov`, `.mkv`, `.webm`) -> Denoised video file with lossless video stream copy (`<stem>_denoised.<ext>`)

## When to Use

- The user provides a local audio or video file and asks to remove background noise (air conditioner, fan hum, room hiss, mic noise, ambient buzz).
- The user wants cleaner speech before editing, publishing, or transcribing.
- The user asks for a before-and-after noise reduction comparison.

## Workflow

### 1. Check Prerequisites and Input Media

1. Detect the OS and CPU architecture (`uname -s` / `uname -m` on macOS/Linux, `$env:PROCESSOR_ARCHITECTURE` on Windows).
2. Confirm `ffmpeg` and `ffprobe` are installed.
   - macOS: if missing, ask the user or install with `brew install ffmpeg`.
   - Windows: if missing, ask the user or install with `winget install Gyan.FFmpeg` (restart shell or refresh PATH if needed).
   - Linux: if missing, install via the system package manager (for example `sudo apt-get install -y ffmpeg`).
3. Inspect the input file to check whether it has a video stream:

```bash
ffprobe -v error -show_entries format=duration -show_entries stream=index,codec_type,codec_name,sample_rate,channels -of json "<input_path>"
```

### 2. Prepare an Isolated Working Directory and DeepFilterNet Binary

Keep temporary files and downloaded binaries inside a dedicated temporary folder (for example `~/.cache/media-denoise-ai` or `%LOCALAPPDATA%\media-denoise-ai`) so the user's project folder stays clean.

Download the official prebuilt `deep-filter` CLI binary (v0.5.6) from `https://github.com/Rikorose/DeepFilterNet/releases/tag/v0.5.6` matching the OS and architecture:

- **macOS (Apple Silicon / arm64)**: `deep-filter-0.5.6-aarch64-apple-darwin`
- **macOS (Intel / x86_64)**: `deep-filter-0.5.6-x86_64-apple-darwin`
- **Windows (x64)**: `deep-filter-0.5.6-x86_64-pc-windows-msvc.exe`
- **Linux (x86_64)**: `deep-filter-0.5.6-x86_64-unknown-linux-musl`
- **Linux (arm64)**: `deep-filter-0.5.6-aarch64-unknown-linux-gnu`

#### macOS / Linux (bash / zsh)

```bash
CACHE_DIR="$HOME/.cache/media-denoise-ai"
mkdir -p "$CACHE_DIR"
OS=$(uname -s)
ARCH=$(uname -m)

if [ "$OS" = "Darwin" ] && [ "$ARCH" = "arm64" ]; then
  ASSET="deep-filter-0.5.6-aarch64-apple-darwin"
elif [ "$OS" = "Darwin" ]; then
  ASSET="deep-filter-0.5.6-x86_64-apple-darwin"
elif [ "$ARCH" = "aarch64" ] || [ "$ARCH" = "arm64" ]; then
  ASSET="deep-filter-0.5.6-aarch64-unknown-linux-gnu"
else
  ASSET="deep-filter-0.5.6-x86_64-unknown-linux-musl"
fi

DF_BIN="$CACHE_DIR/deep-filter"
if [ ! -x "$DF_BIN" ]; then
  curl -fsSL -o "$DF_BIN" "https://github.com/Rikorose/DeepFilterNet/releases/download/v0.5.6/$ASSET"
  chmod +x "$DF_BIN"
  if [ "$OS" = "Darwin" ]; then
    xattr -d com.apple.quarantine "$DF_BIN" 2>/dev/null || true
  fi
fi
"$DF_BIN" --version
```

#### Windows (PowerShell)

```powershell
$CacheDir = Join-Path $env:LOCALAPPDATA "media-denoise-ai"
New-Item -ItemType Directory -Force -Path $CacheDir | Out-Null
$DfBin = Join-Path $CacheDir "deep-filter.exe"

if (-not (Test-Path $DfBin)) {
  $Url = "https://github.com/Rikorose/DeepFilterNet/releases/download/v0.5.6/deep-filter-0.5.6-x86_64-pc-windows-msvc.exe"
  Invoke-WebRequest -Uri $Url -OutFile $DfBin
}
& $DfBin --version
```

Fallback: If the prebuilt binary cannot be downloaded or run (for example on Windows ARM64 or restricted networks), fall back to `ffmpeg -af "afftdn=nf=-25"` and clearly inform the user that FFmpeg fallback was used.

### 3. Extract Audio to 48 kHz Mono WAV

DeepFilterNet natively processes 48 kHz mono WAV. Create a temporary work directory (for example `work/`) and extract the audio track:

```bash
ffmpeg -y -i "<input_path>" -vn -ar 48000 -ac 1 -c:a pcm_s16le "<work_dir>/input_48k.wav"
```

Note: If the user explicitly asks to preserve stereo separation on a stereo recording, split channels with `channelsplit`, run `deep-filter` on left and right separately, and merge them back with `amerge=inputs=2`.

### 4. Run DeepFilterNet Denoising

#### macOS / Linux

```bash
mkdir -p "<work_dir>/dfn_out"
"$DF_BIN" -o "<work_dir>/dfn_out" "<work_dir>/input_48k.wav"
```

#### Windows (PowerShell)

```powershell
New-Item -ItemType Directory -Force -Path "<work_dir>\dfn_out" | Out-Null
& $DfBin -o "<work_dir>\dfn_out" "<work_dir>\input_48k.wav"
```

The cleaned WAV file is written to `<work_dir>/dfn_out/input_48k.wav`.

### 5. Build the Final Output File

Place the output in the same directory as the input (or the user's requested destination) named `<stem>_denoised.<ext>`, never overwriting the original file.

- **If the input is audio-only**:
  - `.wav` / `.flac`: copy the WAV (or re-encode to `.flac` if input was `.flac`).
  - `.mp3`: `ffmpeg -y -i "<clean_wav>" -c:a libmp3lame -b:a 192k -ar 48000 "<stem>_denoised.mp3"`
  - `.m4a` / `.aac`: `ffmpeg -y -i "<clean_wav>" -c:a aac -b:a 192k -ar 48000 "<stem>_denoised.m4a"`

- **If the input is video**:
  - Copy the original video stream losslessly (`-c:v copy`) and replace the audio track with the denoised audio:

```bash
# MP4 / MOV
ffmpeg -y -i "<input_path>" -i "<clean_wav>" \
  -map 0:v:0 -map 1:a:0 -c:v copy -c:a aac -b:a 192k -ar 48000 -movflags +faststart -shortest \
  "<stem>_denoised.mp4"

# WebM
ffmpeg -y -i "<input_path>" -i "<clean_wav>" \
  -map 0:v:0 -map 1:a:0 -c:v copy -c:a libopus -b:a 192k -shortest \
  "<stem>_denoised.webm"
```

### 6. Verify and Report

1. Confirm the output file exists, is non-empty, and has valid duration and streams with `ffprobe`.
2. Optionally check before/after volume levels with `ffmpeg -i <file> -af volumedetect -f null -` to confirm no clipping or accidental silence.
3. Clean up temporary work files in `<work_dir>` (keep the cached `deep-filter` binary for fast reuse).
4. Report the output file path clearly to the user.

## Gotchas

- **Speech-only optimization**: DeepFilterNet is trained for human voice and aggressively removes music and BGM. Warn the user if their file contains background music they want to preserve.
- **Competing voices**: Steady noises (HVAC, fans, mic hiss, street hum) are removed very effectively, while nearby human chatter is only partially attenuated.
- **macOS Gatekeeper**: Prebuilt binaries downloaded via `curl` may trigger Gatekeeper; removing `com.apple.quarantine` with `xattr -d` avoids blocking.
- **No unrequested loudness changes**: Preserve natural speech dynamics unless the user also asks for loudness normalization (such as `-16 LUFS` via `loudnorm`).
