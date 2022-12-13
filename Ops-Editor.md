# Ops Editor
A Multifunctional Editor allowing you to create, edit and delete both default and live operations!

# Posting an Operation
1. First start by using the `/operations add` command.
1. The command takes multiple arguments, the first being the `default` to use.  Choose the default Op!
1. If you wish to make some changes before posting, set `edit` to `True` (see below for more information on how to edit).
1. Use the date and time related arguments to specify the date/time.
1. If you wish, use the optional arguments.
1. Send!  Your operation has been sent into the wild!

# Making a new Default Operation
1. First start by using the `/operations add` command.
1. Ensure `Edit: TRUE` to bring up the Ops Editor (If `Custom`or an invalid existing default is specified, this is always true.)
1. Once you've filled out the remaining fields, send the command.
1. The bot will send you a message (the Ops Editor) with buttons to edit various aspects of an Operations data (see below for individual elements), and control buttons.
1. When ready, press `Apply/Send` to send your new operation into the wild!
1. If you have made an error, **DO NOT** hit `Apply/Send` again, instead use Edit, documented below.
1. If you would like to save this Ops as a default, to be used again without needing to edit it, click `New Default`: It will now show up in the list when you use `/operations add`!

# Editing an Existing Operation
1. First start by using the `/operations edit` command.
1. The command will give you a list of currently active commands to edit. Choose one.
1. Send the command.  The bot will then send you the Ops Editor (see below for individual elements).

## Edit Date/Time:
Opens a view allowing you to edit the date/time.
Please ensure you enter a valid date and time.

## Edit Ops Info:
Opens a view allowing you to edit information about the Ops:
* Ops name (which is also used for the defaults name if saved as default).
* Description: A small, base description shown at the top of the signup.
* *Details:* An additional, longer description where you can post additional information that may not relate to this event normally.
* *Managing User:* The user who is responsible for this Op.

## Edit Roles
Opens a view allowing you to edit role data.  **NOTE: One line per element for each field.**

* Emoji: Use `""`, `-`, to denote a blank emoji.
To make it easier to use, the bot has an Emoji Library allowing you to use shorthand names which will be converted afterwards.
* Role Name:  The name of the role(s)
* Max Positions: If a value of `0` or less is specified, no limit is applied.
* Players: Currently just for display purposes.  Displays the user IDs of all signed up users.

### EMOJI LIBRARY:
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

## Edit Channels
Opens an view allowing you to edit the channels related to this operation.
* Signup Channel: The name of the channel this Ops signup is posted to. If blank, the operations name is used instead.
* Voice Channels: The name(s) of voice channels to be created for this Op. If blank, the default is used instead.
* Commands: Optional arguments that modify the behaviour of the ops.

### OPS ARGUMENTS:
(* = Currently not fully implemented)
* `-NoAuto*` : Disables automatic start.
* `-NoReserve*` : Disables the built in RESERVE role
* `-Compact*` : Compact view, drastically reduce visual information.  Ideal for generic signups where you don't need to see who's signed up.

# Deleting a default
Made a default you don't want any more?
1. Use `/operations add` and choose the Default you want to remove.
1. Ensure you use `Edit: TRUE` to bring up the Ops Editor.
1. You should now see `Editing OpData for (your chosen default.bin)`
1. Click `Delete`