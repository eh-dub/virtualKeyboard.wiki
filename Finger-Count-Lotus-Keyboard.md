# Description #

The finger count lotus keyboard consists of eight clusters arranged in a ring, with each cluster containing four keys. The keys are color-coded and are arranged in alphabetical order. The user extends her fingers to signal the position of the key that she desires. If two fingers are extended, then the second key in each cluster is highlighted. The user then moves her hand over the desired cluster to type the key.

# Usage in a Project #

For an example of how to use this keyboard in a project, please refer to [this unity file.]()

# Implementation #

The finger count lotus keyboard's functionality is implemented in the [*LotusFingerCountKeyboard*](https://github.com/asweingarten/virtualKeyboard/blob/master/Virtual%20Keyboard/Assets/Scripts/LotusFingerCountKeyboard.cs), [*LotusFingerCountCluster*](https://github.com/asweingarten/virtualKeyboard/blob/master/Virtual%20Keyboard/Assets/Scripts/LotusFingerCountCluster.cs), [*LotusClusterFingerCountBoundary*](https://github.com/asweingarten/virtualKeyboard/blob/master/Virtual%20Keyboard/Assets/Scripts/LotusClusterFingerCountBoundary.cs) and [*KeyActivator*](https://github.com/asweingarten/virtualKeyboard/blob/master/Virtual%20Keyboard/Assets/Scripts/KeyActivator.cs) classes.

The *KeyActivator* class handles focus events for a single key. When the user's hand collides with the key, an *OnKeyLeapFocus* event is triggered. Similarly, when the user's hand leaves the key, an *OnKeyLeapFocusLost* event is triggered.

The *LotusClusterBoundary* class fires off a *LotusClusterSelected* event whenever the user's hand enters the cluster region.

The *LotusCluster* class manages a single cluster. It moves the cluster around based on whether the cluster has been activated. It also rearranges the keys within the cluster in horizontal and vertical directions based on the cluster's settings and activation state.

The *LotusKeyboard* class manages the whole lotus keyboard. It handles the *OnKeyLeapFocus*, *OnKeyLeapFocusLost* and *LotusClusterSelected* events. Within these event handlers, it calls methods in *LotusCluster* to activate or deactivate the current cluster. It also uses the *KeyActivator* events to determine which key was typed. Note that *LotusKeyboard* ensures that only keys in the active cluster receive *KeyActivator* events.

The look and feel of the single-use lotus keyboard is determined by the [study_lotus_singleuse scene.](https://github.com/asweingarten/virtualKeyboard/blob/master/Virtual%20Keyboard/Assets/study_lotus_singleuse.unity) The *deactivateClusterAfterKeyType* field is set to *true* in this scene in order to activate single-use mode.