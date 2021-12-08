`IconCollection` is a collection of all possible item icons in Hero Editor. `IconCollection` is a `ScriptableObject`.

`IconCollection` is located in **Resources** folder. There maybe several sprite collections for different packs (Fantasy, Undead and other).

`IconCollection` is not strictly mapped 1:1 with `SpriteCollection` (for example, each armor atlas have severqa icons like Helmet, Bracers, Leggings and other).

`IconCollection` has the `Instances` static property that makes all sprite collections available as a dictionary everywhere in your code. The `Instances` property is initialized in the `RuntimeInitializeOnLoad` method marked with the [RuntimeInitializeOnLoadMethod](https://docs.unity3d.com/ScriptReference/RuntimeInitializeOnLoadMethodAttribute.html) attribute, it will be executed after the `Awake` method has been invoked.

You can disable `IconCollection` initialization by setting `IconCollection.AutoInitialize = false;` in any `Awake` method, then you should call `IconCollection.Initialize()` at any time before starting using it.