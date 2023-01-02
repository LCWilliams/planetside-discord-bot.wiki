An Operation Commander is how you control your live event!

#STARTING A COMMANDER
Is `autoStart` enabled?
* Yes: Then a commander will be created for you automatically at a pre-determined time before the events start time.
* No: Type `/open-commander`; a list of available events will be shown.  Choose the event you wish to start a commander for, then send the command!

#STARTING THE EVENT
If the global overwrite `autostart` is not disabled, a commander will automatically start the event at the time given.

If Auto Start is disabled, or you wish to start the event early, simply press `START`.

If `AutoVC Move` is Enabled, participants currently in a voice chat when the event starts are automatically moved into the standby channel.

##This Interaction Failed?
As long as the Commander updates to show connection (and session, if tracking/ps2 event is enabled), and the buttons change to `DEBRIEF` & `END`, the event has started.

###Why does this error show up?
Discord backend has a time limit of 3 seconds for an interaction (like button presses).  If a response is not sent by this time, this error shows up.
While the order of events could be changed to prevent this error showing up, this allows someone to spam `START` and cause issues.  Thus, keeping this small annoying red text is the safer alternative.

#NOTIFICATIONS
Commanders will periodically send a certain amount of alerts prior to an event starting; you can see how many and when these alerts will be sent under the "ALERTS" header.

You can also manually send an alert by using the `NOTIFY` button.

A final alert message is sent on the event starting, informing participants the event has started.

#DEBRIEF
To see the debrief type, look under `Options` section for `Feedback`.

After pressing `DEBRIEF`, the event is soft-closed; tracking is stopped and users are presented with a button to provide anonymised feedback.  The Debrief button is swapped for a `Download Feedback` button which will give you a text file.  

**This file is not updated!**  Download the file when you are certain users are done.

NOTE: A command to get the file after the operation has ended is in development.

##Standard:
The feedback message with the embed is sent within the `NOTIFICATIONS` channel.

##Soberdogs:
A new thread is created and the feedback message with embed is sent in this thread.

#ENDING THE EVENT
When the event is done, simply press `END`.

If AutoVC Move is enabled, users still in the event voice channels are moved to a fallback channel.
