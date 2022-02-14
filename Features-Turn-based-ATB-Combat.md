Traditionally in Final Fantasy games, ATB gauge continues to fill up if the player hasn't selected any of the teams even if you set **waiting** mode. Thus, a player can wait for the move of the enemy or another character.

The options in this section allow you to override this behavior and wait for a command to be selected. 

# Notes

1. The feature make sense for games with an ATB system: FF4-6
2. The feature only works if the ATB **waiting** mode is selected in the game settings.
3. For better experience, it's recommended to select the maximum **battle speed** in the game settings. 

## Configuration

Some options are **turned off by default**. To change them you need to edit the [[configuration file|Features/Configuration]].

```
[Battle.ATB]

## Changes waiting mode to turn-based mode. ATB will not increase while the command window is open.
# Setting type: Boolean
# Default value: false
TurnBased = false

## Allows the ATB increase until the next character's turn.
# Setting type: HotkeyGroup
# Default value: F
# Acceptable keys: Ctrl+Alt+Shift+Key: https://docs.unity3d.com/ScriptReference/KeyCode.html
# Acceptable actions: Ctrl+Alt+[Action]+[Action]: [None], [Enter], [Cancel], [Shortcut], [Menu], [Up], [Down], [Left], [Right], [SwitchLeft], [SwitchRight], [PageUp], [PageDown], [Start]
NextTurnKey = F

```