# Overview
Infographic is an actor that can be placed in any level. Upon interaction, the actor will show an image that the instructor sets.

# Events
## Tick
For every tick, this sets the infographic rotation to always face the user and test if the user is far and hide the infographic image if necessary.
<br><br>

## BeginPlay
On begin player, it gets a reference of the player and saves the current actor transform to a variable.
<br><br>

## Show Infographic
Shows the Infographic Image.
<br><br>

## Hide Infographic
Hides the Infographic Image.
<br><br>

## Load Data
Loads the variables from the Struct.
<br><br>

## Save Data
Saves the variables to the Struct.
<br><br>

## Infographic Opened
Triggers the event when the infographic is opened.
<br><br>

## Get Player Reference
Gets the Player Reference.
<br><br>

## Set Transform
Sets the current actor transform to the transform variable.
<br><br>

## Set Widget Rotation
Sets the Widget to always face the user.
<br><br>

## Is User Far?
Determines if the user is far and trigger the Hide Infographic if needed.
<br><br>
