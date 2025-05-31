This system is inspired from IntelliJ IDEA's activity system, which shows the user what kind of 'big' operation is going on, and provides a means for cancelling and pausing (if supported) the operation.

You'll see them in the right side of the status bar. Clicking on it shows a popup in the bottom-right corner of the main window, which lists all activities currently running.

![image](https://github.com/user-attachments/assets/27b35264-ce05-446f-8d50-f09ce7fe2ed2)

Not everything can be paused, but rarely can things not be cancelled.

## Common Tasks
- `Waiting for busy operations...` MemoryEngine360 is multithreaded, but connections are usually not thread safe, so there exists a synchronization mechanism called "Busy Tokens". When something wants to read/write values, or query information (such as threads or memory sections), it tries to obtain the token. If it couldn't be immediately obtained, it may start an activity waiting for the current token user to stop using it.

- Memory Scanning. This displays text along the lines of `A/B (C MB/D MB)`, prefixed with `Region` or `Chunk` depending if Scan Memory Pages is enabled, respectfully.

- Auto refresh in progress. This means the memory viewer's auto-refresh feature is running and is constantly reading a section of memory into the hex editor.