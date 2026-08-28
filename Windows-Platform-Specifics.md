This page details Windows-specific implementations of `platform.h` methods, as well as debug flags and how to toggle them.

## Key Mappings

### Gameplay keys

The following keys are bound to the equivalent of the NES controller buttons:

- NES A: keyboard X
- NES B: keyboard Z
- NES Start: keyboard Enter
- NES Select: keyboard Shift
- NES D-Pad: keyboard Arrow Keys

### Debug keys

These keys are bound to the following operations:

- `ctrl + m` prints the current memory usage to the log file.
- `F8` toggles the diagnostics view.
- `ctrl + s + up-arrow` increases the graphics scale in increments of 0.5x, up to 4.0x.
- `ctrl + s + down-arrow` decreases the graphics scale in increments of 0.5x, down to 0.5x.
- `ctrl + f + up-arrow` increases the game's frame rate in increments of 30 FPS, up to 120 FPS.
- `ctrl + f + down-arrow` decreases the game's frame rate in increments of 30 FPS, down to 30 FPS.
- `1` toggles no-clip mode. when enabled, the player can walk through non-passable tiles.
- `2` toggles showing entity hit boxes. when enabled. entity hit boxes are visible inside their sprites.

## Logging

Log messages are printed out to a file called `dw3.log`, which should exist in the same directory as the game's executable. Every time the game launches, a new time-stamped log of the game's runtime is appended.

