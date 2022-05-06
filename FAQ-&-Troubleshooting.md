### Issues with Newtonsoft.Json (missed/duplicated)
* Go to **Project** window, use search to find and select `Newtonsoft.Json.dll`. Then go to **Inspector** window and check or uncheck **Any Platform**, then uncheck or check **Exclude Platforms**, then press **Apply** and wait a few seconds.
* If **com.unity.nuget.newtonsoft-json@2.0** is already included to your project, find **Newtonsoft.Json.dll** in the asset folder and exclude it from builds.
* If **com.unity.nuget.newtonsoft-json@2.0** is not included to your project, find **Newtonsoft.Json.dll** in the asset folder and include it to builds.
* **com.unity.nuget.newtonsoft-json@2.0** may be included by default as a dependency via **packages-lock.json** in new projects.

### The name 'FSB' does not exist in the current context
Import [Unity Standalone File Browser](https://github.com/gkngkc/UnityStandaloneFileBrowser) (3rd party asset) or just comment all calls to SFB (if you don't need the file picker functionality). SFB only works with `Mono Scripting Backend` and `.NET 4.x`.

### No eyes in builds
* Make sure you've set `Player Settings > Auto Graphic API`.
* Navigate to `Graphics SettiMake sure you've set `Player Settings > Auto Graphic API`. Navigate to `Graphics Settings > Always Included Shaders` and include `GrayPaint` shader.ngs > Always Included Shaders` and include `GrayPaint` shader.

### Compatibility with LWRP (purple eyes)
After enabling LWRP you should fix all user shaders by replacing _"LightMode" = "ForwardBase"_ with _"RenderPipeline" = "LightweightPipeline"_ (update GrayPaint.shader). Refer to GrayPaintLWRP.shader (included, the same folder).

### Could not load file or assembly (HeroEditor.dll, HeroEditor.Common)
Update Unity. Set **Scripting Backend = IL2CPP** and choose **.NET 4.x**.

### UI issues (white rects, missed panels)
Select `HeroEditor4D/FantasyHeroes/Atlases/UI.atlas` and check **Include in Build** (if you really need it for your game).