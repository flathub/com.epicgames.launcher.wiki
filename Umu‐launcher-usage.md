This Flatpak package comes with [umu-launcher](<https://github.com/Open-Wine-Components/umu-launcher>) bundled to enhance Proton compatibility. For now, the launcher **will not** automatically use it though. To work around this:

1. Install any Windows game and attempt to start it, which will make the launcher install "additional components" for compatibility
2. Once it is done installing, open your file manager and navigate to `~/.var/app/com.epicgames.launcher/data/com.epicgames.eglv2/compat/runtime/GE-Proton10-34`
   - Note: `.var` is hidden, so you may have to turn on showing hidden files/folders in your file manager
   - Note: `~` is your home directory, `/home/your-username`
3. Open the "proton" file in the folder with a text editor
4. Go to line 2371, add the following between the `sys.exit(1)` line and the `g_proton = Proton(os.path.dirname(sys.argv[0]))` line:
   ```py
       if "PRESSURE_VESSEL_RUNTIME" not in os.environ and "PROTON_IGNORE_RUNTIME" not in os.environ:
           log("Not running inside pressure-vessel runtime, re-launching with umu-run")
           env = os.environ.copy()
           env['PROTONPATH'] = os.path.dirname(sys.argv[0])
           sys.exit(subprocess.run(['umu-run', *sys.argv[2:]], env=env).returncode)
   ```
   So it should read:
   ```py
   ...
         log("No compat data path?")
         sys.exit(1)

       if "PRESSURE_VESSEL_RUNTIME" not in os.environ and "PROTON_IGNORE_RUNTIME" not in os.environ:
           log("Not running inside pressure-vessel runtime, re-launching with umu-run")
           env = os.environ.copy()
           env['PROTONPATH'] = os.path.dirname(sys.argv[0])
           sys.exit(subprocess.run(['umu-run', *sys.argv[2:]], env=env).returncode)

       g_proton = Proton(os.path.dirname(sys.argv[0]))


       g_compatdata = CompatData(os.environ["STEAM_COMPAT_DATA_PATH"])
   ...
   ```
5. Save the file, close it, and try launching your game again.