Pixel Remaster uses the same engine for games from FF1 to FF6, which allows us to use the features of one game during another.

# Switching between ATB and Command systems

FF1-3 use the Command Battle System, in which the turn order is determined based on the initiative of characters, the player characters and enemies move without delay. Each turn, the player assigns commands to all characters. 

FF2-6 use the Active Time Battle System (ATB) in with each character has a waiting bar. When it reaches the end, the character can make an action. Enemies always take a turn the moment their waiting bar fills up. The player can immediately choose an action or wait for another character or enemy to move.

Now you can switch between these combat systems. 

## Known Issues

Since some abilities are designed for a specific combat system, they may not work or work incorrectly in another. Changing the combat system can also affect the balance of the game, making some battles too easy or, on the contrary, too difficult. Known issues can be found [here](https://github.com/Albeoris/Memoria.FFPR/issues/19). 

## Configuration

All changes are **turned off by default**. To change them you need to edit the [[configuration file|Features/Configuration]].

```
[Battle.System]

## Allows to override the combat system using the settings below. Some combat mechanics may have changed.
# Setting type: Boolean
# Default value: false
ChangeBattleType = false

## Overrides the combat system if ChangeBattleType is true.
# Setting type: BattleType
# Default value: Command
# Acceptable values: ATB, Command
BattleType = Command
```