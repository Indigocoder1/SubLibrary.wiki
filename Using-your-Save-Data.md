## Setting up the Type Name
The first time you add the Serialization Manager to your prefab root, you may notice the `saveDataClassTypeName` field. This field is the type of your save data class, and includes the full namespace.<br>

For example:
`MyCoolSub.SaveData.MySubSaveData`

Note that this class must inherit from `BaseSubDataClass`, and is case sensitive.

Once you've assigned this field and the prefab identifier, you're done with the setup, and can now add scripts that apply the save data listener interfaces to use your save data.

## Casting to your Save Data
One important thing though, is that the interfaces always pass `BaseSubDataClass` as the save data. This is done to ensure compatibility with all mods that use the library, but can be confusing if you don't know what to do with it.

Due to the way inheritance and casting in C# work, you can still access the data in your custom save data class by casting it to your desired type. However, this can cause problems if it is the first script to ever access the save data on load, as by default the serialization manager has a `ModuleSaveData` instance as its save data. 

This can, however, be fixed by checking if the save data is the correct type, and if it isn't then creating a new instance of it.
I recommend making an extension method to the `BaseSubDataClass` to do this. Here's an example on how to do that:
```cs
public static MySaveData EnsureAsMySaveData(this BaseSubDataClass baseData)
{
    var data = baseData as MySaveData ;
    if (data == null) data = new MySaveData ();

    return data;
}
```

This will allow you to call this method on any `BaseSubDataClass`, allowing you to do something like this:
```cs
public void OnSaveDataLoaded(BaseSubDataClass saveData)
{
    var mySaveData = saveData.EnsureAsMySaveData();
    // You could then do whatever you need with this data
}
```