# AvP: Extinction for PS Vita — v1.0

An unofficial PS Vita port of **Aliens versus Predator: Extinction** (Zono, 2003, original Xbox), the
real-time strategy game. All three campaigns — Marine, Predator and Alien — are playable from start to
finish on real hardware, tested on both the Vita 1000 and 2000.

**No game files are included.** You need your own copy of the game; a Windows tool in the download
turns your disc image into the files the Vita needs.

## Features

- Every mission and tutorial playable, with saving, loading and autosaves
- Full intro and logo movies, and the game's music
- **Vita Settings** page (Options → Vita Settings):
  - Widescreen or the original 4:3 view
  - Frame cap
  - Performance or Original mode
  - Battle animation rate
  - Stick dead zone
  - Button layout (including swapped ✕/○)
  - Brightness
- LiveArea bubble with its own artwork
- Sleep and resume safely; the PS button or sleeping pauses a running mission
- No screen dimming while you play
- Battery and clock display
- "Exit to LiveArea" from the main menu
- Lower clock speeds on menus to save battery

## Requirements

- A PS Vita or PS TV running homebrew (HENkaku / Ensō) with VitaShell
- **The 4th CPU core unlocked** (for example with the CapUnlocker plugin) — required
- `libshacccg.suprx` (the shader compiler) in `ur0:data/external/` or `ur0:data/`
- Your own Xbox copy of the game as a disc image (.iso) or extracted disc folder
- A Windows PC, and about 3 GB free on the Vita's memory card

An overclock is optional; it makes little difference. PS TV is untested.

## Installing

Full steps are in `INSTALL.txt` in the download. In short:

1. Put your disc image in **PUT YOUR GAME HERE** and run **Prepare Vita Files.bat**.
2. Copy the resulting `output\avpe` folder to the Vita as `ux0:data\avpe`.
3. Install `AvP-Extinction-Vita-v1.0.vpk` with VitaShell.

## Known issues

- Autosaves pause the game for about 3 seconds.
- The first start takes a little longer while the shader cache is built.

When you report a problem, please include `ux0:data/avpe/log.txt`.

## Downloads

- `AvP-Extinction-Vita-v1.0.zip` — the game package, Windows prep tool and install guide
- `AvP-Extinction-Vita-v1.0-source.zip` — the source of the Vita port

## Credits

Built on [AVP-Extinction-Port](https://github.com/Adolini1715/AVP-Extinction-Port) and
[AVP-Extinction-Decomp](https://github.com/Adolini1715/AVP-Extinction-Decomp) by Adolini1715,
[xboxrecomp](https://github.com/sp00nznet/xboxrecomp) by sp00nz, audio emulation code from
[xemu](https://github.com/xemu-project/xemu) (LGPL-2.1), VitaSDK, vitaGL and SDL2. Licence texts are
in the `licenses` folder of both downloads.

Aliens versus Predator: Extinction is © 2003 its original rights holders (developed by Zono, published
by Electronic Arts, licensed from Twentieth Century Fox). This is a fan project, not affiliated with or
endorsed by any of them.
