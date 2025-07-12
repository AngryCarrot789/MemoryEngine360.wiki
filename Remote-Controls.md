These are commands, mostly provided by the connection type, that allows you to do one-off cool things.

For example, the XBDM connection allows you to
- List all XBDM commands available
- Show console info and threads
- Show current executable info
- Open the disk tray (cannot be closed remotely for some reason)
- Freeze the console
- Unfreeze the console
- Restart Title (soft reboot)
- Restart console (cold reboot)
- Shutdown the console

The XBDM connection also lets you send a completely custom command. This can be done via File > Send Custom Command. It also lets you show a custom notification at File > Test Notification (XBDM).

Note, responses to some commands may not be fully supported, and so the connection may become corrupted, so use with caution. If it does become corrupted, just press `CTRL+O` to disconnect and then reconnect 