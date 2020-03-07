*Legends of Majestic Steel* is created using the [Godot game engine](https://godotengine.org/).

* [Actors](https://github.com/AaronWizard/LegendsOfMajesticSteel/wiki/Software-Architecture:-Actors)
* [Maps](https://github.com/AaronWizard/LegendsOfMajesticSteel/wiki/Software-Architecture:-Maps)
* [Actor Control](https://github.com/AaronWizard/LegendsOfMajesticSteel/wiki/Software-Architecture:-Actor-Control)
* [Battle Control](https://github.com/AaronWizard/LegendsOfMajesticSteel/wiki/Software-Architecture:-Battle-Control)

## Turn Flow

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