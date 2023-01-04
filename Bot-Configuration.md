Open `botData/settings.py` to edit the bot settings.

Most general bot settings and their functionality are commented; the settings are split into multiple classes which can act as headers.

# PRESETUP
Things to set up on discord and in the settings prior to launching the bot:

### `BotSettings`
* `adminChannel` - The channel (ID) which admin related features are directed to. The bot does not make this channel, it only gets it.  Setup this channel to only be viewed by people you want to have access to these features.
* `fallbackVoiceChat` - The channel (ID) users are moved to if other specified move channels are not found.

***

### `NewUsers`
* `GateChannelID` - The channel (ID) new user join messages are sent to; this should be the "gate" channel- users do not need talk permissions.
* `generalChannelID` - The channel (ID) where the welcome messages are sent to.
* `RuleMsgID` - The ID of the RULES message.  The bot uses this to copy the rules.
* `ruleChnID` - The channel ID the rules message is in; the bot uses this to get the rule message.
* `recruitRole` - The ID of the "recruit" role; used to assign recruit status to user library (if enabled)
* `promotionRoleID` - The ID of the role recruit users are "promoted" to.
* `autoAssignRoles` - List of role IDs that are always added to new users on acceptance.

***


### `Commander`
* `autoMoveBackChannelID` - The channel (ID) users are moved to after an event is closed.
* `soberFeedbackID` - The ID of the FORUM soberdogs debrief is sent to.

***


### `Roles`
* Ensure all the values match existing role IDs.

***


# DEV VALUE
Some settings will have duplicate entries. 
Each one will have `DEV` or `LIVE` in a comment.  Make sure that the appropriate value is used depending on the environment.

# "Categories"
- `BotSettings`: General bot behaviour and channels.
- `Directories`: Directory settings used by the bot, and lock file settings.
- `SignUps`: Signup related settings used by the bot, these are **NOT** Op defaults!
- `Messages`: Displayed messages sent to end users, held in one place for convenient editing.
- `Roles`: Contains Role Selectors that are used throughout the bot.
- `CommandRestrictionLevels(Enum)`: An Enumerator that conveniently cascades restriction levels, generally to be left alone.


# Role Restrict Levels

These split discord roles into levels, while primarily for limiting command usage, they are also used to set role permissions to channels.
	
The code checks if role name or id matches, so you have the option to use both, EG:

`roleRestrict_level_1 = ["RoleName", "0123", "987654", "AnotherRole"]`

## Levels explained:
* `Level 0` - Most major commands and admin related functionality.
* `Level 1` - Allowed Most Operation related commands
* `Level 2` - Allowed most sub-Operation related commands (EG: they can see/use Op Commanders during running events)
* `Level 3` - Allowed user only commands; this is the "general" member level.

For ease of use, use the Enum `BotSettings.CommandRestrictionLevels.level_x.value` instead of these values directly; as the enum cascades the levels.

# Op Commander
The Operation Commander has two sets of settings.
* Global behavioural settings are still found in `botData.settings`.
* `DefaultChannels` : settings pertaining to default channel names are in `botData.operations`