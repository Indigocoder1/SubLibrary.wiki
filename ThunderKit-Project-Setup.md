ThunderKit is a powerful tool, but it can be tedious to set up.

## Creating the Unity Project
The first thing you will need to do is download the Unity Hub and the version of Unity that Subnautica uses (Version 2019.4.36f).<br>
If you already have Unity Hub installed you only need to download the correct version.

Unity hub: [https://unity.com/download](https://unity.com/download)<br>
Unity version archive: [https://unity.com/releases/editor/archive](https://unity.com/releases/editor/archive)<br>

Once you've installed both, open the Unity hub and click "New Project" in the top right. This window will appear.
![Unity Hub create new project screen](https://github.com/user-attachments/assets/90460895-ca05-4009-8a8f-ff40ff7626ac)

You'll want to ensure your version is the correct one, and then select `3D Core` from the templates list. Select a project name and location and then click "Create Project".<br>

Unity will now open. This may take a while.

## Installing ThunderKit
The next thing we’ll do is install ThunderKit. To do this, first go to `Window → Package manager` in Unity. Then, click the plus at the top left and select “Add package from git URL”.
The URL you will want to use is this: [https://github.com/PassivePicasso/ThunderKit.git](https://github.com/PassivePicasso/ThunderKit.git)

TK will now install, which may take some time. Once the installation is complete, a new window will pop up to configure your import settings.

Click on “ThunderKit settings”, and then click “Browse”. Then, navigate to your Subnautica folder and double click the .exe.
![ThunderKit import settings window](https://github.com/user-attachments/assets/a9dbe422-b120-4dd0-813d-ac7277ec954c)

Once that is done, click “Import”. You will get a prompt asking if you want to disable the Automatic Assembly Updater. Select yes. You will also get a prompt asking to restart your project. You should select yes as leaving it open can cause errors.

Once the installation is complete, you will be prompted to restart your project again. This is recommended, but not required.
You also may have noticed that the TK window pops up every time you open the project. To disable this, untick the “Show at Startup” option.<br>
![TK "Show on startup" setting](https://github.com/user-attachments/assets/af455d73-2dee-488c-8bc7-83d50111dfe5)

## Possible Errors
You may have some errors in the console such as `Unloading broken assembly ______, this assembly can cause crashes in the runtime.` or `Could not delete file Library/ScriptAssemblies/_____`. You can ignore these files as they won’t actually break anything.<br>
![Various script errors in Unity](https://github.com/user-attachments/assets/410fe2bb-f8d2-476a-95bc-ca2ba48a8960)

## Removing Publicized Files
If you are using publicized game files, TK will automatically import them into Unity, and they should be deleted. This can be done by going to “Packages/Subnautica” in Unity and deleting the 2 publicized assembly files there.
![Publicized files image](https://github.com/user-attachments/assets/27e6a039-9432-4814-a264-c1111e735c54)

And that's it! You've successfully set up ThunderKit. You can test it out to see if it's working by trying to add a component such as the `ReaperLeviathan` component to any GameObject in the scene. If it shows up in the available scripts, TK is working. If not, try restarting the Unity editor or go through these steps again.

## Adding the BepInEx package
This step is required if you are planning on adding references to any mods in your project.<br>
1. First, go to Tools->Thunderkit->Packages<br>
<img width="531" height="203" alt="image" src="https://github.com/user-attachments/assets/6a79676c-ded0-4227-8131-22eb97a13c17" />

2. Then, select "Bep In Ex Pack" and click install in the top right.
<img width="690" height="393" alt="image" src="https://github.com/user-attachments/assets/1ccfdef5-563f-4338-9ffb-b4b77ffb712e" />


The package should now be installed and any mods you have referenced in the project should work correctly