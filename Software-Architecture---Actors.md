# Software Architecture - Actors

## Actor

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

## Stats

Encapsulates general statistic about an Actor like its strength or maximum movement range.

## BattleStats

Encapsulates an Actor's current condition in a battle.
* Keeps track of an Actor's current movement range and what cells its Actor may enter.
* Keeps track of whether or not the Actor's turn is finished.

## Ability

***ToDo:*** Abilities are a work in progress.

Any attack or spell an Actor may do.
* **get_range** returns what cells may be potentially targeted from a given source cell.
  * The source cell may not be the Actor's current cell.
* **get_valid_targets** is the subset of **get_range** that may actually be targeted from a given source cell.
  * e.g. An attack may target any enemy Actor within two cells. ***get_range*** returns all cells that are within two cells of the current Actor while **get_valid_targets** only gets the cells that are within two cells and have enemies on them
* **get_aoe**, for area-of-effect, is all cells that an Ability impacts around a given target cell.
 * The AOE for many abilities is just the single target cell.
* **start** runs the Ability with a given target and the Actor's current cell as the source cell.