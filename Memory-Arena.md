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
|--------------------------------------------------------------------------------------------------|
| MemArena_t |~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ (free space) ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~|
|--------------------------------------------------------------------------------------------------|

|--------------------------------------------- arena size -----------------------------------------|
```

### Memory Allocation

Memory is allocated in blocks, where each block is a doubly linked list, with the parent `MemArena_t` object having a pointer to the first and last blocks. This allows us to allocate memory in two ways:

- Appending (fast): if there's enough memory after the last block, we create a new block immediately.
- Inserting (slower): we iterate through the fragmented memory and insert a new block in the first available space.

`MemArenaBlock_t` is a little different than `MemArena_t` where `size` is concerned, in that `MemArenaBlock_t.size` does NOT include the size of the `MemArenaBlock_t` struct:

```
|--------------------------------------------------------------------------------------------------|
| MemArena_t | MemArena_block_t |    block memory      |~~~~~~~~~~~~~~~ free space ~~~~~~~~~~~~~~~~|
|--------------------------------------------------------------------------------------------------|

|--------------------------------------------- arena size -----------------------------------------|
                                |---- block size-------|
```

### Sub-Arena Creation

Calling `MemArena_AllocSubArena()` will create a `MemArena_t` inside of an existing arena, and initialize its contents. When using this allocation method, it's important to use `MemArena_Free()` when disposing, and NOT call `MemArena_Destroy()`.

### Memory Freeing

Calling `MemArena_Free()` will adjust the `prev` and `next` pointers of the given memory. Freeing a block of memory doesn't change the contents of the memory at all, it just "forgets" it by setting its `next->prev` block to be the same as its `prev`, and setting it's `prev->next` block to be its `next`. It also checks and adjusts the values of the memory arena's `firstBlock` and `lastBlock` parameters.

### Memory Stats

Calling `MemArena_GetStats()` will give you a screenshot of the memory arena's current usage. Details include:

- `totalAllocatedBlocks`: how many blocks are currently allocated and in use
- `totalAllocatedSpace`: how much space (in bytes) is currently allocated and in use
- `largestAllocatedBlock`: the largest block (in bytes) that is currently allocated and in use
- `largestAvailableBlock`: the largest block (in bytes) that can possibly be allocated
- `totalUnallocatedSpace`: all available space that is currently unallocated
- `totalFragments`: all spaces that have been freed between allocated blocks
- `totalFragmentedSpace`: total space (in bytes) of all the fragments
- `totalUnusableSpace`: total of all the fragments that are smaller than the size of `MemArenaBlock_t`