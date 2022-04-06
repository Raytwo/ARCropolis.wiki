This page will try and regroup some technical terms as well as examples of utilities and techniques that you might not usually need for regular Rust development as a beginner, but that might come in handy in the context of code modding for Nintendo Switch (most examples will be provided for Smash Ultimate).

## Important terms
### FFI (Foreign Function Interface)

While the name might sound complicated and scary, FFI is actually quite simple, especially if you are already used to languages from the C family. 
 
FFI refers to the intercommunication between **different languages** (foreign) using a **function** that respects a specific convention (interface). See? Not so scary anymore! I obviously simplified the explanation quite a bit, but just remember it as a way to make a function visible to other languages and binaries (executables and libraries, such as DLL files) and have them play nice with each others.

In fact, if you have already made a simple code mod plugin, you unknowingly used it already! Most of the standard functions in the language such as opening a file have been reworked to communicate with the game you're modding through FFI.

# External resource(s)
* [cheats.rs](https://cheats.rs/): Invaluable resource for beginners and veterans alike who need a refresher on the syntax. Consider having it open while following the guides!