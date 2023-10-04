# Overview
This blueprint allows the user to import custom rock models in the `.obj` or `.fbx` format at runtime. 

# Usage
This actor can be spawned in the level by the user via the `Rock Inventory Widget` (Y button) which can only be accessed if the user is in Instructor Mode. To replace the template cube with your own 3D model, while holding the cube, `open the Customize Rock Widget` (A button) and select the folder containing all the requirements.

# Requirements 
To import a custom rock model into the experience, there are 4 files required to properly import the model. 
- 3D Model
- Rock Texture*
- Rock Display Image*
- Rock Thin Layer Image*

*must be a ``.png``

These files must also follow a strict naming convention.
- 3D model must be named ``FolderName.fbx`` or ``FolderName.obj``
- Rock Texture must be named ``FolderName_T.png``
- Rock Display Image must be named ``FolderName_Image.png``
- Rock Thin Layer Image must be named ``FolderName_TL.png``

Example: This example is inside a folder named ``rock``

![image](https://github.com/Solved-Omega/EAES-Field-Lab-VR/assets/113877403/3a7f5c83-08ce-48db-8c63-9e68bac8d712)


# Events
- [BeginPlay](https://github.com/Solved-Omega/EAES-Field-Lab-VR/wiki/Custom-Rock-Model#beginplay)
- [Assign Rock Unique ID](https://github.com/Solved-Omega/EAES-Field-Lab-VR/wiki/Custom-Rock-Model#assign-rock-unique-id)
- [Load Mesh and Texture Data](https://github.com/Solved-Omega/EAES-Field-Lab-VR/wiki/Custom-Rock-Model#load-mesh-and-texture-data)
- [Load Custom Mesh](https://github.com/Solved-Omega/EAES-Field-Lab-VR/wiki/Custom-Rock-Model#load-custom-mesh)
- [Load Texture](https://github.com/Solved-Omega/EAES-Field-Lab-VR/wiki/Custom-Rock-Model#load-texture)
- [Attach To This Actor](https://github.com/Solved-Omega/EAES-Field-Lab-VR/wiki/Custom-Rock-Model#attach-to-this-actor)
- [Clear Meshes](https://github.com/Solved-Omega/EAES-Field-Lab-VR/wiki/Custom-Rock-Model#clear-meshes)
- [Load Rock Data](https://github.com/Solved-Omega/EAES-Field-Lab-VR/wiki/Custom-Rock-Model#load-rock-data)
- [Save Rock Data](https://github.com/Solved-Omega/EAES-Field-Lab-VR/wiki/Custom-Rock-Model#save-rock-data)
- [Set Rock Model Scale](https://github.com/Solved-Omega/EAES-Field-Lab-VR/wiki/Custom-Rock-Model#set-rock-model-scale)

<br><br>

## BeginPlay
![image](https://github.com/Solved-Omega/EAES-Field-Lab-VR/assets/113877403/d63fff23-74fe-4d89-8d0a-d86b96370c8d)

This event is triggered for this actor at the beginning of each game. During this event, the actor stores the current transform into a variable and calls the Assign Rock Unique ID to assign a unique ID for this actor which helps identify it from other actors.

<br><br>

## Assign Rock Unique ID
![image](https://github.com/Solved-Omega/EAES-Field-Lab-VR/assets/113877403/dea73ef8-7e73-4296-aa42-9147b3d6e091)

This event is triggered at the BeginPlay Event. It takes the number of unique rocks stored in the EAES-GameInstance and increases it by one and sets the Unique Rock ID for the actor.

<br><br>

## Load Mesh and Texture Data
![image](https://github.com/Solved-Omega/EAES-Field-Lab-VR/assets/113877403/2baae68d-3f2b-4eb5-818e-93e994f9cf52) 

This event can be triggered to Load Mesh and Texture Data by passing the mesh and each texture file path. 

<br><br>

## Load Custom Mesh
![image](https://github.com/Solved-Omega/EAES-Field-Lab-VR/assets/113877403/8ff59578-b9ee-4a66-a59c-f933d1437050)

This event is triggered in the Load Mesh and Texture Data Event which takes the Mesh File Path and creates a procedural mesh component to load the Custom Mesh.

<br><br>

## Load Texture
![image](https://github.com/Solved-Omega/EAES-Field-Lab-VR/assets/113877403/974ee9b1-8356-4dd0-beae-58a61797e7a8)

This event is triggered in the Load Mesh and Texture Data Event which takes the Texture File Path and Normal Map File Path to create a dynamic material instance for the Custom Mesh.

<br><br>

## Attach To This Actor
![image](https://github.com/Solved-Omega/EAES-Field-Lab-VR/assets/113877403/f0b7c4ff-307d-4d80-9a9f-b55566f0dbc7) 

This event is triggered in the Load Custom Mesh Event which takes a procedural mesh component, parent index and transform to attach the procedural mesh components to a parent.

<br><br>

## Clear Meshes
![image](https://github.com/Solved-Omega/EAES-Field-Lab-VR/assets/113877403/1f4df6aa-506d-4f77-b1c3-6d2cbe75e560)

This event is triggered in the Load Mesh and Texture Data event which clears the previously loaded mesh.

<br><br>

## Load Rock Data
![image](https://github.com/Solved-Omega/EAES-Field-Lab-VR/assets/113877403/eec621f0-71ca-427b-8e8a-484892b2e551)

This event can be triggered to load the Rock Data struct variable into the individual variables for this actor. This can be used to load rock data from a saved game using this event.

<br><br>

## Save Rock Data
![image](https://github.com/Solved-Omega/EAES-Field-Lab-VR/assets/113877403/75c43ebe-f865-4001-8bef-ea672122e965)

This event can be triggered to save the individual rock data variables into the Rock Data struct variable. This can be used to save rock data to a saved game using this event.

<br><br>

## Set Rock Model Scale
![image](https://github.com/Solved-Omega/EAES-Field-Lab-VR/assets/113877403/b38f6eca-bbf2-4ede-825d-6e343e48a80b)

This event can be triggered to set the rock model scale using the Scale Multiplier input.




