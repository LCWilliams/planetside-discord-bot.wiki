# Editing a user entry
1. Type `/userlib_admin edit_user`. (`/edit` will also work, just ensure to select the correct command!)
1. Choose the user you wish to edit the entry for.
1. Using the modal, edit the properties you wish to change.

## Admin Commands:
Enter the following to set hidden settings; these are checked in lowercase so can be entered in any case.

#### PS2 Character 
Enables or Disables the Planetside 2 character name from being changed

Disable: `lockPS2` | Enable: `openPS2`

Default: Enabled

***

#### About
Enables or Disables the About Me text field from being changed.

Disable: `lockAbout` | Enable: `openAbout`

Default: Enabled

***

#### Session History
Enable or disable the users session history.  If disabled, any currently saved sessions are removed.

Disable: `noHistory` | Enable: `trackHistory`

Default: Enabled

***

#### Recruit
Manually set recruit status

Set: `isRecruit` | Unset: `notRecruit`

Default: Unset (unless set elsewhere)