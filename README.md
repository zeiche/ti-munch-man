# Munch Man

Texas Instruments' 1982 game for the TI-99/4A (Jim Dramis), converted from the TI program to
ten machines and a web browser. Ported by Claude and zeiche.

Download from [Releases](../../releases). Play in a browser: https://zeiche.github.io/ti-munch-man/

Images below are from the Commodore 64 version.

![Title](screenshots/munchman-c64-title.gif)
![Demo](screenshots/munchman-c64-demo.gif)

## How to run

| Platform | File | How to start it |
|---|---|---|
| Commodore 64 | `MunchMan.prg` | Load it, then `RUN` |
| Commodore 64 | `MunchMan.d64` | Disk image: `LOAD"*",8` then `RUN` |
| Commodore 64 | `MunchMan.crt` | EasyFlash cartridge image: attach it and switch on |
| Commodore 64 | `MunchMan.tap`, `MunchMan.wav` | Tape image, and the same tape as audio: `LOAD`, then `RUN` |
| Amiga | `MunchMan.adf` | Self-booting disk: insert it and switch on |
| Atari ST | `MunchMan.st` | Self-booting disk: insert it and switch on |
| Sega Mega Drive / Genesis | `MunchMan.gen` | Cartridge image |
| Super Nintendo | `MunchMan.sfc` | Cartridge image |
| Nintendo 64 | `MunchMan.z64` | Cartridge image |
| SNK Neo Geo | `MunchMan.neo` | `.neo` cartridge image (as the MiSTer's NeoGeo core loads): the arcade board (MVS) or the home console (AES) |
| Linux x64 / arm64 | `MunchMan-linux-x64`, `MunchMan-linux-arm64` | `chmod +x` and run; nothing to install |
| macOS | `MunchMan-mac-unsigned.zip` | Unzip; the app is not signed by a developer certificate, so the first time: Control-click it, choose Open, then Open again |
| Windows x64 / arm64 | `MunchMan-x64.exe`, `MunchMan-arm64.exe` | Run the exe |

## Controls

On every platform with a keyboard, E S D X move Munch Man (the TI's own keys), as does a joystick or controller. A key
or the fire button starts a game from the title. P pauses. At ARE YOU READY? and GAME OVER, R or 8 is REDO and Z or 9
is BACK. The TI's FCTN keys are F9 BACK, F8 REDO and F6 PROC'D (on the Commodore 64: RUN/STOP, F7 and F5). On the
title, within its first two seconds, `*` `#` `*` opens the TI's test menu and `*` `#` `%` shows the credit (`*` is
SHIFT 8 or the keypad's `*`, `#` SHIFT 3, `%` SHIFT 5).

| Platform | Controller | Other keys |
|---|---|---|
| Commodore 64 | A joystick in port 1 or port 2 | |
| Amiga | A joystick in either port | |
| Atari ST | A joystick in either port | |
| Mega Drive / Genesis | Either pad: the d-pad moves; Start or a button starts; Start pauses | |
| Super Nintendo | Either pad: the d-pad moves; Start or a button starts; Start pauses | |
| Nintendo 64 | Either controller: the d-pad or the stick moves; A and B are fire; Start starts and pauses | |
| Neo Geo, home console (AES) | Either pad: the stick moves; a button or Start starts; Start pauses | |
| Neo Geo, arcade board (MVS) | Coins and Start: Start for one player, Start 2 (two credits) for two taking turns; free play on the board's DIP switch | |
| Linux | A controller | Arrow keys move. Alt+Enter or F11: full screen. Esc or the controller's Back: quit |
| macOS | A controller | Arrow keys move. Option+Enter or F11: full screen |
| Windows | A controller | Arrow keys move. Alt+Enter or F11: full screen. Esc or the controller's Back: quit |
