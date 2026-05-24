# MeetScribe — Downloads (Windows)

Public download page for **MeetScribe**, a private meeting companion for Windows that transcribes your meetings and generates AI summaries — silently, without joining the call. No bots, no participant-list changes, no one else in the meeting knows it's running.

> This repository hosts **installers only**. The application source code lives in a separate, private repository.

## Download

Grab the latest build from the [**Releases**](https://github.com/xuantruong2k/meetscribe-release/releases/latest) page:

| File | Choose this if… |
|------|-----------------|
| `MeetScribe-win-Setup.exe` | **Recommended.** Standard installer — per-user install (no admin rights), adds a Start-menu entry, and upgrades an existing install in place. |
| `MeetScribe-win-Portable.zip` | You prefer no install — just unzip and run `MeetScribe.exe`. |

### Requirements

- Windows 10 (version 1903+) or Windows 11, 64-bit (x64). ARM64 is not supported.
- A transcription-provider API key (Gladia or AssemblyAI) **and** a DeepSeek API key — paste them in **Settings** on first launch to enable recording and summaries.

### First run — SmartScreen warning

These builds aren't code-signed yet, so Windows SmartScreen will show **"Windows protected your PC."** Click **More info → Run anyway** to continue. (Anything downloaded from the internet triggers this until the app is signed.)

## Updates

Updates are currently **manual**: when a new version is published here, download the newer `MeetScribe-win-Setup.exe` and run it — it upgrades your existing install in place, keeping your meetings and settings.

## Privacy

Audio is streamed to your chosen transcription provider **only while recording**, and is never stored by MeetScribe. All meetings, transcripts, and summaries stay local on your PC (`%LOCALAPPDATA%\MeetScribe\`). API keys are kept in the Windows Credential Manager. No account, no telemetry, no cloud sync.

You are responsible for complying with local recording-consent laws and your organization's meeting policies.
