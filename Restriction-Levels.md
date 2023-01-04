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
1. Find the line containing `CommandRestrictionLevels.level#` and change the number to your new desired result.

# CommandRestrictionLevel Enum
The `CommandRestrictionLevel` convenience enum combines the previous level.  Using level 3 means you're including level 2, 1 and 0.

The bot will always use this enum over using the raw values from botSettings.

This enum is also used in other places within the bot other than commands, primarily for creating channel overwrites.

***

# Commands & Restriction Level
Each command has a restriction level, and where appropriate, ui buttons have this implemented as well.

## Used

Shown as `level_x | /app_command (or file.py: class)`

```
level_1 | newUser.py: btn_reject, btn_ban, btn_assignRole

level_3 | /user-roles (add/remove) 

level_1 | /operations (add/edit)

level_2 | /open-commander

level_3 | /user-library about

level_1 | /userlib_admin edit_user
```

# Channel Perms
Overwrites are setup to behave similarly to the Enum (RE: using level_3 includes previous levels), which means using a `level_0` perm overwrite on a channel only allows those whose role is in `roleRestrict_level_0` to see/read/write/connect to the channel.

## Used:
Shown as `level_x | Where`
```
level_3 | commander.py - Operation Category
level_2 | commander.py - Commander channel (commander has no restrictions in place.  Only those who can see it are able to use it).
level_3 (read) | commander.py - Notification Channel
```