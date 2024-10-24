Sub Library has a robust proximity sensor system that supports an arbitrary amount of sensor points.

## Disclaimer
The proximity sensors only detect terrain, so keep that in mind while testing. Things such as precursor structures will not be detected.

## Sensor Nodes
The first thing you will likely notice after you add the `SubProximitySensors` component to a GameObject is the list of `SensorNode`s. These structs hold the data for each location at which collision is checked for. 

They take a `GameObject` for the warning dot on the UI that is attached to this node, a `Transform` for the location of the probe, and 2 floats for the spherecast data.

For those of you who don't know how to visualize these floats, I recommend you watch through [this video](https://www.youtube.com/watch?v=fJyi7l2tWKo). If you want to just skip to the relevant part, Sub Library uses sphere casts for its detection (As does the base game).

## Variable Setup
The proxy sensors also require some other values to get working.

Perhaps the most challenging one at first glance would be the animator. This animator is in charge of disabling and enabling the proxy warning display when objects are in or out of range.<br>
The second variable is the name of the bool in your animator that controls whether the panel is active or not. You can add bools in the animator by going to the top left of the animator window, clicking on `Parameters`, and clicking the "+".
![Image showing a bool parameter in the Unity Animator window named "PanelActive"](https://github.com/user-attachments/assets/0eec9955-db9b-411e-9329-e0533e9d6b4c)

The rest of the parameters are rather self explanatory, and don't require further note.

## Gizmos
The proxy sensors also come with gizmos to visualize your sensor nodes.

There are toggles for enabling the gizmos, having them always enabled, and a color parameter for the color of the gizmos.

Note that these gizmos are not 100% accurate in their depiction of the spherecasts, as they are stretched capsules, whereas a real spherecast would look more like a cylinder with 2 spheres at each end.
