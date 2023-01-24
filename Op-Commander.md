An Operation Commander is how you control your live event!

![](https://cdn.discordapp.com/attachments/1049646253144809502/1067304209227186206/image.png)

# Starting a Commander
Is `autoStart` enabled?
* Yes: Then a commander will be created for you automatically at a pre-determined time before the events start time.
* No: Type `/open-commander`; a list of available events will be shown.  Choose the event you wish to start a commander for, then send the command!

# Starting The Event
## Autostart Enabled:
* Simply wait for the commander to be generated for you.  Commanders are started (`settings.Commander.prestart`) minutes before the events start time (+ 5 minutes, allowing sufficient time for setup).
* Explain?  If the preStart setting is 30 minutes, and an event is due to start at `18.00`, the commander will be created at `17.25`

## Manual/Early Start
* Use the `/open-commander` command to select the event you wish to start a commander for.
* Wait for the commander to be generated.
* Press `START`.

## Auto VC Move:
If `AutoVC Move` is Enabled, participants currently in a voice chat when the event starts are automatically moved into the standby channel.


# Notifications
Commanders will periodically send a certain amount of alerts prior to an event starting; you can see how many and when these alerts will be sent under the "ALERTS" header.

You can also manually send an alert by using the `NOTIFY` button.

A final alert message is sent on the event starting, informing participants the event has started.

# Debrief
To see the debrief type, look under `Options` section for `Feedback`.

After pressing `DEBRIEF`, the event is soft-closed; tracking is stopped and users are presented with a button to provide anonymised feedback.  The Debrief button is swapped for a `Download Feedback` button which will give you a text file.  

**This file is not updated!**  Download the file when you are certain users are done.
A command is available to download feedback files.

## Standard:
The feedback message with the embed is sent within the `NOTIFICATIONS` channel.

## Soberdogs:
A new thread is created and the feedback message with embed is sent in this thread.

# Ending the Event
When the event is done, simply press `END`.

If AutoVC Move is enabled, users still in the event voice channels are moved to a fallback channel.

# Connections
Confused about the connections embed?

The connections embed shows you the connection status of the event participants, with (configurable) icons in the following order:

`Discord | Discord Voice | InGame* | Recruit`
 
 *Ingame will show a unique icon for invalid character, which is also shown if the event is not for PS2.

## Random 4th Icon?
As explained above, the 4th icon is for recruits.  If a participant has this icon, it signifies they are currently set as a recruit.

# Session
The sessions embed shows statistics for the current session.  

If the event isn't for Planetside 2, this embed isn't shown.

The event tracker will trigger an update each time a new event point is created.