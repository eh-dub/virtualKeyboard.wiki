# Description #

The sliding menu features two sections: a category section and an item section.
By default, performing a counter-clockwise circle gesture will spawn the sliding menu. This gesture is configurable.

## Category section ##

The category section is positioned at the top of the menu, and features three components: a left arrow, the category name, and a right arrow.
Tapping an arrow button with a finger will result in the category changing.
Holding an arrow button down will result in the category continuously changing.
Since each item list is associated with a category, the item list will also change along with the category name.

## Item section ##

The item section is positioned below the category section and also features three components: an up arrow, an item list and a down arrow.
There is a selected item region in the middle of the list.
Tapping this item will fire the selection event associated with it and close the menu.
Tapping an arrow button with a finger will result in the item list scrolling up and down.
Holding an arrow button down will result in the selected item continuously changing.

## Placement ##

Since the sliding menu is a mesh object, it can be placed anywhere in the scene.
If the menu needs to be placed in front of the user at all times, it can be created as a child of the user object.

# Usage in a Project #

To use the sliding list in a project, import the [SlidingList_2.0](https://github.com/asweingarten/virtualKeyboard/blob/master/Virtual%20Keyboard/Assets/Resources/Prefabs/SlidingList_2.0.prefab) prefab into your Unity scene.

Next, create a sliding list in your scene by dragging the prefab from the project view into the scene view. The sliding list can then be configured using the Unity editor, where you can choose what categories and list items the sliding list will contain. Additionally, you can right-click the inspector of the ListManager script to access the custom context menu methods provided.

# Implementation Details #

The main class behind the sliding list's functionality is [SlidingList](https://github.com/asweingarten/virtualKeyboard/blob/master/Virtual%20Keyboard/Assets/Scripts/SlidingList.cs). This class handles each event associated with the sliding list control, such as changing categories or changing selected items.

To detect each event, the [SlidingListCollisionInteractionManager](https://github.com/asweingarten/virtualKeyboard/blob/master/Virtual%20Keyboard/Assets/Scripts/SlidingListCollisionInteractionManager.cs) class detects when each component of the sliding list encounters a collision. To avoid spurious collision detection, a *repeatedInteractionDelay* variable is used to filter collisions.

Collision is detected using the [SlidingListInteractionOnCollision](https://github.com/asweingarten/virtualKeyboard/blob/master/Virtual%20Keyboard/Assets/Scripts/SlidingListInteractionOnCollision.cs) class, which passes in the selected *GameObject* instance as a parameter to the *OnSelect* handler.

If a Leap Motion sensor is not available, the [SlidingListKeyboardInteractionManager](https://github.com/asweingarten/virtualKeyboard/blob/master/Virtual%20Keyboard/Assets/Scripts/SlidingListKeyboardInteractionManager.cs) class can be used to trigger each event. Simply add this script to the *SlidingList* instance using the Unity editor and map each key to a trigger.

The [CategoryManager](https://github.com/asweingarten/virtualKeyboard/blob/master/Virtual%20Keyboard/Assets/Scripts/CategoryManager.cs) class is used to populate and manage the categories. Each category consists of a [CategoryListItem](https://github.com/asweingarten/virtualKeyboard/blob/master/Virtual%20Keyboard/Assets/Scripts/CategoryListItem.cs) class.

The [ListManager](https://github.com/asweingarten/virtualKeyboard/blob/master/Virtual%20Keyboard/Assets/Scripts/ListManager.cs) class is used to populate and manage the items in each category. It also features some methods accessible from the context menu, which make adding list items and calculating item positions easier. These context menu methods are marked with the *ContextMenu* attribute.