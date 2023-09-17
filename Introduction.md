# DLL Injection

This program uses a very classic technique of DLL injection. The structure of this technique is as follows:

1. Allocate memory into the target process.
2. Write the path to the DLL into the allocated memory.
3. Create a remote thread in the target process and run `LoadLibraryA` in the thread with it pointed at the DLL path.

Throughout this program, we heavily rely on the rust [winapi](https://docs.rs/winapi/latest/winapi/) library which gives us access
to the APIs and functions originally defined and documented in the [Win32 API](https://learn.microsoft.com/en-us/windows/win32/api/).