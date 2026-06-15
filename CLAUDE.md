# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Rules

- **Never commit directly to `main`.** Claude must not run `git commit` on the
  `main` branch (and must not push to it). For any change, create a branch and
  open a pull request instead — let a human review and merge it.

## About this repo

This repo hosts **MeetScribe installers only** — the app source lives in a
separate private repo. Release binaries (`*.exe`, `*.zip`, `*.dmg`, …) are
**never committed**; they are published as GitHub Release assets via
`gh release create`. The git tag (e.g. `v0.1.3`) marks the version.

<!-- SPECKIT START -->
For additional context about technologies to be used, project structure,
shell commands, and other important information, read the current plan
<!-- SPECKIT END -->
