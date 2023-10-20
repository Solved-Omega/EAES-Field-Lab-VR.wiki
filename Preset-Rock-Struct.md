| Variable | Type | Description |
| -------- | ---- | ----------- |
| Rock ID | Integer | An integer value used for identifying rock from other preset rocks. |
| Unique Rock ID | Integer | An integer value used for identifying rock from both preset and custom rocks. |
| Rock Display Name | Name | The display name for the rock. |
| Rock Transform | Transform | Stores the rock's location, rotation and scale. |
| Scale Multiplier | Float | Float value multiplier for the rock's scale. |
| Rock Display Image | Slate Brush | Stores the display image used in the Journal. |
| Thin Section Image | Slate Brush | Stores the thin section image shown in the Rock Test widget. |
| is Discovered? | Boolean | is True when the user has grabbed the actor at least once. |
| Rock Tests | String-String Dictionary | This dictionary stores the rock test name as the key and the result as the value. |
| Rock Test Done | String-Boolean Dictionary | This dictionary stores the rock test name as the key and a boolean for whether the test has been done or not as the value. |
| Rock Class | Preset Rock Parent | Stores the specific child actor class of the rock. |