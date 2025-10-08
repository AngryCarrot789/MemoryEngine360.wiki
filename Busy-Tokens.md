# What are busy tokens?
MemoryEngine360 is designed to be multithreaded, but since connections are not thread safe, there exists a `BusyToken` to synchronize access to the engine's connection. 

In the status bar or in a popup you might see "Waiting for busy operations...", which means an operation is trying to run that requires the connection, but something else is currently using it.

![Image](https://github.com/user-attachments/assets/427d8313-47dc-41dc-b919-7816c5ef962b)

# Quick Release Intention
The event `BusyLock.UserQuickReleaseRequested` is fired when an operation tries to obtain the busy token and intends to use it for a short amount of time.

Ideally the only listener will be the one using the token currently. It should then release the token when the event is fired (it doesn't have to be in the same call frame, it can be eventually).

This is currently only used for the Edit Value commands for scan results and saved addresses; editing the value will pause the scan or memory view auto-refresh until the edit operation completes, then the scan/refresh will continue.
