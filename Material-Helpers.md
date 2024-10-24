Sub Library contains a number of material scripts that can swap out materials for ones in SN, so you don't have to create specific scripts for each one.<br>
It also includes helpers for things such as applying the SN shaders (the same as doing MaterialUtils.ApplySNShaders).

## Material Setter
The material setter supports a variety of different materials ranging from the Precursor Water Barrier to the Cyclops UI. It also allows for different application modes, including a single renderer, all child renderers, and all child graphics (UI Images).

To use it, simply add it to a GameObject and fill in the values. For single renderer, mode, you will have to specify indices you want to swap out on the renderer. On the all child renderers mode it will swap out every material for the selected one.

Note that this script has been added to Nautilus pre-release version 1.0.0.33, so once that has been fully released this script will no longer be needed, and it is recommended to use Nautilus's version instead.

## Apply SN Shaders
This is a simple script that just runs `MaterialUtils.ApplySNShaders` on the specified GameObject. This script will also be deprecated once Nautilus Pre.33 releases.