# Game Data File Breakdown

All the game data is contained in a single file, currently called `data.dw3d`. It's a binary file that contains a header pointing to all the various chunks, as follows:

## Header

The first part of the file is a `GameDataHeader_t` struct, which has the following parameters, in order:

- A "magic number" (really a magic string), it should always be "DW3D".
- A `GameDataVersion_t` struct containing major, minor, and maintenance version numbers, which must match the values in `version.h` for the game to run.
- A series of `u32` file offsets, each of which points to a position in the file where data types are located, such as `tileTextureSetOffset` and `tileMapsOffset`.

## Data Chunks

The game data header points to various file offsets that should contain the following chunks:

### Tile Texture Set

The first part of this chunk is a `TileTextureSet_t` struct, which contains the number of textures and the size of a tile. Immediately following this struct is the raw pixel data for the textures, which is loaded 32 bits at a time into the `textures` parameter of the struct.

### Tile Maps

The first 32 bits of this chunk are a `u32` declaring how many tile maps will follow. Then, starting immediately after, the data is laid out as follows for each tile map:

- The first part of each section is `TileMap_t` struct, which contains an ID, width, height, etc.
- Immediately following the struct, several `Tile_t` structs should be expected, based on the tile map's width and height.
