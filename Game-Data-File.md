All the game data is contained in a single file, currently called `data.dw3d`. It's a binary file that should exist in the same folder as the game's executable, and contains a header section with a number of "chunks" immediately following.

## Header

The beginning of the file should have the following contents, in order:

- 4 bytes containing the "magic number", which should always be "DW3D".
- 3 bytes for a `GameDataVersion_t` struct containing major, minor, and maintenance version numbers (all u8s, in that order), which must match the values in `version.h` for the game to run.
- 12 bytes for a `GameDataFileOffsets_t` struct, which contains the file offset for each data chunk.
   - 4 bytes for the tile texture set file offset (i32).
   - 4 bytes for the active sprite texture set file offset (i32).
   - 4 bytes for the tile maps file offset (i32).

## Data Chunks

These chunks can be in any arbitrary order in the file, with the beginning of each chunk defined in the file header's offsets struct.

### Tile Texture Set

The first 12 bytes of this chunk is a `TileTextureSet_t` struct, which contains details about the texture set.

- 4 bytes for the number of textures in the set (u32).
- 4 bytes for the size of a tile (tiles are square, so this is the number of pixels both wide and tall) (u32).
- 4 bytes for a pointer to the texture pixels (u32*).
   - Note that although this parameter exists in the game data file, its value is not used by the game. It exists here simply for ease of reading the game data directly into a `TileTextureSet_t` struct.

Immediately following is the raw pixel data for the textures, which is loaded 32 bits (u32) at a time into the `textures` parameter of the struct. The number of pixels to be read should be the square of the tile size multiplied by the texture count. For example, if there are 8 tiles, and the tile size is 16, there will be `8 * (16 * 16)`, or 2048 pixels. Each pixel is 4 bytes, so this entire section will be 8192 bytes long.

### Active Sprite Texture Set

The first 16 bytes of this chunk is an `ActiveSpriteTextureSet_t` struct, which contains details about the texture set.

- 4 bytes for the number of textures in the set (u32).
- 4 bytes for the size of a single frame (frames are square, so this is the number of pixels both wide and tall) (u32).
- 4 bytes for the number of frames in each direction (u32).
- 4 bytes for a pointer to the texture pixels (u32*).
   - Note that although this parameter exists in the game data file, its value is not used by the game. It exists here simply for ease of reading the game data directly into an `ActiveSpriteTextureSet_t` struct.

Immediately following is the raw pixel data for the textures, which is loaded 32 bits (u32) at a time into the `textures` parameter of the struct. The textures are loaded as a series of directional textures in a specific order based on the `Direction_t` enum, from zero to `Direction_Count`. For example, if zero is `Direction_Left`, then the first directional texture will be loaded as left-facing. Then if 1 is `Direction_Up`, the next directional texture will be loaded as upward-facing, etc.

Each directional texture is loaded as a series of frames, based on the frame count. For example, if there are 2 frames, and the frame size is 16, each directional texture will contain `2 * (16 * 16)`, or 512 pixels. And if there are four directions, each overall sprite texture will contain `4 * 2` directional textures, for a total of `8 * 512`, or 4096 pixels per sprite texture.

### Tile Maps

The beginning of this chunk has two parts:

- 4 bytes (u32) defining how many tile maps are present.
- A collection of `GameDataObjectOffset_t` objects, one for each tile map. Each offset contains two values:
   - tile map ID (u32).
   - file offset for the tile maps (i32). (this is relative to the beginning of the tile maps chunk)

Immediately following this are the tile maps themselves, each of which consists of two parts:

- 20 bytes for a `TileMapData_t` struct.
   - 4 bytes for the tile map ID (u32).
   - 4 bytes for the number of tiles on the X axis (u32).
   - 4 bytes for the number of tiles on the Y axis (u32).
   - 4 bytes for a flag defining whether the tile map wraps around (b32).
   - 4 bytes for a pointer to the tile map's tiles (u32*).
      - Note that although this parameter exists in the game data file, its value is not used by the game. It exists here simply for ease of reading the game data directly into an `TileMapData_t` struct.
- A collection of 4-byte `Tile_t` structs, the number of which depends on the width and height of the `TileMap_t` struct.
   - 4 bytes for the tile's texture index (u32).
