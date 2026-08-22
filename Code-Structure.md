This project makes use of an opaque struct framework, which is kind of like a pseudo-OOP way of writing C code.

### Forward Declaration

Every struct should be forward-declared in a header file, along with methods for retrieving the size of the struct, how to create it, and and how to free it, as such:

`typedef struct Thing_t Thing_t;`
- Thing_t* Thing_Create( MemArena_t* memArena, u32 maybeSomeKindOfParam );
- void Thing_Free( Thing_t* thing, MemArena_t* memArena );

### Full Definition

### Mock Objects