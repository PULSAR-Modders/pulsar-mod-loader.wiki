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

## Auto-Copy Solution Items to Project Output Directory
It is sometimes desirable to copy Solution Items to a Project's output directory on build, such as `README.md`.  Instead of adding Solution Items again to the Project and changing copy settings or writing OS-dependent Post-Build Events, msbuild tasks can do this more cleanly.

In the Solution Explorer, right click the project > `Unload Project`.  Right click again > `Edit Project.csproj` to edit it as an XML document.  Add the following as a child of the `<Project>` tag:
```xml
<Target Name="CopyFiles" AfterTargets="AfterBuild">
  <CreateItem Include="$(SolutionDir)\*.md">
    <Output TaskParameter="Include" ItemName="MarkdownFiles" />
  </CreateItem>

  <Copy SourceFiles="@(MarkdownFiles)"
        DestinationFiles="@(MarkdownFiles->'$(OutDir)\%(RecursiveDir)%(Filename)%(Extension)')" />
</Target>
```
Save, then right click the project > `Reload Project`.  Building this project now copies all `*.md` files from the base Solution directory on build.  To tweak the exact files included, update the `CreateItem` tag; it supports glob syntax in its `Include` and `Exclude` attributes.

## Reducing Number of DLLs in Project Output Directory
Most assemblies referenced by PULSAR mods are already part of the game or .NET in general, so only the mod and "non-standard" assemblies need to be distributed.  However, Visual Studio's default behavior is to copy all relevant assemblies to the output folder, so it may be too cluttered and confusing to decide what to distribute.  This can be changed so only important assemblies are copied, making distribution more straight forward.

In the Solution Explorer, expand the mod project > `References`.  Highlight undesired references > right click > `Properties`, then set `Copy Local: False`.  Subsequent builds will not copy those assemblies, making it easier to pick files for distribution.

![Copy Local: False](https://camo.githubusercontent.com/1e04885466fa81375247ec8dc739d29c7d14a2f5/68747470733a2f2f692e696d6775722e636f6d2f6d42504b3768752e706e67)

In general, only assemblies specially added to your project need to be distributed (e.g., custom libraries or added via NuGet).  Some common assemblies that don't need to be copied:
 * `0Harmony.dll`
 * `Assembly-*.dll`
 * `Pulsar.Assemblies.dll`
 * `PulsarPluginLoader.dll`
 * `System*.dll`
 * `Unity*.dll`