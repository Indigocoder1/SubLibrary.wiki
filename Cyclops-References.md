Sub Library has a system for referencing objects on the Cyclops called the `CyclopsReferenceHandler`. It provides a reference to the Cyclops prefab after a coroutine setup.

You can access it directly via `CyclopsReferenceHandler.CyclopsReference`, or by using the interface `ICyclopsReferencer`. The latter must be called manually during prefab setup, either using a foreach loop or by using `InterfaceCallerHandler.InvokeCyclopsReferencers()` and passing in your prefab root.

Example code:
```cs
internal class ChameleonFXAssigner : MonoBehaviour, ICyclopsReferencer
{
    public VFXController controller;
    public Vector3 interiorExplosionScale = Vector3.one;
    public Vector3 exteriorExplosionScale = Vector3.one;

    public void OnCyclopsReferenceFinished(GameObject cyclops)
    {
        VFXController cyclopsController = cyclops.transform.Find("FX/CyclopsExplosionFX").GetComponent<VFXController>();
        controller.emitters[0].fx = cyclopsController.emitters[0].fx;
        controller.emitters[1].fx = cyclopsController.emitters[1].fx;

        controller.emitters[0].fx.transform.localScale = interiorExplosionScale;
        controller.emitters[1].fx.transform.localScale = exteriorExplosionScale;
    }
}
```
(Taken from the [Chameleon repo](https://github.com/Indigocoder1/Indigocoder_SubnauticaMods/blob/master/Chameleon/Monobehaviors/Prefabs/ChameleonFXAssigner.cs). While this doesn't use the Sub Library, it has its own system using the same concepts)