Sub Library has multiple scripts that need to be called during prefab setup.

The most prominent among these are the Cyclops referencers and scripts inheriting from `PrefabModifier`. 

`PrefabModifier` in particular expects certain timing on its method calls, so you need to make sure they are executed in the correct order. Here is an example prefab retrieval method that has the recommended method order.

```cs
private static IEnumerator GetSubPrefab(IOut<GameObject> prefabOut)
{
    GameObject model = Plugin.AssetBundle.LoadAsset<GameObject>("MyCoolSub");

    model.SetActive(false);
    GameObject prefab = GameObject.Instantiate(model);

    yield return new WaitUntil(() => MaterialUtils.IsReady);

    MaterialUtils.ApplySNShaders(prefab);

    yield return CyclopsReferenceHandler.EnsureCyclopsReference(); // ← Makes sure the Cyclops reference has been retrieved

    yield return InterfaceCallerHandler.InvokeCyclopsReferencers(prefab); // ← Invokes all Cyclops referencers

    foreach (var modifier in prefab.GetComponentsInChildren<PrefabModifier>(true)) // ← Gets all PrefabModifers that are children of the prefab
    {
        modifier.OnAsyncPrefabTasksCompleted();
        modifier.OnLateMaterialOperation(); // ← Must be called after the SN shaders are applied
    }

    prefabOut.Set(prefab);
}
```