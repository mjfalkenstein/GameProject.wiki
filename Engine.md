This game will use a custom made engine which will support rendering with OpenGL/Vulkan, sound, asynchronous file IO, asynchronous job execution, a global event queue, and more.  The API for each of the subsystems is linked below.

`Engine::start()` initializes all subsystems of the engine, which will be released automatically when the program is terminated.  This function must be called before most parts of the engine can be used.

`Engine::String` the standard string used by this engine, is supported by all engine functions that take strings

`Engine::print(...)` converts the comma-delimited list to Strings and prints to standard output.  This functionality may be moved to an OutputStream class and an instance for STDOUT will be exposed

`Engine::println(...)` same as above, but appends a newline character after printing
