## Maps

The map a battle takes place on. Scenes inheriting from Map are individual maps loaded by the game.
* Actors are placed in the **Ground** node.
* Maps keep track of what Actors are on it, and can determine whether a given Actor may be placed at a given cell.
* Maps are assigned a *TilePropertiesSet* PackedScene that controls tile type properties.

## TilePropertiesSet

A set of tile properties. Given a tile name, can get a TileProperties node if one exists for that tile type.

## TileProperties

The properties of a certain tile type, such as whether it blocks movement.
* ***ToDo:*** Add support for events that occur when an actor steps on cells with a certain type, such as doors or lava.