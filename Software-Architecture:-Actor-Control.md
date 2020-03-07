## Controller

Base class for controlling Actors. Controller subclass instances are meant to be assigned to inherited Actor scenes.
* Assigns itself to its parent Actor's **controller** property at runtime.
* Triggered by the method **determine_action**. When a Controller is finished it emits the **determined_action** signal with an Action object.
  * Passing null to the **determined_action** represents a wait action where the Controller is skipping its Actor's turn.
  * The **determine_action** method is passed a BattleGUI. What is done with the BattleGUI depends on the subclass. Player controllers will want to make to enable camera dragging, turn on the action buttons, and listen to the GUI's mouse events. Any modifications to the gui are meant to be cleaned up when the controller is finished with it.

## Player

The Controller subclass used by player Actors.

## AI

The Controller subclass used by AI controlled Actors.

## BreadthFirstSearch

A helper class for determining Actor movement ranges.

## Action

What an Actor does during its turn. Given to the TurnManager by an Actor's Controller.
* The **start** method runs the Action. The signal **finished** notifies when the Action is finished.
* ***ToDo:*** Controllers decide if an Action finishes its Actor's turn or not. May want to move this to the Action itself.

## Move

A subclass of Action. Makes an Actor move along a given path.
* May pass in a BattleGUI, which makes the Move cancel itself and stop the Actor's movement early when the mouse is clicked. This is used by the Player controller.

## AbilityAction

A subclass of Action. Makes an Actor use an Ability on a given target.