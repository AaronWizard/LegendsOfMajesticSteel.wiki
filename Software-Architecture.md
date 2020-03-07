# Software Architecture

*Legends of Majestic Steel* is created using the [Godot game engine](https://godotengine.org/).

## Actor elements

### Actor

A character on the map. Scenes inheriting the Actor scene represent concrete actors.
* Actors are meant to be used on a Map. Have a *map* property which is a Map.
* Actors have **Stats** to encapsulate stats such as strength or movement range.
* Actors have **BattleStats** to encapsulate their current battle and turn condition such as health and what tiles they may move to.
* Actors may have a set of **Ability** nodes representing what attacks or spells they have.
* An Actor may be given a **Controller* node, which sets the Actor's **controller** property.
* Actors have a **cell** property to determine what tile cell they are on. Along with the **tile_size** property, setting this controls the actor's pixel position.
  * When the game starts, actors are snapped to the nearest tile cell. When creating maps it's good practice to turn on grid snapping when placing actors.
* Actors have a **cell_offset** property, which positions the actor's sprite away from the position controlled by the **cell** property. The offset is in tile cell units. This allows animating the actor's sprite without modifying its cell, such as when the actor moves between cells.
  * The offset of the actor's sprite is represented by a [Position2D](https://docs.godotengine.org/en/stable/classes/class_position2d.html) pivot.
  * ***ToDo:*** Some animations modify the offset with tweens (e.g. movement between tiles) while other animations modify the sprite's position directly with animation players (e.g. the bounce when an actor moves). Need to clean this up.
* Actors have a [RemoteTransform2D](https://docs.godotengine.org/en/stable/classes/class_remotetransform2d.html), primarily for the camera.
* Actors have a **faction** property that controls what other Actors are its allies or enemies.

### Stats

Encapsulates general statistic about an Actor like its strength or maximum movement range.

### BattleStats

Encapsulates an Actor's current condition in a battle.
* Keeps track of an Actor's current movement range and what cells its Actor may enter.
* Keeps track of whether or not the Actor's turn is finished.

### Ability

***ToDo:*** Abilities are a work in progress.

Any attack or spell an Actor may do.
* **get_range** returns what cells may be potentially targeted from a given source cell.
  * The source cell may not be the Actor's current cell.
* **get_valid_targets** is the subset of **get_range** that may actually be targeted from a given source cell.
  * e.g. An attack may target any enemy Actor within two cells. ***get_range*** returns all cells that are within two cells of the current Actor while **get_valid_targets** only gets the cells that are within two cells and have enemies on them
* **get_aoe**, for area-of-effect, is all cells that an Ability impacts around a given target cell.
 * The AOE for many abilities is just the single target cell.
* **start** runs the Ability with a given target and the Actor's current cell as the source cell.

## Map elements

### Map

The map a battle takes place on. Scenes inheriting from Map are individual maps loaded by the game.
* Actors are placed in the **Ground** node.
* Maps keep track of what Actors are on it, and can determine whether a given Actor may be placed at a given cell.
* Maps are assigned a *TilePropertiesSet* PackedScene that controls tile type properties.

### TilePropertiesSet

A set of tile properties. Given a tile name, can get a TileProperties node if one exists for that tile type.

### TileProperties

The properties of a certain tile type, such as whether it blocks movement.
* ***ToDo:*** Add support for events that occur when an actor steps on cells with a certain type, such as doors or lava.

## Actor control

### Controller

Base class for controlling Actors. Controller subclass instances are meant to be assigned to inherited Actor scenes.
* Assigns itself to its parent Actor's **controller** property at runtime.
* Triggered by the method **determine_action**. When a Controller is finished it emits the **determined_action** signal with an Action object.
  * Passing null to the **determined_action** represents a wait action where the Controller is skipping its Actor's turn.
  * The **determine_action** method is passed a BattleGUI. What is done with the BattleGUI depends on the subclass. Player controllers will want to make to enable camera dragging, turn on the action buttons, and listen to the GUI's mouse events. Any modifications to the gui are meant to be cleaned up when the controller is finished with it.

### Player

The Controller subclass used by player Actors.

### AI

The Controller subclass used by AI controlled Actors.

### BreadthFirstSearch

A helper class for determining Actor movement ranges.

### Action

What an Actor does during its turn. Given to the TurnManager by an Actor's Controller.
* The **start** method runs the Action. The signal **finished** notifies when the Action is finished.
* ***ToDo:*** Controllers decide if an Action finishes its Actor's turn or not. May want to move this to the Action itself.

### Move

A subclass of Action. Makes an Actor move along a given path.
* May pass in a BattleGUI, which makes the Move cancel itself and stop the Actor's movement early when the mouse is clicked. This is used by the Player controller.

### AbilityAction

A subclass of Action. Makes an Actor use an Ability on a given target.

## Battle control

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

### MapHighlights

The overlay for highlighting tiles for movement, targeting, and area-of-effect.

### BattleGUI

Contains the GUI elements, and responds to input events.
* Responds to mouse events and reports either click events or drag events.
* Is assigned an Actor to determine what elements are visible. e.g. The actor's available abilities.
* Is given to Controllers to set what elements are visible.

### TurnManager

Controls the flow of Actor turns, activating Controllers and running Actions.

#### Turn Flow

    while the game is running
        get the next Actor
        if the Actor has a Controller
            set the BattleGUI's current Actor to this Actor
            Update the Actor's BattleStats for the turn start
            while Actor's BattleStats is not finished for the turn
                Have the Actor's Controller determine its Action
                if the Action is not null
                    run the Action
                    TODO: Null actions should set BattleStats.turn_finished to false
            set the BattleGUI's current Actor to null