The bot has an admin cog which houses some functionality for bot administrative tasks;  these tasks relate to the bot functionality itself.

# Restriction
All commands within the `/admin` group are guarded; only users who's IDs are specified in `roleRestrict_Admin` can successfully run these commands, regardless of whether the guard setting is enabled.

# Commands
The functionality of each command is documented below

## Shutdown
Running this command will trigger the bot to shutdown, with some notes:
- If any operations are currently in progress they are ended.
- If enabled, the temporary directory is cleaned.
- If enabled, the current status of continents is saved.

## Config
Will print the current configuration settings of the bot into the specified bot admin channel.

## Roles: Add
The command will add a user-assignable role to the available list of roles; and *can* create the role & channel.

There are a few ways to run the command, and as such all parameters are optional.  In the event of overlapping parameters, the existing parameters take priority (EG: using an existing role and specifying a role name will use the existing role).

### Role
Not specifying one of the below will result in a fail.

`Role` Will use an existing role.  Use if you merely want to add an existing role to the selectors, or tie an existing role to a channel.

`role_name` will create a new role using the provided name.

### Channel
If a channel isn't specified, channel overwrites must be done manually.

`Channel` Use if you want to tie the role to an existing channel.

`chan_name` will create a new channel using the provided name.


### Is other game
Parameter that determines which role selector menu the new entry is added into.

Default: True  - Any use of the command without changing this to false will add the role to the `other games` selectors.

### Optionals (emoji/description)
The below are optional fields that show up within the selector drop-downs if specified.

`emoji` - Use to specify the emoji string.  (Dev note: may be altered to be an emoji selector)

`description` - use to provide a description for the role.  (note: 100 char limit).