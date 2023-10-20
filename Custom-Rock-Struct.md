# 
| Variable | Type | Description |
| -------- | ---- | ----------- |
| Unique Rock ID | Integer | An integer value used for identifying each custom rock from each other. |
| Rock Name | Name | The rock name used for identifying from other custom rocks, this is shown for the display name of the rock. |
| Rock Transform | Transform | Stores the current rock location, rotation and scale. | 
| Scale Multiplier | Float | A float value multiplier for the scale of the model. |
| is Discovered? | Boolean | is True when the user has grabbed the rock at least once. |
| is Mesh Loaded? | Boolean | is True when a custom model has been loaded on the actor. |
| Mesh File Path | String | The file path for the mesh file of the custom model imported. |
| Texture File Path | String | The file path for the texture image of the custom model imported. |
| Normal File Path | String | The file path for the normal image of the custom model imported. |
| Display Image File Path | String | The file path for the display image of the custom model imported. This image is shown in the Journal. |
| Thin Section File Path | String | The file path for the thin section image of the custom model imported. This image in the rock test widget. |
| Rock Tests |  String-String Dictionary | This dictionary stores the rock test name as the key and the result as the value. |
| Rock Test Done | String-Boolean Dictionary | This dictionary stores the rock test name as the key and a boolean for whether the test has been done or not as the value.
