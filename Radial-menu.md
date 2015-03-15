# Description #

The radial menu consists of a circle that is subdivided into arcs.
Each arc signifies a menu item, with item text to match.
Each arc also has its own material which is customizable.
Adding an arc in the editor will result in a material being chosen from a pool of materials associated with the radial menu.
By default, performing a counter-clockwise circle gesture will spawn the radial menu. This gesture is configurable.

## Placement ##

Since the sliding menu is a mesh object, it can be placed anywhere in the scene.
If the menu needs to be placed in front of the user at all times, it can be created as a child of the user object.

# Usage in a Project #

# Implementation Details #

The main class is [RadialMenu](https://github.com/asweingarten/virtualKeyboard/blob/master/Virtual%20Keyboard/Assets/RadialMenu.cs). This class has several functions. Firstly, it keeps track of the selected arc and handles the selection and deselection events. Secondly, it keeps track of the materials used for the radial menu item backgrounds. Thirdly, it calculates the division of the radial menu into arcs within the *updateArcSectionProperties* method. Finally, it features several methods for use within the context menu in the Unity editor; these methods are marked with the *ContextMenu* attribute.

Selection and deselection are handled by the [RadialMenuItemSelection](https://github.com/asweingarten/virtualKeyboard/blob/master/Virtual%20Keyboard/Assets/RadialMenuItemSelection.cs) class. If an arc experiences a collision, it is selected. When the collision state terminates due to the user moving her hand out of the arc, the arc is deselected. The *timeDelay* variable is used to avoid spurious collisions.