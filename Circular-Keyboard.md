# Description #

The circular keyboard consists of concentric rings of keys, with the most commonly-typed keys in the middle and the least commonly-typed keys on the edges. The user moves her hand around to highlight a key. She then types the key by performing a finger tap gesture.

Highlighting a key changes its color from red to cyan. Typing a key results in a key press sound, which acts as auditory feedback.

# Usability #

This keyboard has the highest typing rates. However, the key accuracy is not very good. In addition, it does not offer as positive a user experience as the other keyboard models.

# Usage in a Project #

For an example of how to use this keyboard in a project, please refer to [this unity file.](https://github.com/asweingarten/virtualKeyboard/blob/master/Virtual%20Keyboard/Assets/study_radial.unity)

# Implementation #

The circular keyboard's functionality is implemented in the [*VirtualKeyboard*](https://github.com/asweingarten/virtualKeyboard/blob/master/Virtual%20Keyboard/Assets/Scripts/VirtualKeyboard.cs) and [*KeyActivator*](https://github.com/asweingarten/virtualKeyboard/blob/master/Virtual%20Keyboard/Assets/Scripts/KeyActivator.cs) classes.

The *KeyActivator* class handles focus events for a single key. When the user's hand collides with the key, an *OnKeyLeapFocus* event is triggered. Similarly, when the user's hand leaves the key, an *OnKeyLeapFocusLost* event is triggered.

The *VirtualKeyboard* class manages the whole keyboard. It adds event handlers for the events in *KeyActivator* in order to detect the currently active key. The *OnKeyLeapFocus* event handler highlights the key and sets its *isActive* field to *true*. Conversely, the *OnKeyLeapFocusLost* event handler resets the key's color and sets its *isActive* field to *false*. *VirtualKeyboard* also handles the *KeyTapGestureTriggered* event in the [*LeapGestures*](https://github.com/asweingarten/virtualKeyboard/blob/master/Virtual%20Keyboard/Assets/Scripts/LeapGestures.cs) class in order to trigger typing the active character. To avoid spurious key presses, support is included for debouncing.

The look of the circular keyboard is determined solely by the arrangement of its keys in the [study scene.](https://github.com/asweingarten/virtualKeyboard/blob/master/Virtual%20Keyboard/Assets/study_radial.unity) The [CircleAranger](https://github.com/asweingarten/virtualKeyboard/blob/master/Virtual%20Keyboard/Assets/Scripts/CircleAranger.cs) class was used to help arrange the keys in a circle.