# Custom Commands

This page will track all the custom commands that currently exist in this repository. 

## How to Use Custom Commands
1. Go to chat box in the OSFR game
2. Enter the correct prefix and the correct arguments. The correct prefixes and arguments will be listed in the below sections. All commands should also have a `help` argument to reference as well.
3. Submit the command like you would send a chat message.

## Moderation Commands
**Prefix: `!admin`**

Admins and moderators can use the following:

* Command list: `!admin help`
* Ban Player: `!admin ban [player] [minutes]`
    * `player`: Name of the player
    * `minutes`: (Optional) Number of minutes to ban player. Default will be permanent ban.

* Mute Player: `!admin mute [player] [minutes]`
    * `player`: Name of the player
    * `minutes`: Number of minutes to mute player. This is required. You cannot permanently mute someone.

* Unban player: `!admin unban [player]`
    * `player`: Name of the player

* Unmute player: `!admin unmute [player]`
    * `player`: Name of the player

### ADMINISTRATOR COMMANDS ONLY
* Promote To Moderator: `!admin promote [player]`
    * `player`: Name of the player

* Demote From Moderator: `!admin demote [player]`
    * `player`: Name of the player

### Examples
* `!admin ban Kacey Mistclown 5` -> Banning user with character name Kacey Mistclown for 5 minutes
* `!admin ban Kacey Mistclown` -> Banning user with character name Kacey Mistclown permanently
* `!admin unban Kacey Mistclown` -> Unbanning user with character name Kacey Mistclown
* `!admin mute Kacey Mistclown 5` -> Muting user with character name Kacey Mistclown for 5 minutes
* `!admin unmute Kacey Mistclown` -> Unmuting user with character name Kacey Mistclown
* `!admin promote Kacey Mistclown` -> Promoting user with character name Kacey Mistclown to moderator
* `!admin demote Kacey Mistclown` -> Demoting user with character name Kacey Mistclown from moderator to player

### Additional Notes
There current admin tiers are Player -> Moderator -> Administrator. Players do not have access to admin commands. Moderators cannot perform admin commands on Administrators of the server. Moderators also cannot promote/demote administrators and other mods. Administrators, however, can perform admin commands on moderators.
