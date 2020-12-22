At first, make sure that all atlases from `Assets\HeroEditor4D\FantasyHeroes\Atlases` are set **Include in Build**. Then make sure that **Sprite Packer** is enabled (navigate to `Edit/Project Setitngs/Editor`).

What is the final size of the asset?
Well, for example, all asset sprites included to atlases will take about **30-40 Mb** of your APK (Android). **BUT** these atlases will take about **1.5-2 Gb** of device RAM when loaded to memory. This may be an issue for old devices.

To optimize your build size simply remove unused sprites. You can delete unused sprites or you can disable default atlases and create custom atlases that will include only sprites that you need.