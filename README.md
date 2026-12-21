# GHOST IN THE SHELL — RECOMPILED

## Native PC Recompilation Of Ghost in the Shell (PS1, USA)

**GHOST IN THE SHELL (USA) — NATIVE PC RECOMPILATION · V1.3 STABLE REFINED EDITION · BUILD FROM YOUR OWN DISC**

A native Windows version of the 1997 PlayStation game *Ghost in the Shell* (USA, SLUS-00552), with its own
launcher, a restyled in-game menu, save states and a green digital FPS counter. **Vibecoded By E.Limes.**

> **The download contains no game code.** The launcher builds the game on your PC from a disc image of your own
> copy, with a bundled compiler. See [How to build and run it](#3-how-to-build-and-run-it).

![Launcher](preview/01-launcher.png)

---

## Contents

- [Version history and what's new](#version-history-and-whats-new)
1. [What it is](#1-what-it-is)
2. [What you need](#2-what-you-need)
3. [How to build and run it](#3-how-to-build-and-run-it)
4. [The launcher](#4-the-launcher)
5. [In-game keys and menus](#5-in-game-keys-and-menus)
6. [What's in the folder](#6-whats-in-the-folder)
7. [Troubleshooting](#7-troubleshooting)
8. [Behind the scenes: how this port was made to run so well](#8-behind-the-scenes-how-this-port-was-made-to-run-so-well)
9. [Credits and licences](#9-credits-and-licences)

---

## Version history and what's new

**V1.3 Stable Refined Edition** is the current release (download: `Ghost-in-the-Shell-Recompiled-v1.3.zip` on the
[Releases](../../releases) page).

**V1.1** was thoroughly game-tested live on stream, played through up to Mission 9. The **V1.2** and **V1.3**
iterations that followed only improved performance and reduced hitching further, even where none was noticeable
before. Those refinements came from lessons learned while working on other recompilation projects.

**New since V1.1:**

- **Build from your own disc.** The download no longer contains a prebuilt game: no translated or compiled game
  code, no disc data and no Sony BIOS. The launcher's **Build Game** panel checks your disc, translates it and
  compiles it on your PC with a bundled compiler, with the same LTO + PGO optimisations as before (or a faster
  **Quick build**). Progress bars, a time-left estimate, Stop / Resume, and a log are built in.
- **No more pauses from a sleeping hard drive.** The game copies your disc image into memory in the background
  while you play (about 650 MB of RAM, at low priority). Many hard drives park their heads after a few seconds of
  quiet, so the first disc read after a quiet spell could take half a second. Now every read comes from memory.
  In testing, the slowest disc read over four missions was 0.4 ms. `PSX_DISC_PRELOAD=0` turns it off.
- **Shared code checks.** When new game code loads, identical checks now share one result instead of repeating
  (about 15× fewer checksums when a module loads).
- **A lighter diagnostic** in the part of the runtime that handles rarely used code paths, so it no longer slows
  down long wait loops.
- **FPS counter position:** a new Extras option, **Screen edge** or **Inside the game picture**. Inside the game
  picture puts the clock in the corner of the 4:3 game image, so it stays in view when you crop the black bars in
  OBS.
- **Slow-frame log:** when you quit, the game writes `game\psx_slow_frames.csv`, listing any frame that took longer
  than 25 ms, which makes stutters easy to report.
- **V1.3:** a small launcher fix and general tidy-up.
## 1. What it is

The game's MIPS code was translated into C and compiled into a real Windows program, so it isn't a traditional
emulator interpreting the game as it runs. Every mission runs at a locked 60 fps on a 2015-era quad-core
(i7-6700) with an RTX 3060, at up to 8× internal resolution.

![In game, with the chroma FPS counter](preview/06-in-game.png)

## 2. What you need

- Windows 10 or 11 (64-bit).
- Microsoft Edge (every Windows 10/11 PC has it) or Chrome, for the launcher's window.
- **Your own disc image** of *Ghost in the Shell (USA)*: the `.bin` and its `.cue`, made from your own copy.
  **The game disc is not included and must never be shared.**
- About **4 GB** of free space for the build, and a PC with **16 GB of RAM** (the build picks fewer compile jobs
  on PCs with less RAM, and takes longer).
- About 30 minutes for the one-time build on a quad-core PC (Quick build: about 20–25 minutes).
- Java, Python and a C compiler are **not** needed: private copies are bundled.

## 3. How to build and run it

1. Download **`Ghost-in-the-Shell-Recompiled-v1.3.zip`** from the [Releases](../../releases) page.
2. Right-click the zip → **Properties** → tick **Unblock** → OK.
3. Unzip the **whole** folder somewhere with about 4 GB free, such as `C:\Games`.
4. Copy your disc image (the `.bin` and its `.cue`) into the **`disc`** folder.
5. Double-click **`Ghost in the Shell Launcher.bat`**. The launcher opens in its own window, with music.
6. Under **Build Game**, press **⚙ Build game**, once. It:
   - checks your disc: only the unmodified USA disc is accepted (Track 01: 655,683,504 bytes, MD5
     `6926d77ff2737521a132ead8ab1cc844`);
   - translates the boot program and all 13 missions' code (unpacked from your disc) into C;
   - compiles and links them with the bundled Clang, and puts the game in `game\`.

   Everything stays inside the folder, and the log is in `builder\logs\`. You can close the launcher while it
   builds. If the build stops, **↻ Resume build** carries on from the last finished step. **⚡ Quick build** skips
   LTO + PGO, so it builds faster but runs a little heavier.

   ![The Build Game panel while it builds](preview/08-build-game.png)

7. Press **▶ PLAY**.

## 4. The launcher

Everything on one page, saved automatically:

- **Play:** starts the game. The disc is found in the `disc` folder, or you can pick it with **Choose disc…**.
- **Build Game:** builds the game from your disc: **Build game** (LTO + PGO) or **Quick build**, **Stop**,
  **Resume build** and **Rebuild from scratch**, with a progress bar for the whole build and for each step, and the
  build log.
- **Display:** Windowed / Borderless / Fullscreen, window size, and VSync (On, Adaptive, Off). Window sizes are
  in Windows-scaled pixels, so with 200% display scaling, 960 makes a 1920×1440 window.
- **Graphics:**
  - Internal resolution: Native (1x) up to 8x, Match display, or Auto. Auto drops the resolution if the GPU falls
    behind.
  - Screen model: CRT, Composite or Trinitron colour.
  - Scanlines, with a strength slider.
- **Controller:**
  - Player 1 device: **Any controller + keyboard** (the default and recommended: any pad you plug in, on any PC,
    plus the keyboard), a specific pad, Keyboard, or None.
  - Pad type: Analog (DualShock) or Digital.
  - Stick dead zone.
  - **Remap controller:** click a PS1 button, then press the pad button. The launcher reads your pad directly.
  - **Remap keyboard:** click a PS1 button, then press a key.
- **Memory Cards:** for each card:
  - Inserted on/off, the 15-block usage bar, and the save titles stored on the card.
  - **Browse**, **New card** (a blank formatted card), **Back up** (a dated copy in `saves\backups`), and **Open
    folder**.

![Controller and memory cards](preview/02-controller-memory-cards.png)

- **Extras:**
  - **FPS counter:** a green seven-segment clock, **F** in game.
  - **Corner:** top-left, top-right, bottom-left or bottom-right.
  - **Style:** **Full** (the clock in its dark panel) or **Chroma** (only the green digits and "FPS", with no box
    behind them, for widescreen bars or recording).
  - **Render thread:** recommended on.
- **Top bar:** music on/off and volume, the background choice ("Excel's Default Motoko GITS" or "Code rain
  only"), and sound effects on/off and volume.

![Extras: FPS counter corner, position and style](preview/03-extras-fps-counter.png)

## 5. In-game keys and menus

| Key | Does |
|---|---|
| **F1** or **F10** | Settings menu (Graphics, Display, Audio, Controls, System) with the GITS look. **System → Return to launcher** closes the game and brings you back to the launcher (press it twice). |
| **F7** | Save states and replays (12 slots each, with a picture of where you saved). **Tab** switches between them. |
| **F** | FPS counter on/off. |
| **F11** or **Alt+Enter** | Fullscreen. |
| Keyboard default | Arrows = D-pad, **X** ✕, **S** ○, **Z** □, **A** △, **Q/W/E/R** L1/R1/L2/R2, **Enter** START, **Right Shift** SELECT (remap in the launcher). |

A controller (Xbox, PlayStation, GameSir or generic) works with the normal layout. With the default **Any
controller + keyboard** setting, whatever pad is plugged in drives Player 1, so moving the folder to another PC
needs no setup.

**System → Restart game** reboots the game straight back in with the same disc (the launcher stays quiet; its
music only comes back once you really close the game). If it ever can't restart, it returns to the launcher
rather than asking for a disc.

![The F1 settings menu](preview/04-f1-settings-menu.png)

![The F7 save states](preview/05-f7-save-states.png)

## 6. What's in the folder

| Folder / file | What it is |
|---|---|
| `Ghost in the Shell Launcher.bat` | Starts the launcher. Use this to play. |
| `game\` | The game's settings, art, mods and run-time tools; the build puts `Ghost_in_the_Shell_USA_Recompiled.exe` here. |
| `builder\project\` | The PSXRecomp framework, runtime, recompiler and menu sources, the build script, the disc tools (`pex_unpack.py`, `pex_captures.py`, `rebuild_captures.py`) and the build data (code addresses and hashes only, plus the PGO profile). |
| `builder\toolchain\` | The bundled compiler: Clang/LLD (llvm-mingw), CMake, Ninja, Python, SDL3, zlib, with their licences. |
| `launcher\` | The launcher's page, its art and music, the program, and its private Java runtime. |
| `disc\` | Put your own `.bin` + `.cue` here. |
| `saves\` | Your memory cards (`card1.mcd`, `card2.mcd`), created on first save. |
| `licenses\` | Licences for the framework and the bundled parts. |
| `README.md` | The full guide (this page). |

## 7. Troubleshooting

- **"does not match the USA disc":** only an unmodified 1:1 BIN/CUE dump of the USA disc (SLUS-00552) can be
  built. European or Japanese discs, patched images, CHD and ISO files are refused.
- **The build stopped or failed:** press **↻ Resume build**. If it fails again at the same step, check the free
  disk space and RAM, and the **Build log** (`builder\logs\`, which contains no game code). Antivirus scanning can
  slow the compile a lot; excluding the folder helps.
- **The very first start on a new PC is slow:** that's expected, and only the first time. The game is one large
  program (about 390 MB of native code), and Windows Defender and SmartScreen check all of it the first time it
  runs, especially when it came out of a downloaded zip. Later starts are quick (about a second). Unblocking the
  zip before unzipping (step 2 above) helps.
- **My pad works in the launcher but not in the game:** set **Controller → Player 1 device** to **Any controller +
  keyboard**. A pad picked by name is that one physical pad, so a different PC's pad won't match it.
- **The launcher doesn't open:** unzip the *whole* folder first; it can't run from inside the zip preview.
- **"No disc yet":** the `.cue` must sit next to its `.bin` in `disc\`, or use **Choose disc…**.
- **Choppy on a slower PC:** set Internal resolution to **Native** or **Auto**, keep **Render thread** on, and
  try VSync **Adaptive**.
- **Faint dark diagonal lines on some GPS / radar screens:** a known side effect of drawing above Native
  resolution (see below). Native resolution removes them.

---

## 8. Behind the scenes: how this port was made to run so well

![In game, mid-mission](preview/07-in-game-action.png)

The starting point was the community PSXRecomp framework and a release kit built for the **European** disc
(SCES-01050) and a Sony BIOS. This port was rebuilt for the **USA** disc, then tuned until every mission ran at a
locked 60 fps on a 2015-era quad-core (i7-6700) with an RTX 3060.

### Retargeting to the USA disc, with no Sony BIOS
- The USA disc was probed (serial SLUS-00552, entry point 0x8002252C) and the project was regenerated for it.
- The boot code was recompiled into native C: about 1,130 functions to start with.
- It boots on **OpenBIOS**, an open-source PlayStation BIOS. No copyrighted Sony BIOS file is needed or included.

### Getting rid of "half-speed audio" and choppiness
On the first builds, much of the game ran slowly. Fixing that took several steps:
- **Game code loaded at run time.** The PS1 version swaps code in and out from the disc, and that code was
  falling back to a slow interpreter. It is now translated to native code as well. A mistake made along the way
  disabled the background compiler; once found, it was fixed and re-checked after every later change.
- **Idle waiting.** The game spends a lot of time in loops waiting for the next video frame. Those loops were
  checked by hand and marked as safe to skip, so the PC no longer burns time on them.
- **Building everything into the exe.** Code compiled into the exe runs faster than code compiled in the
  background. All the areas captured while playing were built straight into the exe.

### Every mission, straight from the disc
Mission 2 onward was still choppy at first, because each new mission loads code that hadn't been seen yet.
- **The disc format.** Each mission's code (`S01`–`S13\MAIN.PEX`) is stored compressed. The game's own
  decompressor was located by watching which instruction wrote the code into memory (a small bit-level LZ
  scheme). It was re-implemented, and the result checked against live game memory.
- **The result:** all 13 missions, the title screen and the loader are unpacked from the disc during the build.
  About 1.2 GB of generated C is compiled into the exe, so no mission falls back to slow code. A mission nobody
  had played yet was tested and ran at full speed with no slow fallback at all.
- **Build from your own disc.** Play-testing recorded which parts of each module actually run. The
  download keeps only those addresses and a hash of each piece; the build cuts the code itself out of your own
  disc and checks every piece against its hash. 76 of the 79 recorded pieces come straight from the disc's
  modules; the other 3 (tiny) are compiled in the background the first time they run, as before.

### A faster exe: link-time and profile-guided optimisation
- The exe is built with **LTO** (link-time optimisation) and **PGO** (profile-guided optimisation). For PGO,
  the compiler first watches the game being played, then optimises the code paths it saw being used most.
- On the same 60-second test, that raised the average speed from **0.89× to 0.99×** and used **21% less CPU**.

### The big gameplay fix: a render thread, and one wasteful sync
- Drawing the graphics on the same CPU thread as the game added about 6 ms to every frame. With VSync on, any
  frame that ran late waited for the next screen refresh, so the game dropped toward 30 fps (about 0.6× speed).
  Graphics now run on their own CPU core.
- The game rewrites the PS1's "display mode" register every frame, even when nothing changes. The framework
  treated every write as a real change and stopped the render thread to catch up, about 1,500 times in under two
  minutes. Repeated identical writes are now ignored, and the mission briefing went from **0.80× to a locked
  1.00×**.

### Picture fixes
- **Black strip on movies:** the framework blanked the last 8 columns of the 24-bit movie picture. That is now
  off for this game.
- **"Mirrored" strip on GPS screens:** the game asks the video chip for a picture slightly wider than it
  actually draws (332–340 columns instead of 320). The extra columns showed leftover video memory. On a TV they
  are hidden in the overscan border; here they're cropped.
- **Known issue, faint diagonal hairlines above Native resolution:** neighbouring triangles in the game are
  positioned separately and rounded to whole pixels, so at 4× tiny gaps can show. The fix (drawing
  semi-transparent layers on the PS1's own pixel grid) is planned for a later version.

### Finishing touches
- **The launcher:** built from scratch in the same style as the other Vibecoded projects, with the logo cut out
  of its artwork, Motoko or code-rain backgrounds, music, and display, graphics, controller and memory-card
  settings on one page. The memory card manager reads the PS1 card format itself, so it can list save titles.
- **The in-game F1 menu:** a new "gits" theme in neon green and cyan, with the logo header, a Motoko art panel
  and CRT scanlines, and settings regrouped to match the launcher.
- **The F7 save-state and replay screens** use the same look.
- **The FPS counter:** a seven-segment "alarm clock" drawn by the game itself, with a choice of corner and a
  chroma style.

## 9. Credits and licences

- **Port, launcher, menu theme and tuning:** Vibecoded By E.Limes, together with Claude.
- **Framework:** PSXRecomp and recomp-ui (Matthew Stanley and contributors), distributed under the **PolyForm
  Noncommercial** licence. **This project is for personal, non-commercial use only.**
- **BIOS:** OpenBIOS, from the PCSX-Redux project. Its licence is in the download's `licenses\` folder.
- **Build toolchain:** LLVM/Clang (llvm-mingw), mingw-w64, CMake, Ninja, Python, SDL3 and zlib, covered in
  `builder\toolchain\licenses\TOOLCHAIN-NOTICES.md` in the download.
- **Other parts:** Tiny C Compiler, Python, SDL, Dear ImGui and stb are covered in
  `licenses\THIRD_PARTY_NOTICES.md` in the download.
- *Ghost in the Shell* © Shirow Masamune / Kodansha. The game © Sony Computer Entertainment / Exact. This is a
  free, fan-made, non-commercial project. The download contains no game code, no disc image and no Sony BIOS:
  you need your own copy of the game, and the game is built from it on your PC.
