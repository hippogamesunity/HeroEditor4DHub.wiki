### No eyes in builds
Make sure you've set Auto Graphic API (Player Settings).

### Compatibility with LWRP (purple eyes)
After enabling LWRP you should fix all user shaders by replacing _"LightMode" = "ForwardBase"_ with _"RenderPipeline" = "LightweightPipeline"_ (update GrayPaint.shader). Refer to GrayPaintLWRP.shader (included, the same folder).

### Could not load file or assembly (HeroEditor.dll, HeroEditor.Common)
Update Unity. Set **Scripting Backend = IL2CPP** and choose **.NET 4.x**.

### Issues with Newtonsoft.Json
Include **Newtonsoft.Json.dll** to builds. If this package was already included from Package Manager, simply exclude **Newtonsoft.Json.dll** from builds.

### The name 'FSB' does not exist in the current context
Import [Unity Standalone File Browser](https://github.com/gkngkc/UnityStandaloneFileBrowser) (3td party asset) or just comment calls.

### UI issues (white rects, missed panels)
Select `HeroEditor4D/FantasyHeroes/Atlases/UI.atlas` and check **Include in Build** (if you really need it for your game).