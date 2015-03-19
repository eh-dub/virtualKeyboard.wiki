# Description #

The radial menu consists of a circle that is subdivided into arcs.
Each arc signifies a menu item, with item text to match.
Each arc also has its own material which is customizable.
Adding an arc in the editor will result in a material being chosen from a pool of materials associated with the radial menu.
By default, performing a counter-clockwise circle gesture will spawn the radial menu. This gesture is configurable.

The radial menu has a hierarchical structure. Hence, certain options can have their own submenus. When such an option is selected, a new radial menu is spawned, with one of the arcs leading back to the parent menu.

## Placement ##

Since the sliding menu is a mesh object, it can be placed anywhere in the scene.
If the menu needs to be placed in front of the user at all times, it can be created as a child of the user object.

# Usage in a Project #

To use the radial menu in a project, import the [NestedRadialMenu](https://github.com/asweingarten/virtualKeyboard/blob/master/Virtual%20Keyboard/Assets/Resources/Prefabs/NestedRadialMenu.prefab) prefab into your Unity scene.

Next, create a radial menu in your scene by dragging the prefab from the project view into the scene view. The radial menu can then be configured using the Unity editor, where you can choose the menu items and menu structure. You can also configure the materials of each arc and rim to make certain options stand out. Additionally, you can right-click the inspector of the RadialMenu script to access the custom context menu methods provided.

# Implementation Details #

The main class is [RadialMenu](https://github.com/asweingarten/virtualKeyboard/blob/master/Virtual%20Keyboard/Assets/RadialMenu.cs). This class has several functions. Firstly, it keeps track of the selected arc and handles the selection and deselection events. Secondly, it keeps track of the materials used for the radial menu item backgrounds. Thirdly, it calculates the division of the radial menu into arcs within the *updateArcSectionProperties* method. Finally, it features several methods for use within the context menu in the Unity editor; these methods are marked with the *ContextMenu* attribute.

Each arc is drawn by an instance of the [ArcMeshDrawer](https://github.com/asweingarten/virtualKeyboard/blob/master/Virtual%20Keyboard/Assets/ArcMeshDrawer.cs) class. This class keeps track of various properties associated with an arc, including the label, rim material and body material. It also handles mesh creation and deletion.

Selection and deselection are handled by the [RadialMenuItemSelection](https://github.com/asweingarten/virtualKeyboard/blob/master/Virtual%20Keyboard/Assets/RadialMenuItemSelection.cs) class. If an arc experiences a collision, it is selected. When the collision state terminates due to the user moving her hand out of the arc, the arc is deselected. The *timeDelay* variable is used to avoid spurious collisions.

Support for nested radial menus is provided by the [NestedRadialSwitcher](https://github.com/asweingarten/virtualKeyboard/blob/master/Virtual%20Keyboard/Assets/NestedRadialSwitcher.cs) class. This class adds a back option to the generated radial menu and handles the display of the new nested radial menu.