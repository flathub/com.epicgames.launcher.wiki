If all Windows games you are trying to launch quit instantly, you may be running into [this issue](<https://github.com/flatpak/xdg-desktop-portal/issues/1812>). There is a PR to fix it [here](<https://github.com/flatpak/xdg-desktop-portal/pull/2202>), but while it is not merged (or not adopted in your distro) yet, you can do the following to work around it:

1. Open a terminal (Konsole / GNOME Terminal / etc.)
2. Run `flatpak override --user --filesystem=host com.epicgames.launcher`
3. Restart the launcher
4. Re-install your game

Note that giving the launcher full host filesystem access (what you're doing by following the above steps) is insecure and should only be done if you are running into this issue.