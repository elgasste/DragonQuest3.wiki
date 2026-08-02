# Memory Arena Breakdown

## Overview

In lieu of regular system memory allocations, this game uses a memory arena. In general, this means:

- We grab a big chunk of memory from the heap as soon as the game starts.
- If we can't grab enough memory, the game won't run.
- We should only try to allocate from that one chunk of memory, using `MemArena_Alloc()`.
- If any allocations fail, the game quits and we show an error message.

## Details

### Arena Creation

Calling `MemArena_Create( MemArena_t** pArena, size_t size )` will allocate a block of memory on the heap of the exact specified size. `*pArena` will point to the start of the arena, and `size` is the total size of the arena, including the size of the `MemArena_t` struct).

```
|--------------------------------------------------------------------------------------------|
| MemArena_t |~~~~~~~~~~~~~~~~~~~~~~~~~~~ (free space) ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~|
|--------------------------------------------------------------------------------------------|

|----------------------------------------- arena size ---------------------------------------|
```