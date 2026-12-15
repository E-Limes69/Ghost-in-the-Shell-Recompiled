# GHOST IN THE SHELL — RECOMPILED

## Native PC Recompilation Of Ghost in the Shell (PS1, USA)

**GHOST IN THE SHELL (USA) — NATIVE PC RECOMPILATION · V1.1 STABLE LAUNCH VERSION**

A native Windows version of the 1997 PlayStation game *Ghost in the Shell* (USA, SLUS-00552), with its own
launcher, a restyled in-game menu, save states and a green digital FPS counter. **Vibecoded By E.Limes.**

![Launcher](preview/01-launcher.png)

---

## Contents

1. [What it is](#1-what-it-is)
2. [What you need](#2-what-you-need)
3. [How to run it](#3-how-to-run-it)
4. [The launcher](#4-the-launcher)
5. [In-game keys and menus](#5-in-game-keys-and-menus)
6. [What's in the folder](#6-whats-in-the-folder)
7. [Troubleshooting](#7-troubleshooting)
8. [Behind the scenes: how this port was made to run so well](#8-behind-the-scenes-how-this-port-was-made-to-run-so-well)
9. [Credits and licences](#9-credits-and-licences)

---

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
- About 600 MB of free space.
- Java is **not** needed: a small private Java runtime is bundled.

## 3. How to run it

1. Download **`Ghost-in-the-Shell-Recompiled-v1.1.zip`** from the
   [Releases](../../releases) page.
2. Right-click the zip → **Properties** → tick **Unblock** → OK. (This makes the very first start much faster.)
3. Unzip the **whole** folder somewhere, such as your Desktop or `C:\Games`.
4. Copy your disc image (the `.bin` and its `.cue`) into the **`disc`** folder.
5. Double-click **`Ghost in the Shell Launcher.bat`**. The launcher opens in its own window, with music.
6. Press **▶ PLAY**.

## 4. The launcher

Everything on one page, saved automatically:

- **Play:** starts the game. The disc is found in the `disc` folder, or you can pick it with **Choose disc…**.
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

![Extras and the FPS counter](preview/03-extras-fps-counter.png)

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
| `game\` | The recompiled game: `Ghost_in_the_Shell_USA_Recompiled.exe` plus its settings, art, mods and tools. |
| `launcher\` | The launcher's page, its art and music, the program, and its private Java runtime. |
| `disc\` | Put your own `.bin` + `.cue` here. |
| `saves\` | Your memory cards (`card1.mcd`, `card2.mcd`), created on first save. |
| `licenses\` | Licences for the framework and the bundled parts. |
| `README.md` | The full guide (this page). |

## 7. Troubleshooting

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
- **The old blue "PLAYSTATION" launcher appears:** only start the game through `Ghost in the Shell Launcher.bat`.
  The launcher keeps the old one switched off, and "Return to launcher" in the F1 menu comes back to it.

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
  About 1.1 GB of generated C was compiled into the exe, so no mission falls back to slow code. A mission nobody
  had played yet was tested and ran at full speed with no slow fallback at all.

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
- **Other parts:** Tiny C Compiler, Python, SDL, Dear ImGui and stb are covered in
  `licenses\THIRD_PARTY_NOTICES.md` in the download.
- *Ghost in the Shell* © Shirow Masamune / Kodansha. The game © Sony Computer Entertainment / Exact. This is a
  free, fan-made, non-commercial project. The download contains no disc image and no Sony BIOS: you need your own
  copy of the game.
