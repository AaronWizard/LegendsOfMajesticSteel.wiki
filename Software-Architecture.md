# Software Architecture

*Legends of Majestic Steel* is created using the [Godot game engine](https://godotengine.org/).

## Battle elements

### Actor

A character on the map. Scenes inheriting the Actor scene represent concrete actors.
* Actors are meant to be used on a Map. Have a *map* property which is a Map.
* Actors have **Stats** to encapsulate stats such as strength or movement range.
* Actors have **BattleStats** to encapsulate their current battle and turn condition such as health and what tiles they may move to.
* Actors have a **cell** property to determine what tile cell they are on. Along with the **tile_size** property, setting this controls the actor's pixel position.
  * When the game starts, actors are snapped to the nearest tile cell. When creating maps it's good practice to turn on grid snapping when placing actors.
* Actors have a **cell_offset** property, which positions the actor's sprite away from the position controlled by the **cell** property. The offset is in tile cell units. This allows animating the actor's sprite without modifying its cell, such as when the actor moves between cells.
  * The offset of the actor's sprite is represented by a [Position2D](https://docs.godotengine.org/en/stable/classes/class_position2d.html) pivot.
  * ***ToDo:*** Some animations modify the offset with tweens (e.g. movement between tiles) while other animations modify the sprite's position directly with animation players (e.g. the bounce when an actor moves). Need to clean this up.
* Actors have a [RemoteTransform2D](https://docs.godotengine.org/en/stable/classes/class_remotetransform2d.html), primarily for the camera.

## Core game elements

### Game

The root node of a battle.
* Manages the current Map.
* Manages the MapHighlights.
* Manages the TurnManager.
* Manages the GameCamera.
* Manages the BattleGUI.

### GameCamera

A custom [Camera2D](https://docs.godotengine.org/en/stable/classes/class_camera2d.html).
* It's view is constrained within the bounds of the current map.
* It may be set to follow an Actor.
* It may be dragged manually by a given Vector2.

### BattleGUI

Contains the GUI elements, and responds to input events.
* Responds to mouse events and reports either click events or drag events.
* Is assigned an Actor to determine what elements are visible. e.g. The actor's available abilities.
* Is given to Controllers to set what elements are visible.