# Munch Man

Texas Instruments' 1982 game for the TI-99/4A (Jim Dramis), converted from the TI program to
seven machines. Ported by Claude and zeiche.

Download from [Releases](../../releases).

Images below are from the Commodore 64 version.

![Title](screenshots/munchman-c64-title.gif)
![Demo](screenshots/munchman-c64-demo.gif)

## How to run

| Platform | File | How to start it |
|---|---|---|
| Commodore 64 | `MunchMan.prg` | Load it, then `RUN` |
| Commodore 64 | `MunchMan.d64` | Disk image: `LOAD"*",8` then `RUN` |
| Atari 800 / XL / XE | `MunchMan.atr` | Self-booting disk: insert it and switch on |
| Amiga | `MunchMan.adf` | Self-booting disk: insert it and switch on |
| Atari ST | `MunchMan.st` | Self-booting disk: insert it and switch on |
| Linux x64 / arm64 | `MunchMan-linux-x64`, `MunchMan-linux-arm64` | `chmod +x` and run; nothing to install |
| macOS | `MunchMan-mac-unsigned.zip` | Unzip; the app is not signed by a developer certificate, so the first time: Control-click it, choose Open, then Open again |
| Windows x64 / arm64 | `MunchMan-x64.exe`, `MunchMan-arm64.exe` | Run the exe |

The Atari 800 / XL / XE version is unfinished: it has no sound yet, and some rows' colours are not yet right.

## Controls

On every platform, E S D X move Munch Man (the TI's own keys), as does a joystick or controller. A key or the fire
button starts a game from the title. P pauses. At ARE YOU READY? and GAME OVER, R or 8 is REDO and Z or 9 is BACK.

| Platform | Controller | Other keys |
|---|---|---|
| Commodore 64 | A joystick in port 1 or port 2 | |
| Atari 800 / XL / XE | A joystick | |
| Amiga | A joystick in either port | |
| Atari ST | A joystick in either port | |
| Linux | A controller | Arrow keys move. Alt+Enter or F11: full screen. Esc or the controller's Back: quit |
| macOS | A controller | Arrow keys move. Option+Enter or F11: full screen |
| Windows | A controller | Arrow keys move. Alt+Enter or F11: full screen. Esc or the controller's Back: quit |
