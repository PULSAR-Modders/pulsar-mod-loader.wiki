## Auto-Copy to Plugin Dir on Build
Instead of manually copying DLLs to the Plugins directory, Visual Studio's Post-Build Events can do it automatically after each successful build.  This saves a lot of copy/paste effort during rapid development.

First, use Command Prompt to set the `PULSAR_PATH` environment variable to the directory containing `PULSAR_LostColony.exe` with no trailing slash, **and then restart Visual Studio**.  This helps keep things flexible when working with other developers who might use a different install path.
```batch
setx PULSAR_PATH "C:\Program Files (x86)\Steam\steamapps\common\PULSARLostColony"
```

Next, open Visual Studio, select the plugin's project and choose `Project > [Project Name] Properties...` from the menu, open the `Build Events` tab, then [paste the following under `Post-build event command line`](https://i.imgur.com/e2R7tFy.png):

```batch
ECHO PULSAR_PATH=%PULSAR_PATH%
IF DEFINED %PULSAR_PATH% (
    SET PLUGIN_DIR="%PULSAR_PATH:"=%\PULSAR_LostColony_Data\Managed\Plugins\"

    IF EXIST %PLUGIN_DIR% (
        ECHO Copying DLLs to Plugins directory...
        XCOPY /Y /F "$(TargetPath)" %PLUGIN_DIR%
    )
)
```

`$(TargetPath)` only points to the resulting assembly.  If necessary, update the `XCOPY` line to include any special dependencies to make sure everything gets loaded by the game.

### Troubleshooting
  * **The command "..." exited with code 255.** - Look above this error for the line starting with `PULSAR_PATH=`:
    * Does that path look correct?
    * Was any trailing slash removed? (`PULSARLostColony\` versus `PULSARLostColony`)
    * Was the path surrounded with double quotes (`"`) when running `setx`?
  * **`PULSAR_PATH` is definitely right, but Visual Studio doesn't pick up on it.**
    * Restart Visual Studio.  Like Command Prompt, VS doesn't noticed changes to environment variables while it's running.