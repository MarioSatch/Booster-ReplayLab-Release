# Booster — Replay Lab

Automatic match recorder and replay analyzer for fighting games.

Play your matches — Booster records them in the background with minimal performance
impact, detects rounds and results automatically, and builds a searchable replay
library with a per-player event timeline you can click to jump to any moment.

**Supported games:** Street Fighter 6 · Tekken 8 (coming soon) · 2XKO (coming soon)

## Features

- **Automatic recording** — starts and stops by itself when a match begins and ends.
  Hardware H.264 encoding (NVENC / QSV / AMF) keeps the impact on in-game performance
  negligible.
- **Match detection** — round start/end and WIN/LOSE results are detected on screen,
  no manual tagging needed.
- **Replay review** — built-in video player with two clickable event timelines (P1 / P2);
  click an event to seek straight to that frame.
- **Portable library** — all recordings and metadata live in a single folder you can
  move between PCs. No database, no cloud, no account.
- **Nickname OCR** — player nicknames are read from the result screen automatically.

## Download

Grab the latest ZIP from the [Releases page](../../releases/latest).

No installation required:

1. Extract the ZIP anywhere (keep all files together).
2. Run `Booster_ReplayLab.exe`.

Everything the app needs is bundled, including the Visual C++ runtime.

## Requirements

- Windows 10 (version 1903+) or Windows 11, 64-bit
- A GPU with a hardware H.264 encoder (NVIDIA NVENC, Intel Quick Sync, or AMD AMF)

## A note about Windows SmartScreen

The binaries are not code-signed yet, so the first launch may show a
"Windows protected your PC" warning. Click **More info → Run anyway**.
Every release ZIP is built and uploaded exclusively through this repository —
download only from the Releases page above.

---

This repository hosts release downloads and documentation only.
