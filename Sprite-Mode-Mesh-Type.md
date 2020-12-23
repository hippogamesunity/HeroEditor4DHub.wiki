All sprites in the asset have **Mesh Type = Full Rect**.
Looks like Unity UI system doesn't support **Mesh Type = Tight** (according to this [thread](https://forum.unity.com/threads/tight-packing-in-sprite-atlas-issue.701582/)).
You can enable **Mesh Type = Tight** for all sprites if don't use sprites in UI. Otherwise, there may be artefacts on devices (not in Editor).

Use our tool `Window/Hippo/Sprite Import Settings` to manage sprite settings.