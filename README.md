# Product Studio

Product Studio turns an idea for an electronic gadget into a circuit board you can order: schematic, board
layout, checks, 3-D renders and the files JLCPCB needs to make and assemble it. Describe the idea, and Claude
designs it with you, or build the demo board first to see every step work.

**Free, closed-source software (© TechCan), in alpha.** Check every design and every fabrication file yourself
before you pay for anything.

## Download

Get the latest build from **[Releases](https://github.com/techcantv/product-studio/releases/latest)**:

- **Linux x86-64** (Ubuntu 24.04): `ProductStudio-linux-x64.tar.gz`
- **Windows x64**: `ProductStudio-windows-x64.zip`

Each file has a `.sha256` next to it. The app does not update itself: check back here for newer builds.

## What you need

- **KiCad 10** (KiCad 9 works for most steps). Open KiCad once so it sets up its libraries.
- **Claude Code** (optional): for "Ask Claude" and for Claude designing a product. Billed to your own account.
- **git** (recommended): every product is a git repository, so you can see and undo every change.

No Python install is needed: the app brings its own. The full guide is `README.md` inside the download.

## Report a problem

Open an **[issue](https://github.com/techcantv/product-studio/issues)**: say what you did and what you
expected, and attach `desktop.log` and the project's `studio/logs/` if a step failed. Those logs hold your file
paths; remove anything you would rather not share.

## Licence

Free to use for personal and commercial work. The designs you make are yours. You may not redistribute, resell,
reverse engineer or decompile Product Studio. It comes with no warranty. The full terms are in `LICENSE.txt`
inside the download; third-party components keep their own licences (`THIRD_PARTY_NOTICES.txt`).

This repository holds the downloads and the issue tracker only; the source is not published.
