# Description #

The finger count lotus keyboard consists of eight clusters arranged in a ring, with each cluster containing four keys. The keys are color-coded and are arranged in alphabetical order. The user extends her fingers to signal the position of the key that she desires. If two fingers are extended, then the second key in each cluster is highlighted. The user then moves her hand over the desired cluster to type the key.

# Usage in a Project #

For an example of how to use this keyboard in a project, please refer to [this unity file.]()

# Implementation #

The finger count lotus keyboard's functionality is implemented in the [*LotusFingerCountKeyboard*](https://github.com/asweingarten/virtualKeyboard/blob/master/Virtual%20Keyboard/Assets/Scripts/LotusFingerCountKeyboard.cs), [*LeapCursor*](https://github.com/asweingarten/virtualKeyboard/blob/master/Virtual%20Keyboard/Assets/Scripts/LeapCursor.cs), [*FingerCountColorSwitcher*](https://github.com/asweingarten/virtualKeyboard/blob/master/Virtual%20Keyboard/Assets/Scripts/FingerCountColorSwitcher.cs), [*LotusFingerCountCluster*](https://github.com/asweingarten/virtualKeyboard/blob/master/Virtual%20Keyboard/Assets/Scripts/LotusFingerCountCluster.cs), [*LotusClusterFingerCountBoundary*](https://github.com/asweingarten/virtualKeyboard/blob/master/Virtual%20Keyboard/Assets/Scripts/LotusClusterFingerCountBoundary.cs) and [*KeyActivator*](https://github.com/asweingarten/virtualKeyboard/blob/master/Virtual%20Keyboard/Assets/Scripts/KeyActivator.cs) classes.

The *LotusClusterFingerCountBoundary* class fires off a *LotusClusterSelected* event whenever the user's hand enters the cluster region.

The *LotusClusterFingerCount* class manages a single cluster. In the Unity editor, the cluster has a set of four *KeyActivator* scripts attached to it that are each set to a different key. The *getActiveKey* method iterates through these *KeyActivator* scripts to determine the currently selected key in the cluster.

The *LeapCursor* class is used to count the number of fingers the user has extended. Once the number of fingers extended has changed, an *OnFingerCountChanged* event is triggered.

The *FingerCountColorSwitcher* class handles the *OnFingerCountChanged* event, highlighting the selected key in each cluster and setting its *isActive* status to *true*.

The *LotusFingerCountKeyboard* class manages the whole lotus keyboard. It handles the *LotusClusterSelected* event by typing the selected cluster's activated key.

The look and feel of the finger count lotus keyboard is determined by the [study_lotus_finger_count scene.](https://github.com/asweingarten/virtualKeyboard/blob/master/Virtual%20Keyboard/Assets/study_lotus_finger_count.unity)