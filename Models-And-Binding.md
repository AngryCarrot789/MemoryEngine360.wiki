# Models
MemEngine360 doesn't really use any particular architecture. The closest would be MVC, except the views themselves are controllers. So perhaps the Code-Behind Architecture?

- Models contain the properties and fire events when a property changes. When an event fires, it may mean different similar properties change
- The views add/remove event handlers on the models, and update the appropriate controls.

# Binding helpers

The `IBinder` framework, found in the namespace `PFXToolKitUI.Avalonia.Bindings`, aims to massively simplify binding model values to controls, and there's a lot of different binders for different scenarios.
Here are some of the common ones

### EventPropertyBinder
The most common binder used, a lightweight version of `AvaloniaPropertyToEventPropertyBinder` that does not listen to avalonia property changes. Uses the same updateControl/updateModel mechanism

### MultiEventPropertyBinder
Similar to `EventPropertyBinder` but can listen to multiple events to fire `updateControl`

### AvaloniaPropertyToEventPropertyBinder
Effectively binds an avalonia property to a CLR property. Uses two `Action<IBinder<TModel>>` called `updateControl` (required) and `updateModel` (optional; maybe you want the control to be read only so it can't change the model)

### TextBoxToEventPropertyBinder and TextBoxToDataParameterBinder
TextBox specific binders use a `Func<IBinder<TModel>, string>` to get the text from a model, and an async function `Func<IBinder<TModel>, string, Task>` to try and update the model based on the text in the text box, or do something like show the user a dialog containing the problem with the text.

We use this for the Start and Length fields in the Memory Scanning Options panel.

### EventPropertyEnumBinder
These are special radio button binders used to "assign" an enum value to a radio button so that, when that radio button becomes checked, the model's enum property is set to whatever value was assigned to that radio button.

### AvaloniaPropertyToEventPropertyGetSetBinder
Similar to `AvaloniaPropertyToEventPropertyBinder` but uses getter/setter functions to get/set the model value.
