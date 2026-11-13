Some users on Nvidia GPUs report rendering issues with the launcher (both the official packages and this Flatpak build). Setting `WEBKIT_DISABLE_DMABUF_RENDERER=1` may help on those systems. To temporarily test if this helps, quit the launcher, then run
```
flatpak run --env=WEBKIT_DISABLE_DMABUF_RENDERER=1 com.epicgames.launcher
```
To make this change permanent, run
```
flatpak override --user --env=WEBKIT_DISABLE_DMABUF_RENDERER=1 com.epicgames.launcher
```