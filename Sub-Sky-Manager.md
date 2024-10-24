## Why it's useful
The Sub Sky Manager is in charge of adding references to 3 different SkyApplier components, as well as adding lights to the assigned lighting controller.

Here are the required sky appliers:
1. The interior sky applier
2. The exterior sky applier
3. The window sky applier

This ensures more accurate lighting between the 3.

## How to use it
To use the sky manager, you simply need to add it to your prefab root, and then apply the tag scripts to the desired GameObjects. These tags include ones for the exterior, windows, and one for excluding a light from the lighting controller.
* `SubExteriorTag`
* `SubWindowTag`
* `ExcludeFromLightingController`

Note that these scripts do not actually do anything, and are simply there for identification by the sky manager.

The light brightness multipliers are applied to every light and added to the `LightingController`.<br>
The 3 different values in ascending index order are for normal operation, alarm situations, and when the sub is destroyed, respectively.