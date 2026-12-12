All the game data is contained in a single file, currently called `data.dw3d`. It's a binary file that should exist in the same folder as the game's executable, and contains a header section with a number of "chunks" immediately following.

## Header

The beginning of the file should have the following contents, in order:

- 4 bytes containing the "magic number", which should always be "DW3D".
- 3 bytes for the version info, which must match the values in `version.h` for the game to run.
   - major version (u8)
   - minor version (u8)
   - maintenance version (u8)
- 12 bytes for the file offsets that point to each chunk.
   - 4 bytes for the tile texture set file offset (i32)
   - 4 bytes for the active sprite texture set file offset (i32)
   - 4 bytes for the startup info file offset (i32)
   - 4 bytes for the tile maps file offset (i32)

## Data Chunks

These chunks can be in any arbitrary order in the file, with the beginning of each chunk defined in the file header's offsets table.

### Tile Texture Set

The first 8 bytes of this chunk contains info about the texture set.

- 4 bytes for the number of textures in the set (u32)
- 4 bytes for the size of a tile (tiles are square, so this is the number of pixels both wide and tall) (u32)

Immediately following is the raw pixel data for the textures. Each pixel is a 32-bit unsigned value, and the number of pixels listed should be the square of the tile size multiplied by the texture count. For example, if there are 8 tiles, and the tile size is 16, the pixel data will be a series of eight 16 * 16 32-bit values, for a total of 8192 bytes.

### Active Sprite Texture Set

The first 12 bytes of this chunk contains details about the texture set.

- 4 bytes for the number of textures in the set (u32)
- 4 bytes for the size of a single frame (frames are square, so this is the number of pixels both wide and tall) (u32)
- 4 bytes for the number of frames in each direction (u32)

Immediately following is a collection of textures, each one starting with 8 bytes for the name of the texture (it will always be 8 bytes, using null characters for blank spaces)

After the name will be the raw pixel data for the textures. Each pixel is a 32-bit unsigned value, and the textures are listed as a series of sub-textures in a specific order based on the `Direction_t` enum, from zero to `Direction_Count`. For example, if zero is `Direction_Left`, then the first sub-texture will be loaded as left-facing. Then if 1 is `Direction_Up`, the next sub-texture will be loaded as upward-facing, etc.

Each sub-texture is listed as a series of frames, based on the frame count. For example, if there are 2 frames, and the frame size is 16, each sub-texture will contain `2 * (16 * 16)`, or 512 pixels. And if there are four directions, each sprite texture will contain `4 * 2` sub-textures, for a total of `8 * 512`, or 4096 pixels per sprite texture.

### Startup Info

This entire chunk is 40 bytes, and contains data about how things should be arranged when the game starts up.

- 4 bytes (u32) for the number of players in the party.
- 4 bytes (i32) for the player's sprite width in pixels.
- 4 bytes (i32) for the player's sprite height in pixels.
- 4 bytes (i32) for the player's sprite offset on the X-axis in pixels.
- 4 bytes (i32) for the player's sprite offset on the Y-axis in pixels.

- 4 bytes (u32) for the ID of the tile map the player should start on.
- 4 bytes (u32) for the tile index of the tile map the player should start on.
- 4 bytes (enum) for the direction the player should be facing at the start.
- 4 bytes (b32) for whether it's AM or PM at the start.
- 4 bytes (r32) for the starting daylight factor.

### Tile Maps

The beginning of this chunk has two parts:

- 4 bytes (u32) defining how many tile maps are present.
- A collection of offsets that map tile map IDs to their offset in this chunk, each offset is 8 bytes:
   - 4 bytes for the tile map ID (u32)
   - 4 bytes for the chunk offset (i32)

Immediately following this are the tile maps themselves, each of which consists of three parts:

- 40 bytes for info about the tile map:
   - 4 bytes for the tile map ID (u32)
   - 16 bytes for the tile map name (char)
   - 4 bytes for the number of tiles on the X axis (u32)
   - 4 bytes for the number of tiles on the Y axis (u32)
   - 4 bytes for the number of portals (u32)
   - 4 bytes for the number of non-player characters (u32)
   - 4 bytes for the tile map's flags (u32)
- A series of 12-byte tiles, the number of which depends on the tile counts for the X and Y axes
   - 4 bytes for the tile's texture index (u32)
   - 4 bytes for a flag telling whether the tile is passable (b32)
   - 4 bytes for the tile's walking speed (enum)
- A series of 12-byte portals, the number of which depends on the portal count
   - 4 bytes for the source tile index (u32)
   - 4 bytes for the destination tile map ID (u32)
   - 4 bytes for the destination tile index (u32)
- A series of 32-byte non-player characters, the number of which depends on the non-player character count
   - 4 bytes for the map tile index (u32)
   - 4 bytes for the NPC width (i32)
   - 4 bytes for the NPC height (i32)
   - 4 bytes for the sprite offset x-axis (i32)
   - 4 bytes for the sprite offset y-axis (i32)
   - 4 bytes for the sprite direction (i32)
   - 4 bytes for the sprite texture index (u32)
   - 4 bytes for a flag telling whether the NPC wanders (b32)
