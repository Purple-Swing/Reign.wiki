### About
Asset Libraries are **generic scripts** where T is an Object, you can make sub-classes of **Asset Libraries** that contain an Asset Entry (a class inside the Asset Library which has a string KEY and T string_ASSET) list with the same string_ASSET as the type from the **Asset Library sub-class**.

The **Asset Library** for mixed types exists by default, aptly named the **GeneralAssetLibrary**.

<hr>

### Making New Asset Libraries
To create a new **Asset Library** type, make a new [Pascal case type name]AssetLibrary and inherit from AssetLibrary<[Type]>.

**e.g.**
```
public class CursorAssetLibrary : AssetLibrary<CursorSetting> {}
```

<hr>

### Using Asset Libraries
To get an asset from an **Asset Library**, add a **reference** to an **instance of an AssetLibrary** and call **[Reference].GetAsset([Key name in Asset Library])** which will return the asset with type T.