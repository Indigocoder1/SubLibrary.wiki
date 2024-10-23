# Custom FMOD Assets
Sub Library comes with a new type of FMOD asset that allows for greater customizability, all while staying in the Unity editor. Here's a quick rundown of everything you need to know about it.

### Creating a Custom FMOD Asset
You can create a Custom FMOD Asset through the Create menu in Unity. It's under `Create/Subnautica/Create FMOD Asset`.

### Variables
There are a lot of things to tweak on these at first glance, so here's a breakdown of what they all do.
* Path - The path of the FMOD Asset. Usually related to what the sound clip is being used for.
* ID - Can be either the same as the path or left blank.
* Audio Clip - The audio clip for this FMOD Asset. Will be registered attached to the asset you assign it to.
* Do No Auto Register - Does what it says. If you want to register this manually but still want to use the `SubAudioLoader` method, this is what you are looking for.
* Mode - This is the FMOD Mode that controls what properties your sound has. Defaults to a basic 3d setup, but can be tweaked greatly. (I.e. enabling looping with "LOOP_NORMAL" or "LOOP_BIDI")
* Max Distance 3D - The max distance at which the sound can be heard. If this is and the min distance are left at 0 they are not registered.
* Min Distance 3D - The minimum distance from the source to hear the sound.
* Bus - Which FMOD Bus to register the sound too. Can be custom if desired.
* Custom Bus Path - The bus path used if the bus enum is set to custom. Reference [this list](https://github.com/SubnauticaModding/Nautilus/blob/master/Nautilus/Documentation/resources/SN1-FMODBuses.txt) when setting a path.