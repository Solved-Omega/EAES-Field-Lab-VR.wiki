# Overview
The VRPawn is a pawn actor that is controlled by the user. It handles most of the user functions such as movement, opening widgets, object interactions, and more.

# Events
- Tick
- [BeginPlay](https://github.com/Solved-Omega/EAES-Field-Lab-VR/wiki/VRPawn#beginplay)
- [Get Widget References](https://github.com/Solved-Omega/EAES-Field-Lab-VR/wiki/VRPawn#get-widget-references)
- [Load Player Data](https://github.com/Solved-Omega/EAES-Field-Lab-VR/wiki/VRPawn#load-player-data)
- [Toggle Lasers](https://github.com/Solved-Omega/EAES-Field-Lab-VR/wiki/VRPawn#toggle-lasers)
- [Close All Widgets](https://github.com/Solved-Omega/EAES-Field-Lab-VR/wiki/VRPawn#close-all-widgets)
- [Disable User Controls](https://github.com/Solved-Omega/EAES-Field-Lab-VR/wiki/VRPawn#disable-user-controls)
- [Set Held Object Discovered](https://github.com/Solved-Omega/EAES-Field-Lab-VR/wiki/VRPawn#set-held-object-discovered)
- [Toggle Pause Menu](https://github.com/Solved-Omega/EAES-Field-Lab-VR/wiki/VRPawn#toggle-pause-menu)
- [Toggle Journal Menu](https://github.com/Solved-Omega/EAES-Field-Lab-VR/wiki/VRPawn#toggle-journal-menu)
- [Toggle Custom Model Loader](https://github.com/Solved-Omega/EAES-Field-Lab-VR/wiki/VRPawn#toggle-custom-model-loader)
- [Toggle Minimap Menu](https://github.com/Solved-Omega/EAES-Field-Lab-VR/wiki/VRPawn#toggle-minimap-menu)
- [Toggle Rock Menu](https://github.com/Solved-Omega/EAES-Field-Lab-VR/wiki/VRPawn#toggle-rock-menu)
- Load Thin Section Image
- Try Pull Right
- Trigger Grab Right
- Release Grab Right
- Try Pull Left
- Trigger Grab Left
- Release Grab Left
- Unlock Virtual Keyboard
- Set Widget Transform
- Initial Setup
- Set Player Transform
- Get Game Instance Reference

# Functions
- Is In Level?
- Toggle Menu
- Open Menu Check

<br><br>


# Tick
<br><br>

# BeginPlay
<br><br>

# Get Widget References
Creates and stores widget references for later use.
<br><br>

# Load Player Data
Loads Saved Data from the Player Save Data.
<br><br>

# Toggle Lasers
Toggles hand lasers which act like cursors for widget menus.
<br><br>

# Close All Widgets
Closes all widget menus, opened and unopened.
<br><br>

# Disable User Controls
Disabled user controls such as teleportation.
<br><br>

# Set Held Object Discovered
Sets the Discovered variable for the held object to true.
<br><br>

# Toggle Pause Menu
Opens/Closes Pause Menu.
<br><br>

# Toggle Journal Menu
Opens/Closes Journal Menu.
<br><br>

# Toggle Custom Model Loader
Opens/Closes Custom Model Loader.
<br><br>

# Toggle Minimap Menu
Opens/Closes Minimap Menu.
<br><br>

# Toggle Rock Menu
Opens/Closes Rock Menu.
<br><br>

- Load Thin Section Image
- Try Pull Right
- Trigger Grab Right
- Release Grab Right
- Try Pull Left
- Trigger Grab Left
- Release Grab Left
- Unlock Virtual Keyboard
- Set Widget Transform
- Initial Setup
- Set Player Transform
- Get Game Instance Reference

# Functions
| Function | Input(s) | Output(s) | Description |
| -------- | -------- | --------- | ----------- |
| Is In Level? | Level | Bool | Returns true if the user is in the specified level |
| -------- | -------- | --------- | ----------- |
| Toggle Menu | 


# Toggle Menu
Toggles Widget Menu for the user.
<br><br>

# Open Menu Check
Returns an int value which determines whether the user should be able to open the menu or not.
<br><br>
