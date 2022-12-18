The bot makes use of some variables called `roleRestrict_level_#`.

These are here for the convenience of editing bot permissions quickly and easily!  
While command permissions should still be set within discord, these roleRestrict variables, and the bot setting `forceRoleRestrictions` will mean if a user somehow gains access to a role they're not intended to, they'll simply get a message.

# Editing Who's in What level
1. Go to `botData/settings.py`
1. Head to `BotSettings`.
1. There are `4` variables, named `roleRestrict_level_#` where # is a number from 0 (highest) to 3 (lowest)
1. Simply add/remove role names or IDs (you can use either simultaneously) to these variables to suit your needs.

# Editing Who can use What command
Ideally, this should be configured through discord itself.  Only those with administrative privileges and the `Manage integrations` permission can edit the role permissions.
For redundancy sake, the bot has these programmed in as guard blocks at the start of each command.
1. Find the command you wish to alter.
1. Find the line containing `CommandRestrictionLevels.level#.value` and change the number to your new desired result.

# CommandRestrictionLevel Enum
The `CommandRestrictionLevel` convenience enum combines the previous level.  Using level 3 means you're including level 2, 1 and 0.

The bot will always use this enum over using the raw values from botSettings.

This enum is also used in other places within the bot other than commands, primarily for creating channel overwrites.