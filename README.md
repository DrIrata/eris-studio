# Eris Studio

**An all-in-one development environment for Atari 8-bit computers** – editor, MADS-compatible assembler, compilers, emulator and graphics/sound tools in one program. Free to use.

> **Public beta.** Eris Studio is ready to use, but still young. Bug reports and ideas are very welcome – see *Feedback* below.

---

## Try it in your browser

No installation needed: **[Open Eris Studio in your browser](https://drirata.github.io/eris-studio/)**
(works best in Chrome, Edge or another Chromium browser; Safari and Firefox work with some limits on folder access)

> Note: FujiNet online servers (TNFS) only work in the Mac, Windows and Linux apps – browsers do not allow the UDP network traffic TNFS needs.

## Download

Get the latest version from the **[Releases page](../../releases/latest)**:

| File | For |
|---|---|
| `Eris-Studio-0.9.4-Beta.zip` | Mac, Windows and Linux installers in one package |
| `Eris-Studio-0.9.4-Beta.html` | the complete program as one file – just open it in your browser |

## What's inside

- **Editor** with syntax highlighting, labels overview, search and jump to definition – select code to see its **CPU cycles** (min–max, per loop pass)
- **Assembler**, compatible with MADS (macros, `.proc`, `#if`/`#while`, banks, …) including all **undocumented 6502 instructions**, and able to import ATasm sources
- **Project templates** for XEX, boot disk (ATR), boot cassette (CAS), 8/16 KB cartridges and XEGS 32 KB bank-switched cartridges
- **Compilers** for Pascal, C, BASIC and Action!
- **Emulator** with its own operating system (Eris-OS) and its own BASIC (Eris BASIC, compatible with Atari BASIC plus Turbo BASIC XL extensions)
  - Atari 400, 800 and XL/XE models, 64 KB to 1 MB RAM, 130XE banking
  - bank-switched cartridges (XEGS, MegaCart, SpartaDOS X, AtariMax, Williams, OSS, …), ATR/XEX/CAR/ROM files
  - load your own OS and BASIC ROMs if you like
  - freely assignable joystick keys, gamepads, drive activity display
- **Debugger** with breakpoints, single step, rewind, memory and hardware views, profiler
- **Bug finder** that checks typical 6502/Atari mistakes and finds dead and unused code
- **Workshop** for character sets, sprites, landscapes, HIP/CIN graphics, photo conversion and music (RMT)
- **Reference**: all 6502 instructions (documented and undocumented, with stability rating) and a complete Atari memory map with explanations and examples
- **FujiNet** support
- Languages: English, Deutsch, Français, Polski, Español

## Installation

**Mac** (macOS 11 or newer): double-click `Eris Studio installieren (Mac).command`.
If macOS says the app is from an unidentified developer: right-click the file → *Open* → *Open*.

**Windows** (10 / 11): double-click `Eris Studio installieren (Windows).exe`.
If Windows shows *"Windows protected your PC"*: click *More info* → *Run anyway*.

**Linux** (x86_64; other CPUs are built during install with gcc): run
`sh "Eris Studio installieren (Linux).sh"`. Requires WebKitGTK 4.1
(`sudo apt install libwebkit2gtk-4.1-0` on Ubuntu/Debian).

Your projects live in the folder **Eris Workspace** in your home or Documents folder.

## Your programs are yours

Everything you create with Eris Studio belongs to you. You may share, publish or sell your own games and programs freely – no credit required (but always appreciated).

## Feedback

Found a bug or have an idea? Please open an **[Issue](../../issues)** – with a short description, your system, and if possible the source file or a screenshot.
Discussion also takes place in the Eris Studio thread on the AtariAge forum.

## License

Eris Studio is **freeware**: free to use for everyone, but it may not be modified or sold. See [LICENSE.txt](LICENSE.txt) for details and [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt) for included third-party components.

Eris Studio contains no Atari ROM images. Atari is a trademark of its respective owner; Eris Studio is an independent project and not affiliated with Atari.

---

© 2026 Dr. Peter Prodehl · peter@prodehl.de
