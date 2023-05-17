# ABOUT
(Ops Editor 2: In main branch)

The Ops Editor is the tool used to create and edit operations/events, including both live and defaults.

![](https://cdn.discordapp.com/attachments/1049646253144809502/1083799657576149092/image.png)

### Differences:
1. Info/Preview:  A micro preview embed displays the current configuration, removing the need to click into each modal to see the setup.
1. Toggles: The options toggle buttons now provide better user feedback as to the status of the option.
1. Actions dropdown: Old action buttons swapped out for a single dropdown, enabling the user to perform multiple tasks when done.
1. Add Ops command can take optional timezone 

## Live Vs Default
### Live Ops
Live Ops are operations/events which are currently live, and are able to take participant signups.

A live op may not always have a default!

### Default Ops
Default Ops are operations that have been configured in the editor and saved as a default.  

Their purpose is to create blank, sign-up ready events;  typically intended for repeatable events.

# HOW TO USE
Commands for the editor are prefixed with `/operations`.

## Opening the Editor
Opening the editor is done via two commands, depending on your intended purpose:
1. `/operations add`
1. `/operations edit`

### Operations Add
Use this command to:
* Add new events using defaults.
* Open the editor to create a new custom/default event.

#### Timezones
All timezones are internally stored as UTC.

By default, this command also uses UTC.  You can specify a local time by using the `timezone` option and the result will be converted to UTC.  

Be aware that not all country codes will work.  Testing has yielded best results from using the Timezone Identifier (Example: `Etc/GMT+1`).

See this [wikipedia page](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones) for a comprehensive list of possible inputs.



### Operations Edit
Use this command to:
Open the editor to edit an existing *live* event (or create a default from the live event).

## Making Changes
There are two rows of buttons to configure the operation.  

The first row are edits, which open modals that you then input/edit data.  More information below.

The second row are toggles, which are a convenient way to set the options (as apposed to the legacy option of setting these via a string).

### Edit Date:
- Year
- Month
- Day
- Hour
- Minute

### Edit Info:
- Ops Name (also used for the saved file name)
- Description
- Details (an optional field, displayed below description)
- Managing User (Name of the user who should be 'managing' the event.  They're also pinged by other elements)

### Edit Roles:
Besides Pingables & Players, each field **MUST** have the same number of rows.
- Pingables (Roles that should be pinged for notifications about this event, including the signup post)
- Emoji (The emoji to use for each role.  `-` represents a blank emoji. For preset emojis, use `ICON_XXX`: see emoji library for all entries).
- Role Name
- Max Positions (Negative number for unlimited, 0 to disable, 1+ for limited spots)
- Players: Uneditable field and for display purposes only.


### Edit Channels:
- Signup Channel (Name of the channel the signup message is sent to).  Leaving blank will default to using the event name.
- Voice Channels (A list of custom voice channels for the event.  Leaving this blank will use the bot specified defaults)
- Commands (Legacy method of setting options)


## Applying Changes
When you're done editing the Operation, select the desired actions from the dropdown.  Depending on how the editor was opened, not all options will be shown.  

A maximum of 3 options may be selected.

**CAUTION NOTICE**
Opening and clicking off the drop-down selector prompts the callback. This is a discord implementation.

1. Save Default - Saves the current configuration to a default.  If an existing default exists using the same event name, it is overwritten.
1. Delete Default - Deletes any existing default using the current event name.
1. New Live Event - Sends a live event using the current configuration.
1. Save Live - Updates the live event using the current configuration.
1. Delete Live - Deletes the live event in its entirety (signup message and saved data).
1. **Close Editor** - Closes the editor.  If editing a live event, the signup will NOT re-open unless this option is chosen.


# HELP!
## Sign up still showing as editing but editor closed
This Occurs if you dismiss the editor, rather than close it via the Actions dropdown.
The "Close Editor" option explicitly sets the event status and prompts the operations manager to update the message.

# Other

## Emoji Library
When editing roles, rather than having to manually input common emoji, the bot has an emoji library allowing you to use aliases.
Example, using `ICON_LA` for a role icon, on submission the bot will replace `ICON_LA` for `<:Icon_Light_Assault:795726936759468093>`

```
	# Infantry Classes
	ICON_LA  = "<:Icon_Light_Assault:795726936759468093>"
	ICON_HA  = "<:Icon_Heavy_Assault:795726910344003605>"
	ICON_ENG = "<:Icon_Engineer:795726888763916349>"
	ICON_MED = "<:Icon_Combat_Medic:795726867960692806>"
	ICON_INF = "<:Icon_Infiltrator:795726922264215612>"
	ICON_MAX = "<:Icon_MAX:795726948365631559>"
	# Ground Vehicles
	ICON_ANT  = "<:Icon_ANT:795727784239824896>"
	ICON_MBT  = "<:Icon_Vanguard:795727955896565781>"
	ICON_TANK = "<:Icon_Lightning:795727852875677776>"
	ICON_HAR  = "<:Icon_Harasser:795727814220840970>"
	ICON_SUN  = "<:Icon_Sunderer:795727911549272104>"
	# Air Vehicles
	ICON_VAL = "<:Icon_Valkyrie:795727937735098388>"
	ICON_GAL = "<:Icon_Galaxy:795727799591239760>"
	ICON_LIB = "<:Icon_Liberator:795727831605837874>"
	ICON_REA = "<:Icon_Reaver:795727893342846986>"
	ICON_DER = "<:Icon_Dervish:861303237062950942>"
	ICON_BAS = "<:Icon_Bastion:861304226957361162>"
	# OTHER
	ICON_GUNNER = "<:Icon_Infiltrator:795726922264215612>"
```

### Adding new entries
Open: `botData/utilityData.py` and make any changes to `EmojiLibrary` starting on line 6.
