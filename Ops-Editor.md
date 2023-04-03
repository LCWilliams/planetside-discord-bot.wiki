A Multifunctional Editor allowing you to create, edit and delete both default and live operations!
![](https://cdn.discordapp.com/attachments/1049868924709240872/1058871097405231274/image.png)

# Posting an Operation
1. First start by using the `/operations add` command.
1. The command takes multiple arguments, the first being the `default` to use.  Choose the default Op!
1. If you wish to make some changes before posting, set `edit` to `True` (see below for more information on how to edit).
1. Use the date and time related arguments to specify the date/time.
1. If you wish, use the optional arguments.
1. Send!  Your operation has been sent into the wild!

## Timezones
All timezones are internally stored as UTC.

By default, the add command uses UTC.  You can specify a local time by using the `timezone` option.  Be aware that not all country codes will work.  Testing has yielded best results from using the Timezone Identifier (Example: `Etc/GMT+1`).

See this [wikipedia page](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones) for a comprehensive list of possible inputs.



# Making a new Default Operation
1. First start by using the `/operations add` command.
1. Ensure `Edit: TRUE` to bring up the Ops Editor (If `Custom`or an invalid existing default is specified, this is always true.)
1. Once you've filled out the remaining fields, send the command. (the date/time is irrelevant when only making a default)
1. The bot will send you a message (the Ops Editor).
1. When ready, press `New Default` to save your Operation as a default!
1. If you have made some errors on the default, pressing `New Default` again will overwrite them.
1. If you wish to also send this operation as live, simply press `Apply/Send`!
Pressing any of the control buttons does **NOT** close the Editor.  If you are done, you can dismiss the Editor message.

# Editing a Default
1. First start by using `operations add` command.
1. Select the desired Default to edit.
1. Ensure `Edit: True` to bring up the Ops Editor.
1. Fill out the remaining required date options and send the command (Hint: If you're not posting an event after you have edited it, repeat press: 1, TAB key to fill these out quickly).
1. Make the required changes, then press `New Default`.  This will overwrite the old default.
1. If you have changed the NAME, the Editor will attempt to rename it for you; however you *MAY* have to delete the old default (see [Deleting a default](https://github.com/LCWilliams/planetside-discord-bot/wiki/Ops-Editor#deleting-a-default) )


# Editing an Existing Operation
1. First start by using the `/operations edit` command.
1. The command will give you a list of currently active commands to edit. Choose one.
1. Send the command.  The bot will then send you the Ops Editor (see below for individual elements).
1. Use the buttons to edit the element(s) you wish to update.
1. Press Send.  You should see your changes be applied!
1. When done, press `Close` to end the editor session and unlock the event to users.  **Failure to do this step will keep the event locked.**


## Edit Date/Time:
Opens a view allowing you to edit the date/time.

**Ensure you enter a valid date and time!**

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
The bot will always parse the arguments in lower case. However, you can type them in using whatever case makes them easier to read.
The arguments correspond to an option which is either enabled or disabled by default (as shown below).

#### Automatic Start
Enables or Disables an Operation Commander from being automatically created at the pre-start time and automatically *starting* the Op at its designated time.

**Default:** Enabled.

Enable: `AutoStart` | Disable: `NoAuto`

***

#### Use Reserve
Whether to use the in-built reserve role, or disable it.

**Default:** Enabled

Enable: `ReserveOn` | Disable: `NoReserve`

***

#### Compact View
Compact view removes the list of signed up users and instead just displays the number of players for that role.

**Default:** Disabled

Enable: `compact` | Disable: `FullView`

***

#### PS2 Event
Sets whether this event is related to PS2 or not.  Non-PS2 events are not tracked; however are still added to user library AttendedEvents.

**Default:** Enabled.

Enable: `PS2Event` | Disable: `NotPS2`

***

#### Soberdogs Feedback
Pressing `DEBRIEF` on a commander will, if this option is enabled, post a new thread and send any user-sent feedback into it.  If disabled, user feedback is sent to the commander (as normal) and its NOTIF channel.

**Default:** Disabled

Enable: `SoberFeedback` | Disable: `NoFeedback`

# Deleting a default
Made a default you don't want any more?
1. Use `/operations add` and choose the Default you want to remove.
1. Ensure you use `Edit: TRUE` to bring up the Ops Editor.
1. You should now see `Editing OpData for (your chosen default.bin)`
1. Click `Delete`

# Deleting a Live Op
Made an event you don't want any more?  Deleting it will remove it from the Ops Manager, it's saved data, and its message from the signup. 

NOTE: An Operation Commander will also remove an operation once it is ended.
1. Use `/operations edit` and choose the operation you wish to remove.
2. When given the Op Editor, press `Delete`.
3. You will **NOT** be prompted to confirm.  The Op will be removed immediately.
4. Dismiss the Editor.