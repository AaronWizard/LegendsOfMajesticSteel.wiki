## Game

The root node of a battle.
* Manages the current Map.
* Manages the MapHighlights.
* Manages the TurnManager.
* Manages the GameCamera.
* Manages the BattleGUI.

## GameCamera

A custom [Camera2D](https://docs.godotengine.org/en/stable/classes/class_camera2d.html).
* It's view is constrained within the bounds of the current map.
* It may be set to follow an Actor.
* It may be dragged manually by a given Vector2.

## MapHighlights

The overlay for highlighting tiles for movement, targeting, and area-of-effect.

## BattleGUI

Contains the GUI elements, and responds to input events.
* Responds to mouse events and reports either click events or drag events.
* Is assigned an Actor to determine what elements are visible. e.g. The actor's available abilities.
* Is given to Controllers to set what elements are visible.

## TurnManager

Controls the flow of Actor turns, activating Controllers and running Actions.