Very few things have been hard-coded into the bot to allow the most flexibility of operation.

This does however mean there's a little setup involved.  To ensure proper functionality, roles and channels pertaining to features that are set within the settings are sanity checked:  if an invalid value is given the bot will close.

# Changing settings
Setting file location: `botData/settings.py`.

All settings are stored in this one file, separated into data classes which effectively act as headers, and laid out in such a way that ensures there's no duplicate values.

### Debug
Under `BotSettings` is `bDebugEnabled`;  If this is enabled and there are invalid roles or channels, the bot will still run; however unexpected results will occur.

### Sections
* **BotSettings**: Settings which pertain to the bot itself.  This section also houses **Bot Features**, a convenience object to en/dis-able features and have co-dependant functionality still behave.
* **Roles**: All the roles used throughout the bot, including role selectors.  Direct values are mostly IDs.
* Command Restriction Levels: An enum used by the bot for setting role restrictions, generally to be left alone.  To change the actual values, see `roleRestrict_level_#` in `Roles`.
* **Command Limit**: A convenience setting section allowing you to easily change the role restriction of commands without having to edit all the commands individually.
* **Channels**: The channels used by the bot.  No channel listed in this section will be created and thus MUST be created beforehand.
* **New Users**: Settings pertaining to how the `NewUserCog` behaves.  This cog handles when new users join the discord.
* **Commander**: Settings used by Operation Commanders; the tool used to manage and run a live operation.  Channels in this setting are dynamically created and removed per operation.
* **Signups**: Settings used by operation signups (the messages users use to sign up to an event).
* **User Lib**: Settings pertaining to the behaviour of the User Library feature.  The Library is a simple, self contained system for holding data of users, without relying on an external database.
* **For Fun**: Settings for 'ForFun' elements; ForFun are non-serious features there 'for fun'.
* **Continent Track**: Settings for the continent tracker. This also covers facility captures.
* **Directories**: The directory paths used by the bot.
* **Messages**: Convenient class holding most forward facing messages for users, to help avoid needing to hunt down individual messages.

# Required Setup
Prior to starting the bot, check the following:
* BotSettings.features: the desired features are enabled or disabled.
* Roles: all the roles used by the enabled features have a valid ID.
* Channels: all channels used by the enabled features have a valid ID.

