# Controller Buttons

The following NES controller buttons are mapped to the following keys:

- NES A: keyboard X
- NES B: keyboard Z
- NES Start: keyboard Enter
- NES Select: keyboard Shift
- NES D-Pad: keyboard Arrow Keys

# Diagnostics Window

Pressing F8 toggles the diagnostics window, which offers some useful information, as well as some debug settings:

- Target Frame Rate: this defaults to 60 FPS, but can be changed in increments of 30 for a minimum of 30 FPS to a maximum of 120 FPS.
- Graphics Scale: this defaults to 2.0, but can be changed in increments of 0.5 for a minimum of 1.0 to a maximum of 4.0.
- Enable No-Clip: this toggles no-clip mode, which allows the player to walk through solid objects (although the map edges are hard boundaries).
- Show Hit Boxes: this allows you to view all entity hit boxes, which is useful for checking collision detection.
- Enable Fast Movement: this allows the player to bypass normal tile speed parameters and move very fast, which is useful for getting to a specific location very quickly.
- Reset Debug Flags: this shuts off all the debug flags and essentially returns the game to "normal".
- Dump Memory Stats: this writes a detailed description of the memory arena status, which is useful for debugging possible memory leaks or other discrepancies.

There are also some additional shortcut keys that trigger debug flags (these can be pressed either on the number keys or the numpad):

- `1`: toggles no-clip mode
- `2`: toggles hit boxes
- `3`: toggles fast movement