## Auto-Copy to Plugin Dir on Build
Instead of manually copying DLLs to the Plugins directory, Visual Studio's Post-Build Events can do it automatically after each successful build.  This saves a lot of copy/paste effort during rapid plugin development.

To set this up, select the plugin's project and choose `Project > [Project Name] Properties...` from the menu, select the `Build Events` tab, then [paste the following under `Post-build event command line`](https://i.imgur.com/e2R7tFy.png):

```batch
SET PLUGIN_DIR="C:\Program Files (x86)\Steam\steamapps\common\PULSARLostColony\PULSAR_LostColony_Data\Managed\Plugins\"

IF EXIST %PLUGIN_DIR% (
    ECHO Copying DLLs to Plugins directory...
    XCOPY /Y /F "$(TargetPath)" %PLUGIN_DIR%
)
```

Change `PLUGIN_DIR` in case PULSAR is installed in a non-default location.  Include the trailing slash.

`$(TargetPath)` only points to the resulting assembly.  If necessary, update the `XCOPY` line to include any dependencies unique to the plugin to make sure everything gets loaded by the game.