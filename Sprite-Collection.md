`SpriteCollection` is a collection of all possible sprites in Hero Editor. `SpriteCollection` is a `ScriptableObject`.

`SpriteCollection` is located in **Resources** folder. There maybe several sprite collections for different packs (Fantasy, Undead and other).

`SpriteCollection` has the `Instances` static property that makes all sprite collections available as a dictionary everywhere in your code. The `Instances` property is initialized in the `RuntimeInitializeOnLoad` method marked with the [RuntimeInitializeOnLoadMethod](https://docs.unity3d.com/ScriptReference/RuntimeInitializeOnLoadMethodAttribute.html) attribute, it will be executed after the `Awake` method has been invoked.

You can disable `SpriteCollection` initialization by setting `SpriteCollection.AutoInitialize = false;` in any `Awake` method, then you should call `SpriteCollection.Initialize()` at any time before you start using it.