# Description #

The single-use lotus keyboard consists of eight clusters arranged in a ring, with each cluster containing four keys. The keys are color-coded and are arranged in alphabetical order. The user moves her hand over a cluster to select it, bringing the cluster to the center of the ring. The user then moves her hand over one of the keys in the selected cluster to type it. The action of typing deselects the cluster, moving it back to the ring.

# Usability #

This keyboard has the lowest typing rates due to the need to continuously select a cluster and then a key to type a single character. However, it also has the highest accuracy. In addition, it offers the best user experience.

# Usage in a Project #

For an example of how to use this keyboard in a project, please refer to [this unity file.](https://github.com/asweingarten/virtualKeyboard/blob/master/Virtual%20Keyboard/Assets/study_lotus_singleuse.unity)

# Implementation #

The single-use lotus keyboard's functionality is implemented in the [*LotusKeyboard*](https://github.com/asweingarten/virtualKeyboard/blob/master/Virtual%20Keyboard/Assets/LotusKeyboard.cs), [*LotusCluster*](https://github.com/asweingarten/virtualKeyboard/blob/master/Virtual%20Keyboard/Assets/LotusCluster.cs), [*LotusClusterBoundary*](https://github.com/asweingarten/virtualKeyboard/blob/master/Virtual%20Keyboard/Assets/LotusClusterBoundary.cs) and [*KeyActivator*](https://github.com/asweingarten/virtualKeyboard/blob/master/Virtual%20Keyboard/Assets/Scripts/KeyActivator.cs) classes.