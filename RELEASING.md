# How to publish a new MeetScribe release

Follow these steps every time you ship a new version (e.g. `0.1.6`).

## Prerequisites

- [`gh`](https://cli.github.com/) installed and authenticated (`gh auth status`)
- The 4 release binaries built and copied into this repo's root directory

## Steps

### 1. Place the binaries

Copy the 4 files built from the private app repo into the root of this directory:

```
MeetScribe-<version>-win-Setup.exe
MeetScribe-<version>-win-Portable.zip
MeetScribe-<version>-mac-arm64.dmg
MeetScribe-<version>-mac-x86_64.dmg
```

Example for `0.1.6`:

```
MeetScribe-0.1.6-win-Setup.exe
MeetScribe-0.1.6-win-Portable.zip
MeetScribe-0.1.6-mac-arm64.dmg
MeetScribe-0.1.6-mac-x86_64.dmg
```

These files are git-ignored and will **not** be committed.

### 2. Create and push the git tag

```sh
git tag v0.1.6
git push origin v0.1.6
```

### 3. Create the GitHub release with all 4 assets

```sh
gh release create v0.1.6 \
  "MeetScribe-0.1.6-win-Setup.exe" \
  "MeetScribe-0.1.6-win-Portable.zip" \
  "MeetScribe-0.1.6-mac-arm64.dmg" \
  "MeetScribe-0.1.6-mac-x86_64.dmg" \
  --title "MeetScribe 0.1.6" \
  --notes ""
```

Add `--notes "..."` if you want a changelog body in the release description.

### 4. Verify

Open the releases page and confirm all 4 assets are attached and downloadable:

```
https://github.com/xuantruong2k/meetscribe-release/releases/tag/v0.1.6
```

### 5. Clean up the local binaries (optional)

The binary files are large — delete them locally once the release is published:

```sh
rm MeetScribe-0.1.6-*.exe MeetScribe-0.1.6-*.zip MeetScribe-0.1.6-*.dmg
```
