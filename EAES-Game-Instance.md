# Overview
Any Functions and Variables that is required access in different Levels can be implemented in the EAES Game Instance.


# Functions
## Save Game to Slot
Saves the game to the current save slot loaded.
<br><br>

## Destroy All Preset Rocks
![image](https://github.com/Solved-Omega/EAES-Field-Lab-VR/assets/113877403/7f8013b8-3744-4e61-92e8-27b64fab719f)

Destroys all the Preset Rock Objects in the Level.
<br><br>

## Destroy All Custom Rocks
![image](https://github.com/Solved-Omega/EAES-Field-Lab-VR/assets/113877403/8e954ff3-c94b-42b8-bb3a-796f0cf53ac0)

Destroys all the Custom Rock Objects in the level.
<br><br>


# Variables
| Variable | Type | Description |
| -------- | ---- | ----------- |
| Load New Level? | Boolean | Used check if it should load a new Main Level or Load a Saved Game. |
| Number of Unique Rocks | Integer | Used to keep track of the number of Unique Rocks in the Level which is used for assigning Rock IDs and Rock Names. |
| Current Save Slot | Integer | Used to keep track of which Save Slot the game should be saved into. |
| Rock Test List | String Array | Used to keep track of all Rock Tests that can be performed on Rocks. |
| Number of Discovered Rocks | Integer | Used to keep track of how many rocks have been discovered. |
| Number of Unique Preset Rocks | Integer | Used to keep track how many unique preset rocks are in the level. |
| Number of Unique Custom Rocks | Integer | Used to keep track how many unique custom rocks are in the level. |