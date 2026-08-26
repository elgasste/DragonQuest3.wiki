## Platform Abstraction

The only platform currently supported is Windows, but this project is designed to openly support any other platform, as long as the following criteria is fulfilled:

- Implement everything in `platform.h`.
   - `Platform_FatalError()` should ultimately exit the game.
   - `Platform_HandleMessages()` should do things like read keyboard/mouse/controller input and update the `Input_t` object, and also handle OS messages.
   - All other functions are pretty self-explanatory
- Create the memory arena with `MemArena_Create()`.
- Create the game object with `Game_Create()`.
- Call `Game_Run()`
- Free up everything after the game stops running.