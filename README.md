# Munch Man

Jim Dramis's hit 1982 game for the TI-99/4A, converted to ten machines and the web. Ported by Claude and zeiche.

Download from [Releases](../../releases), or [play it in a web browser](https://zeiche.github.io/ti-munch-man/).

Images below are from the Commodore 64 version.

![Title](screenshots/munchman-c64-title.gif)
![Demo](screenshots/munchman-c64-demo.gif)

## How to play

Lay a chain down every corridor of the maze to finish it, while the enemies close in from all sides. Eat an energizer
and for a while the enemies can be eaten instead. Each maze finished, the next is faster.

## How to run

| Platform | File | How to start it |
|---|---|---|
| Web | [zeiche.github.io/ti-munch-man](https://zeiche.github.io/ti-munch-man/) | Click or press a key. It needs a keyboard or a controller: there are no touch controls |
| Commodore 64 | `MunchMan.prg` | Load it, then `RUN` |
| Commodore 64 | `MunchMan.d64` | Disk image: `LOAD"*",8` then `RUN` |
| Commodore 64 | `MunchMan.crt` | Cartridge image (EasyFlash): it starts by itself |
| Commodore 64 | `MunchMan.tap` | Tape image: `LOAD` then `RUN` |
| Commodore 64 | `MunchMan.wav` | The same tape as sound, to play into a datasette: `LOAD` then `RUN` |
| Amiga | `MunchMan.adf` | Self-booting disk: insert it and switch on |
| Atari ST | `MunchMan.st` | Self-booting disk: insert it and switch on |
| Linux x64 / arm64 | `MunchMan-linux-x64`, `MunchMan-linux-arm64` | `chmod +x` and run; nothing to install |
| macOS 15 or later | `MunchMan-mac-unsigned.zip` | Unzip; the app is not signed by a developer certificate, so the first time: Control-click it, choose Open, then Open again |
| Windows x64 / arm64 | `MunchMan-x64.exe`, `MunchMan-arm64.exe` | Run the exe; nothing to install |
| Sega Mega Drive / Genesis | `MunchMan.gen` | Cartridge image |
| Nintendo 64 | `MunchMan.z64` | Cartridge image |
| SNK Neo Geo | `MunchMan.neo` | Cartridge image, for an arcade board (MVS) or a home console (AES) |
| Super Nintendo | `MunchMan.sfc` | Cartridge image |

The console versions are made for 60 Hz (NTSC) consoles: on a PAL console the Mega Drive, Super Nintendo and Nintendo 64 versions play slower.

Neo Geo:

- Home console (AES): plays as the original.
- Arcade board (MVS): plays as an arcade game. Insert a coin and press Player 1 Start, or with two or more credits
  Player 2 Start for two players taking turns. On free play the title says FREE PLAY and a start costs nothing. There
  is no pause, and the demo does not set the high score. The operator's menu sets LIVES, how many lives a game begins
  with (1 to 9; 3 at first), and DEMO SOUND.

## Controls

A key, the fire button or Start begins a game from the title. At ARE YOU READY? and GAME OVER, R or 8 is REDO (a new
game without the title) and Z or 9 is BACK (to the title); on a console, Start or a button is BACK.

The Neo Geo arcade board (MVS) is the exception: only the stick and the Player 1 and Player 2 Start buttons are used.

| Platform | Move | Start a game | Pause | Other keys |
|---|---|---|---|---|
| Commodore 64 | Joystick in port 1 or port 2, or E S D X | Fire or a key | P | |
| Amiga | Joystick in either port, or E S D X | Fire or a key | P | |
| Atari ST | Joystick in either port, or E S D X | Fire or a key | P | |
| Web | Arrow keys, E S D X or a controller | A key or the controller's fire | P | |
| Linux | Arrow keys, E S D X or a controller | A key or the controller's fire | P | Alt+Enter or F11: full screen. Esc or the controller's Back: quit |
| macOS | Arrow keys, E S D X or a controller | A key or the controller's fire | P | Option+Enter or F11: full screen |
| Windows | Arrow keys, E S D X or a controller | A key or the controller's fire | P | Alt+Enter or F11: full screen. Esc or the controller's Back: quit |
| Sega Mega Drive / Genesis | D-pad, either pad | Start or a button | Start | |
| Nintendo 64 | D-pad or the stick, either controller | Start, A or B | Start | |
| SNK Neo Geo, home console (AES) | Stick, either pad | Start or a button | Start | |
| SNK Neo Geo, arcade board (MVS) | Stick | Player 1 Start or Player 2 Start | not used | |
| Super Nintendo | D-pad, either pad | Start or a button | Start | |

The TI's own keys work on every keyboard: E S D X move, and FCTN 9 BACK, FCTN 8 REDO and FCTN 6 PROC'D are F9, F8 and
F6 (on the Commodore 64: RUN/STOP, F7 and F5). On the title, within its first two seconds, `*` `#` `*` opens the TI's
test menu and `*` `#` `%` shows the credit (`*` is SHIFT 8 or the keypad's `*`, `#` SHIFT 3, `%` SHIFT 5).
