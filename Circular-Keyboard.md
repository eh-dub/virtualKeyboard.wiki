# Description #

The circular keyboard consists of concentric rings of keys, with the most commonly-typed keys in the middle and the least commonly-typed keys on the edges. The user moves her hand around to highlight a key. She then types the key by performing a finger tap gesture.

# Usability #

This keyboard has the highest typing rates. However, the key accuracy is not very good. In addition, it does not offer as positive a user experience as the other keyboard models.

# Usage in a Project #

For an example of how to use this keyboard in a project, please refer to [this unity file.](https://github.com/asweingarten/virtualKeyboard/blob/master/Virtual%20Keyboard/Assets/Study/study.unity)

# Implementation #

The circular keyboard's functionality is implemented in the [*VirtualKeyboard*](https://github.com/asweingarten/virtualKeyboard/blob/master/Virtual%20Keyboard/Assets/Scripts/VirtualKeyboard.cs) and [*KeyActivator*](https://github.com/asweingarten/virtualKeyboard/blob/master/Virtual%20Keyboard/Assets/Scripts/KeyActivator.cs) classes.

The *KeyActivator* class handles focus events for a single key. When the user's hand collides with the key, an *OnKeyLeapFocus* event is triggered and the key is highlighted. Similarly, when the user's hand leaves the key, an *OnKeyLeapFocusLost* event is triggered and the key reverts back to its original color.

The *VirtualKeyboard* class manages the whole keyboard. It adds event handlers for the events in *KeyActivator* in order to detect the currently active key. It also handles Leap Motion's finger tap event *LeapGestures.KeyTapGestureTriggered* in order to handle typing the active character. To avoid spurious key presses, support is included for debouncing.