# Overview
The VRPawn is a pawn actor that is controlled by the user. It handles most of the user functions such as movement, opening widgets, object interactions, and more.

# Events
- [Tick](https://github.com/Solved-Omega/EAES-Field-Lab-VR/wiki/VRPawn#tick)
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
- [Load Thin Section Image](https://github.com/Solved-Omega/EAES-Field-Lab-VR/wiki/VRPawn#load-thin-section-image)
- [Try Pull Right](https://github.com/Solved-Omega/EAES-Field-Lab-VR/wiki/VRPawn#try-pull-right)
- [Trigger Grab Right](https://github.com/Solved-Omega/EAES-Field-Lab-VR/wiki/VRPawn#trigger-grab-right)
- [Release Grab Right](https://github.com/Solved-Omega/EAES-Field-Lab-VR/wiki/VRPawn#release-grab-right)
- [Try Pull Left](https://github.com/Solved-Omega/EAES-Field-Lab-VR/wiki/VRPawn#try-pull-left)
- [Trigger Grab Left](https://github.com/Solved-Omega/EAES-Field-Lab-VR/wiki/VRPawn#trigger-grab-left)
- [Release Grab Left](https://github.com/Solved-Omega/EAES-Field-Lab-VR/wiki/VRPawn#release-grab-left)
- [Unlock Virtual Keyboard](https://github.com/Solved-Omega/EAES-Field-Lab-VR/wiki/VRPawn#unlock-virtual-keyboard)
- [Set Widget Transform](https://github.com/Solved-Omega/EAES-Field-Lab-VR/wiki/VRPawn#set-widget-transform)
- [Initial Setup](https://github.com/Solved-Omega/EAES-Field-Lab-VR/wiki/VRPawn#initial-setup)
- [Set Player Transform](https://github.com/Solved-Omega/EAES-Field-Lab-VR/wiki/VRPawn#set-player-transform)
- [Get Game Instance Reference](https://github.com/Solved-Omega/EAES-Field-Lab-VR/wiki/VRPawn#get-game-instance-reference)

<br><br>
## Tick
For every tick, this event sets the widget's location and rotation to a comfortable place for the user to look at.
<br><br>

## BeginPlay
On begin play, this calls the Initial Setup, Get Widget References, Get Game Instance Reference, Load Player Data, and Set Player Transform.
<br><br>

## Get Widget References
Creates and stores widget references for later use.
<br><br>

## Load Player Data
Loads Saved Data from the Player Save Data.
<br><br>

## Toggle Lasers
Toggles hand lasers that act like a cursor for widget menus.
<br><br>

## Close All Widgets
Closes all opened widget menus.
<br><br>

## Disable User Controls
Disabled user controls such as teleportation and the ability to open widget menus.
<br><br>

## Set Held Object Discovered
Sets the Discovered variable for the held object to true.
<br><br>

## Toggle Pause Menu
Opens/Closes Pause Menu.
<br><br>

## Toggle Journal Menu
Opens/Closes Journal Menu.
<br><br>

## Toggle Custom Model Loader
Opens/Closes Custom Model Loader.
<br><br>

## Toggle Minimap Menu
Opens/Closes Minimap Menu.
<br><br>

## Toggle Rock Menu
Opens/Closes Rock Menu.
<br><br>

## Load Thin Section Image
Loads the Custom Thin Section Image for Preset Rocks.
<br><br>

## Try Pull Right
Tries to pull valid objects to the right hand.
<br><br>

## Trigger Grab Right
Trigger the event to grab valid objects with the right hand.
<br><br>

## Release Grab Right
Release any objects in the right hand.
<br><br>

## Try Pull Left
Tries to pull valid objects to the left hand.
<br><br>

## Trigger Grab Left
Trigger the event to grab valid objects with the left hand.
<br><br>

## Release Grab Left
Release any objects in the left hand.
<br><br>

## Unlock Virtual Keyboard
Unlocks the Virtual Keyboard from its place and will follow the user camera.
<br><br>

## Set Widget Transform
Sets the left hand widget's location and rotation to a comfortable place to look at.
<br><br>

## Initial Setup
Executes specific nodes to set up for VR experience like the enhanced inputs and hand animations.
<br><br>

## Set Player Transform
Sets the player transform variable to the current player transform.
<br><br>

## Get Game Instance Reference
Gets the Game Instance Reference for convenience.
<br><br>

# Functions
| Function | Input(s) | Output(s) | Description |
| -------- | -------- | --------- | ----------- |
| Is In Level? | Level | Bool | Returns true if the user is in the specified level |
| Toggle Menu | Target Widget <br/> Widget Visibility <br/> Widget <br/> Laser Visibility <br/> Allow User Teleportation | Menu State | Returns the current state of the widget being displayed (visible or hidden) |
| Open Menu Check | Can Open? <br/> Is Open? <br/> Allow in Main Menu Level? <br/> Allow in Tutorial Level? <br/> Allow in Gallery Level? <br/> Allow in Main Level? <br/> Instructor Only? | State | Returns a string state (open or close) the widget should be in after the check. |
