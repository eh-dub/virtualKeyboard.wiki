# Description #

Conecptually, the directional pad consists of four keys (W, A, S and D) that can be used to move the user around the virtual environment.
To use this controller, the user holds her hand out with the palm facing the floor. She then rotates her hand forward and backward to move in that direction. Similarly, she rotates her hand to either side to move left or right.

# Usage in a Project #

# Implementation Details #

The main class used for the directional pad is the [DpadController](https://github.com/asweingarten/virtualKeyboard/blob/master/Virtual%20Keyboard/Assets/Scripts/DpadController.cs). This class contains two events: *OnLeapRotateOn* and *OnLeapRotateOff*. When the user's hand is first detected, the hand's angle is stored. From that point on, hand rotations are calculated with respect to this initial reference frame. Based on the angle, the events are fired for each direction. These events are then handled by instances of the [DpadKey](https://github.com/asweingarten/virtualKeyboard/blob/master/Virtual%20Keyboard/Assets/Scripts/DpadKey.cs) class. To keep track of movements, each direction is assigned a key (W, A, S or D).