This page will detail certain optimizations that can be done for both NVIDIA/AMD GPUs as well as Steam Options. Not all these options are required, this page is more of a list of available options for users to attempt to tweak to their liking.

## Shader Pre-caching
Pre-caching will help with aiding the issue that you see when running the game. You may see at times when you attempt to run Rivals of Aether 2, it will show something like the following:
<img width="730" height="441" alt="image" src="https://github.com/user-attachments/assets/49cba220-af53-464b-8035-d73d864e73d1" />

To reduce stuttering in-game and provide better stability perform the following:
1. In Steam, click on Steam > Settings.
1. Go to Downloads
1. Scroll all the way down and select `Enable Shader Pre-caching` and `Allow background processing of Vulkan shaders`
1. Exit out of Steam completely.
1. Go to your steam installation directory (Let's assume steam is installed in the home directory /home/my_user)
1. Either in terminal or through your file explorer (nautilus/dolphin/etc.), navigate to /home/my_user/.steam/steam.
1. Create a new file named `steam_dev.cfg`
1. Add the following to `steam_dev.cfg`:
    
    ```
    unShaderBackgroundProcessingThreads N
    ```

    N is the max number of threads available on your device. The max number of threads can be determined by running the following command in your terminal: `echo $(nproc)`
1. Save the file and restart Steam.

Do note that CPU usage will be extremely high when Steam fully loads as it will begin processing shaders in the background, so your system may stutter or non-responsive for a period of time.

## Proton Versions:
[ProtonGE](https://github.com/GloriousEggroll/proton-ge-custom)
This is a alternative proton compatibility tool developed by GloriousEggroll that can be easily downloaded via ASDF on PCs running Linux or ProtonUp-Qt on the Steam Deck.

## Steam Launch Options:
Example of placing in Launch Options: `-high -dx12 -UseAllAvailableCores`

### Options that may be useful:
- `-high` sets the priority of the game as high
- `-dx12` sets the game to utilize DX12
- `-UseAllAvailableCores` sets the game to utilize all available cores on system.
- **NVIDIA GPU SPECIFIC** `__NV_PRIME_RENDER_OFFLOAD=1 __GLX_VENDOR_LIBRARY_NAME=nvidia %command%` forces the GPU to be utilized.

## NVIDIA GPU on Linux
Highly suggest to use the proprietary NVIDIA GPU Drivers 

## Steam Deck
Due to the lack of a strong CPU/GPU on the Steam Deck, it is possible to play the RoA2 on the device; however, some extra steps are necessary.
After following these steps, your game will look like [this](https://www.youtube.com/watch?v=ty253O2D6_Y).

Prerequisites:
- [Shader Pre-caching](#shader-pre-caching)
- [Steam Launch Options](#steam-launch-options)
- Add `-high -dx12 -UseAllAvailableCores` to your steam settings.

In-Game Settings:
- Resolution: 1280x720
- VSync: Off/On (On may introduce some lag)
- Gameplay FPS: 60
- Menu FPS: 60
- Window Mode: Full Screen
- Everything else Lowest/Disabled.

Download the optimization scripts from [here](https://github.com/WK-Kz/RoA2-Optimization-Scripts/releases), and run `./roa2_config_setup.sh 2`. 

Please look at the [README.md](https://github.com/WK-Kz/RoA2-Optimization-Scripts/blob/main/README.md), on instructions on how to use this tool.