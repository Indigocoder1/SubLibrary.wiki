The first time you add the Serialization Manager to your prefab root, you may notice the `saveDataClassTypeName` field. This field is the type of your save data class, and includes the full namespace.<br><br>

For example:
`MyCoolSub.SaveData.MySubSaveData`

Note that this class must inherit from `BaseSubDataClass`