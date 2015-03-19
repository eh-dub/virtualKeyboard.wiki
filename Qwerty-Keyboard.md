# Description #

The qwerty keyboard looks like a standard qwerty keyboard that faces the user. The user moves her hand around in order to highlight a key. She then performs a finger tap gesture to type the highlighted key.

# Usability #

The qwerty keyboard is faster to type with than the lotus keyboards, yet it is not as fast as the circular keyboard. However, it has a fairly high accuracy, comparable to the lotus keyboards. Overall, this keyboard's user experience level falls between the lotus and circular keyboards.

# Usage in a Project #

For an example of how to use this keyboard in a project, please refer to [this unity file.](https://github.com/asweingarten/virtualKeyboard/blob/master/Virtual%20Keyboard/Assets/study_qwerty.unity)

# Implementation #

The circular keyboard's functionality is implemented in the [*VirtualKeyboard*](https://github.com/asweingarten/virtualKeyboard/blob/master/Virtual%20Keyboard/Assets/Scripts/VirtualKeyboard.cs) and [*KeyActivator*](https://github.com/asweingarten/virtualKeyboard/blob/master/Virtual%20Keyboard/Assets/Scripts/KeyActivator.cs) classes.

The *KeyActivator* class handles focus events for a single key. When the user's hand collides with the key, an *OnKeyLeapFocus* event is triggered. Similarly, when the user's hand leaves the key, an *OnKeyLeapFocusLost* event is triggered.

The *VirtualKeyboard* class manages the whole keyboard. It adds event handlers for the events in *KeyActivator* in order to detect the currently active key. The *OnKeyLeapFocus* event handler highlights the key and sets its *isActive* field to *true*. Conversely, the *OnKeyLeapFocusLost* event handler resets the key's color and sets its *isActive* field to *false*. *VirtualKeyboard* also handles the *KeyTapGestureTriggered* event in the [*LeapGestures*](https://github.com/asweingarten/virtualKeyboard/blob/master/Virtual%20Keyboard/Assets/Scripts/LeapGestures.cs) class in order to trigger typing the active character. To avoid spurious key presses, support is included for debouncing.

The look of the circular keyboard is determined solely by the arrangement of its keys in the [study scene.](https://github.com/asweingarten/virtualKeyboard/blob/master/Virtual%20Keyboard/Assets/Study/study.unity) The [CircleAranger](https://github.com/asweingarten/virtualKeyboard/blob/master/Virtual%20Keyboard/Assets/CircleAranger.cs) class was used to help arrange the keys in a circle.