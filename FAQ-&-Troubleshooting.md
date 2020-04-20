### No eyes in builds
Make sure you've set Auto Graphic API (Player Settings).

### Compatibility with LWRP (purple eyes)
After enabling LWRP you should fix all user shaders by replacing "LightMode" = "ForwardBase" with "RenderPipeline" = "LightweightPipeline" (update GrayPaint.shader).