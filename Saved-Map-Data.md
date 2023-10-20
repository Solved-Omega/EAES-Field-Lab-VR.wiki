# Overview
Any Map related data should be saved on this save file. Saved data are loaded in the Main Level's on Begin Play event.

# Variables
| Variable | Type | Description |
| -------- | ---- | ----------- |
| Slot Name 1 | String | Used for Saving/Loading in the first save slot. |
| Slot Name 2 | String | Used for Saving/Loading in the second save slot. |
| Slot Name 3 | String | Used for Saving/Loading in the third save slot. |
| Preset Rock Data | Rock Struct Array | Saves each Preset Rock's variables in a struct that is stored in an array |
| Custom Rock Data | Custom Rock Struct Array | Saves each Custom Rock's variables in a struct that is stored in an array |
| Infographic Data | Infographic Struct Array | Saves each Infograpic's variables in a struct that is stored in an array |
| Map Marker Data | Map Marker Struct Array | Saves each Map Marker's variables in a struct that is stored in an array |
| Number of Unique Rocks | Integer | Stores the number of unique rocks in the level. |
| Number of Unique Preset Rocks | Integer | Stores the number of unique preset rocks in the level. | 
| Number of Unique Custom Rocks | Integer | Stores the number of unique custom rocks in the level. |
| Number of Discovered Rocks | Integer | Stores the number of discovered rocks in the level. |
| Rock Test List | String Array| Stores all the rock test, preset and custom ones in the level.