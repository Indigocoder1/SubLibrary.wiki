The `CameraNameAssigner` needs to be on the same GameObject as the `CyclopsExternalCams`, and sets the camera names that you see when you're in the camera UI to whatever you want.

Notes:
* The number of camera names should match up with the amount of camera positions you assign on the external cams component.
* The name assigner takes localization keys as the names, so make sure you register a localization file.