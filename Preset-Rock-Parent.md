# Overview
A simple blueprint class that can be used as a parent class for `Preset Rocks`.

# Usage
This parent blueprint allows you to create a child class that can be modified to store specific rock data and its model.

# Events 
- [BeginPlay](https://github.com/Solved-Omega/EAES-Field-Lab-VR/wiki/Preset-Rock-Parent#beginplay)
- [Set Rock Scale](https://github.com/Solved-Omega/EAES-Field-Lab-VR/wiki/Preset-Rock-Parent#set-rock-scale)

<br><br>

# BeginPlay
![image](https://github.com/Solved-Omega/EAES-Field-Lab-VR/assets/113877403/e4495702-87e3-4258-b18e-cff4e134ba79)

This event is triggered for this actor at the beginning of each game. During this event, the actor's current world transform is stored inside a variable.

<br><br>

# Set Rock Scale
![image](https://github.com/Solved-Omega/EAES-Field-Lab-VR/assets/113877403/50990ebe-1ae5-4c05-9095-4b9d49245652)

This event can be triggered to set the rock model scale using the Scale Multiplier input.