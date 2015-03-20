# Description #

The single-use lotus keyboard consists of eight clusters arranged in a ring, with each cluster containing four keys. The keys are color-coded and are arranged in alphabetical order. The user moves her hand over a cluster to select it, bringing the cluster to the center of the ring. The user then moves her hand over one of the keys in the selected cluster to type it. The action of typing deselects the cluster, moving it back to the ring.

# Usability #

This keyboard has the lowest typing rates due to the need to continuously select a cluster and then a key to type a single character. However, it also has the highest accuracy. In addition, it offers the best user experience.

# Usage in a Project #

For an example of how to use this keyboard in a project, please refer to [this unity file.](https://github.com/asweingarten/virtualKeyboard/blob/master/Virtual%20Keyboard/Assets/study_lotus_singleuse.unity)

# Implementation #

The single-use lotus keyboard's functionality is implemented in the [*LotusKeyboard*](https://github.com/asweingarten/virtualKeyboard/blob/master/Virtual%20Keyboard/Assets/Scripts/LotusCluster.cs), [*LotusCluster*](https://github.com/asweingarten/virtualKeyboard/blob/master/Virtual%20Keyboard/Assets/Scripts/LotusCluster.cs), [*LotusClusterBoundary*](https://github.com/asweingarten/virtualKeyboard/blob/master/Virtual%20Keyboard/Assets/Scripts/LotusClusterBoundary.cs) and [*KeyActivator*](https://github.com/asweingarten/virtualKeyboard/blob/master/Virtual%20Keyboard/Assets/Scripts/KeyActivator.cs) classes.

The *KeyActivator* class handles focus events for a single key. When the user's hand collides with the key, an *OnKeyLeapFocus* event is triggered. Similarly, when the user's hand leaves the key, an *OnKeyLeapFocusLost* event is triggered.

The *LotusClusterBoundary* class fires off a *LotusClusterSelected* event whenever the user's hand enters the cluster region.

The *LotusCluster* class manages a single cluster. It moves the cluster around based on whether the cluster has been activated. It also rearranges the keys within the cluster in horizontal and vertical directions based on the cluster's settings and activation state.

The *LotusKeyboard* class manages the whole lotus keyboard. It handles the *OnKeyLeapFocus*, *OnKeyLeapFocusLost* and *LotusClusterSelected* events. Within these event handlers, it calls methods in *LotusCluster* to activate or deactivate the current cluster. It also uses the *KeyActivator* events to determine which key was typed. Note that *LotusKeyboard* ensures that only keys in the active cluster receive *KeyActivator* events.

The look and feel of the single-use lotus keyboard is determined by the [study_lotus_singleuse scene.](https://github.com/asweingarten/virtualKeyboard/blob/master/Virtual%20Keyboard/Assets/study_lotus_singleuse.unity) The *deactivateClusterAfterKeyType* field is set to *true* in this scene in order to activate single-use mode.