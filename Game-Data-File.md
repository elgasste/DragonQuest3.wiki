# Game Data File Breakdown

All the game data is contained in a single file, currently called `data.dw3d`. It's a binary file that should exist in the same folder as the game's executable, and contains a header section with a number of "chunks" immediately following.

## Header

The beginning of the file should have the following contents, in order:

- 4 bytes containing the "magic number", which should always be "DW3D".
- 3 bytes for a `GameDataVersion_t` struct containing major, minor, and maintenance version numbers, which must match the values in `version.h` for the game to run.
- 4 bytes (i32) defining the file offset for the tile texture set data.
- 4 bytes (i32) defining the file offset for the tile maps data.

## Data Chunks

These chunks can be in any arbitrary order in the file, with the beginning of each chunk defined in the file header.

### Tile Texture Set

The first part of this chunk is a `TileTextureSet_t` struct, which contains the number of textures and the size of a tile. Immediately following this struct is the raw pixel data for the textures, which is loaded 32 bits at a time into the `textures` parameter of the struct.

- The first section is a `TileTextureSet_t` struct, containing these values:
   - texture count (u32).
   - tile size (u32).
   - pointer to textures (u32*, unused).
- The section immediately following this is a series of pixels (each u32), the size of which depends on the texture count and tile size.
   - the number of pixels is the square size of a tile (tile size * tile size) times the number of tiles.

### Tile Maps

The beginning of this chunk has two parts:

- 4 bytes (u32) defining how many tile maps are present.
- A collection of `GameDataTileMapFileOffset_t` objects, one for each tile map. Each offset contains two values:
   - tile map ID (u32).
   - file offset (i32). (note that this is the overall file offset, it is not relative to the chunk offset)

Immediately following this are the tile maps themselves, each of which consists of two parts:

- A `TileMap_t` struct, which (among other data) contains an ID and the number of expected tiles.
- A collection of `Tile_t` structs, the number of which depends on the width and height of the `TileMap_t` struct.

Note that the tile maps don't necessarily need to immediately follow the tile maps chunk header, since we use an offset table to look them up.
