# MeetScribe — Downloads

Public download page for **MeetScribe**, a private meeting companion for **Windows and macOS** that transcribes your meetings and generates AI summaries — silently, without joining the call. No bots, no participant-list changes, no one else in the meeting knows it's running.

> This repository hosts **installers only**. The application source code lives in a separate, private repository.

## Download

Grab the latest build from the [**Releases**](https://github.com/xuantruong2k/meetscribe-release/releases/latest) page.

### Windows

| File | Choose this if… |
|------|-----------------|
| `MeetScribe-*-win-Setup.exe` | **Recommended.** Standard installer — per-user install (no admin rights), adds a Start-menu entry, and upgrades an existing install in place. |
| `MeetScribe-*-win-Portable.zip` | You prefer no install — just unzip and run `MeetScribe.exe`. |

### macOS

| File | Choose this if… |
|------|-----------------|
| `MeetScribe-*-mac-arm64.dmg` | You have an **Apple Silicon** Mac (M1, M2, M3, or newer). |
| `MeetScribe-*-mac-x86_64.dmg` | You have an **Intel** Mac. |

Not sure which Mac you have? Click the  Apple menu → **About This Mac**: "Apple M…" means Apple Silicon; "Intel" means the x86_64 build.

### Requirements

- **Windows:** Windows 10 (version 1903+) or Windows 11, 64-bit (x64). ARM64 is not supported.
- **macOS:** macOS 11 (Big Sur) or later. Pick the build matching your chip (see above).
- A transcription-provider API key (Gladia or AssemblyAI) **and** a DeepSeek API key — paste them in **Settings** on first launch to enable recording and summaries.

### First run — security warning

These builds aren't code-signed yet, so your OS will warn you before the first launch. This is expected for any unsigned app downloaded from the internet.

- **Windows (SmartScreen):** You'll see **"Windows protected your PC."** Click **More info → Run anyway** to continue.
- **macOS (Gatekeeper):** After dragging MeetScribe to **Applications**, the first launch may be blocked ("cannot be opened because the developer cannot be verified" or "is damaged"). Right-click (Control-click) the app → **Open → Open**. If macOS still refuses, open **Terminal** and run:

  ```sh
  xattr -dr com.apple.quarantine /Applications/MeetScribe.app
  ```

  then open the app normally.

## Updates

Updates are currently **manual**: when a new version is published here, download the newer installer (`MeetScribe-*-win-Setup.exe` on Windows, or the matching `.dmg` on macOS) and run it — it upgrades your existing install in place, keeping your meetings and settings.

## Privacy

Audio is streamed to your chosen transcription provider **only while recording**, and is never stored by MeetScribe. All meetings, transcripts, and summaries stay local on your machine:

- **Windows:** `%LOCALAPPDATA%\MeetScribe\` — API keys are kept in the Windows Credential Manager.
- **macOS:** `~/Library/Application Support/MeetScribe/` — API keys are kept in the macOS Keychain.

No account, no telemetry, no cloud sync.

You are responsible for complying with local recording-consent laws and your organization's meeting policies.
