# Description #

The multiple-use lotus keyboard consists of eight clusters arranged in a ring, with each cluster containing four keys. The keys are color-coded and are arranged such that commonly used keys are placed together. The user moves her hand over a cluster to select it, bringing the cluster to the center of the ring. The user then moves her hand over one of the keys in the selected cluster to type it. The selected cluster remains in the center of the ring until the user selects another cluster.

# Usability #

This keyboard offers marginally higher typing rates than the single-use lotus keyboard as the user can follow up a key press with another key from the same cluster. It also features extremely high accuracy, although not as high as the single-use lotus keyboard. As with the single-use lotus keyboard, this keyboard offers an excellent user experience.

# Usage in a Project #

For an example of how to use this keyboard in a project, please refer to [this unity file.](https://github.com/asweingarten/virtualKeyboard/blob/master/Virtual%20Keyboard/Assets/study_lotus_2.0.unity)

# Implementation #

The multiple-use lotus keyboard's functionality is implemented in the [*LotusKeyboard*](https://github.com/asweingarten/virtualKeyboard/blob/master/Virtual%20Keyboard/Assets/Scripts/LotusKeyboard.cs), [*LotusCluster*](https://github.com/asweingarten/virtualKeyboard/blob/master/Virtual%20Keyboard/Assets/Scripts/LotusCluster.cs), [*LotusClusterBoundary*](https://github.com/asweingarten/virtualKeyboard/blob/master/Virtual%20Keyboard/Assets/Scripts/LotusClusterBoundary.cs) and [*KeyActivator*](https://github.com/asweingarten/virtualKeyboard/blob/master/Virtual%20Keyboard/Assets/Scripts/KeyActivator.cs) classes.

The *KeyActivator* class handles focus events for a single key. When the user's hand collides with the key, an *OnKeyLeapFocus* event is triggered. Similarly, when the user's hand leaves the key, an *OnKeyLeapFocusLost* event is triggered.

The *LotusClusterBoundary* class fires off a *LotusClusterSelected* event whenever the user's hand enters the cluster region.

The *LotusCluster* class manages a single cluster. It moves the cluster around based on whether the cluster has been activated. It also rearranges the keys within the cluster in horizontal and vertical directions based on the cluster's settings and activation state.

The *LotusKeyboard* class manages the whole lotus keyboard. It handles the *OnKeyLeapFocus*, *OnKeyLeapFocusLost* and *LotusClusterSelected* events. Within these event handlers, it calls methods in *LotusCluster* to activate or deactivate the current cluster. It also uses the *KeyActivator* events to determine which key was typed. Note that *LotusKeyboard* ensures that only keys in the active cluster receive *KeyActivator* events.

The look and feel of the multiple-use lotus keyboard is determined by the [study_lotus_2.0 scene.](https://github.com/asweingarten/virtualKeyboard/blob/master/Virtual%20Keyboard/Assets/study_lotus_2.0.unity) The *deactivateClusterAfterKeyType* field is set to *false* in this scene in order to activate multiple-use mode.