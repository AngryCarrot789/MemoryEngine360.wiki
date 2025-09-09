This page walks you through creating a custom connection to, for example, add support for a specific console (e.g. PS2)

Before doing this, you will need a plugin. See [Plugins](Plugins) for more info on how to set one up.

For a full example, check out the XBDM plugin.

# Connection Type
Connection support is provided via a `RegisteredConnectionType`.

This class requires a display name (e.g. **"PS2"**), a long description (e.g. **"Connects to a PS2 via ... some mechanism ..."**), and optionally an icon and footer text. These are used to show an entry in the `Open Connection` view (by pressing CTRL + O).

Then, override the method `Task<IConsoleConnection?> OpenConnection(UserConnectionInfo? _info, CancellationTokenSource cancellation)`. This method returns a task that provides the established connection. 

- The cancellation token source becomes cancelled automatically when the user clicks the cancel button.

- The `_info` parameter is a custom model object that your connection type can define. It is the same instance returned by the virtual method `UserConnectionInfo? CreateConnectionInfo(IContextData context)` (which returns `null` by default)

This method can show message dialogs and return null if errors are encountered, e.g.:
```cs
// Note: OpenConnection is called on a background "Activity" thread, 
// so you must jump back to the main thread via the application dispatcher.
// Even though IMessageDialogService does this for us, it's still good to be explicit about it.
await await ApplicationPFX.Instance.Dispatcher.InvokeAsync(async () {
    await IMessageDialogService.Instance.ShowMessage("Error", "Encountered an error while connecting to PS2: " + errorText);
});
```

Finally, register your connection type via the `ConsoleConnectionManager`. For example:
```cs
ConsoleConnectionManager manager = ApplicationPFX.Instance.ServiceManager.GetService<ConsoleConnectionManager>();
manager.Register("console.ps2.customId", new ConnectionTypePS2());
```

# Custom connection info control
This will let you place a control in the `Open Connection` view when you select your custom connection type.

First, you must define a class deriving from `UserConnectionInfo` and return a new instance of it in the method `CreateConnectionInfo`.

Then in your plugin's `OnApplicationFullyLoaded` you must register the model with a control type that implements the interface `IConsoelConnectivityControl`.

For example: 
```cs
OpenConnectionView.Registry.RegisterType<ConnectToPS2Info /* model */>(() => new OpenPS2ConnectionView() /* control */)
```

Then you can use normal code-behind and/or MVP to 'bind' the model and the view. If you wish, you can use MVVM by making the model implement `INotifyPropertyChanged`.