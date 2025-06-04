# Data Manager

The data manager is used to store local context data in a control, and implements context data inheritance containing the merged context data for all of a control's visual parents and itself. The fully merged context data is called the Inherited Context. 

When the inherited context changes, the `InheritedContextChangedEvent` is fired for every visual control in the subtree of the control that caused the inherited context to change (including that control too).

There's two ways the inherited context can change: The visual parent of a control changes, or the local context data of a control is modified.