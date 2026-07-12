# Introduction
ThunderKit has a build pipeline that may seem complicated at first, but allows great control over project building.

## Creating an Asset
The TK pipeline has a system that allows you to select various jobs it will complete when executed. These are executed from top down and include things such as staging asset bundles, copying files, deleting files, zipping files, and more.

To use the Build Pipeline in the first place, you have to create a pipeline asset. To do this, you can right click in your project folder, and go to `Create/ThunderKit/Pipeline`.

![Create menu image](https://github.com/user-attachments/assets/68be45f0-ab44-4c70-95e3-c5a13d75104b)

Once you've done that, you can click on `Add Pipeline Job` to add any of the aforementioned jobs.

## Related TK Assets
Some other assets you will need are the `PathReference` and `Manifest` assets.

The Manifest asset will hold your AssetBundle data, and is also required for the Pipeline asset.<br>
Path references allow you to write out paths to things like your game folder which can then be reused like writing out a variable in code.

Here is an example of a Manifest. Note that the `Sort` and `Reverse` buttons are from a custom editor, so you will not have them.<br>
![Example manifest data asset](https://github.com/user-attachments/assets/3ae173e0-2820-4092-b523-3a2e73bad41a)

# Putting Together a Build Pipeline
Now that you've got a basic understanding of all the pieces you'll need for the pipeline, it's time to put it together.

## Path References
The first things you'll need are 2 `PathReference` objects. One for the path to your Assets folder in your mod folder, and one for the path to where your AssetBundle will be built.<br>
Here are examples of both:<br>
![Asset bundle path example](https://github.com/user-attachments/assets/9153744d-8b9f-458f-850a-15f5c040f503)<br>
![Assets folder path example](https://github.com/user-attachments/assets/b9d29d8d-6469-4e2b-baf4-d529e042fbca)

These paths are referenced via their Asset name in pipelines (I.e. asset with name "PluginPath" is referenced as <PluginPath> in a Pipeline).

## Manifest
Next, you'll need to create the manifest. Create a manifest asset and add an `Asset Bundle Definitions` component to it. Name it whatever you want and drag in the assets you want included in it.

## Pipeline
The final step is to create a Pipeline asset. Once you've done that, drag in the manifest you created earlier.<br>
Now, there are a few ways to build your asset bundle from here, but I'm going to give an example that gives longer build times, but ensures TK can't break and decide to not build your asset bundle.

Here is the pipeline I have created:<br>
<img width="530" height="900" alt="image" src="https://github.com/user-attachments/assets/f638f6e0-5935-40c5-875a-0907287c77bf" />

It might look confusing, so here's a breakdown on each step:
1. Deletes the previously cached Asset Bundle to ensure TK rebuilds it each time
2. Creates a new asset bundle (AssetBundleStaging is a built-in path in TK)
3. Deletes the asset bundle in your mod folder
4. Copies the newly created asset bundle into your mod folder

You can also get a lot more complex with this, doing things like zipping your mod folder, but this pipeline is a basic and effective one that will work for most projects.

# Building the Pipeline
To build the pipeline, simply click the execute button at the top of the pipeline asset.
![Pipeline execute button](https://github.com/user-attachments/assets/705fd56d-e6c7-4846-bdd5-d48635906314)

For easy access, you can also enable the `Quick Access` toggle left of the execute button to make it show up in a list of quick-access pipelines at the top of your scene window.<br>
![Dropdown example](https://github.com/user-attachments/assets/aedd34e0-b238-4076-b228-22b7a21d0221)<br><br>
![Selected pipeline example](https://github.com/user-attachments/assets/48854e2a-7a09-412d-8791-291cdfa84d0b)<br>

You can then press execute from there instead of going to the asset and clicking on it there.


As you can see, ThunderKit's build pipeline is very versatile, and much more customizable than the basic Unity Asset Bundle Browser. You can now use this pipeline to quickliy build and test your mod without having to manually move around files, which will no doubt reduce the time you spend between testing mod changes.