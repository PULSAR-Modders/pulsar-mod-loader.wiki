All plugins must be C# Class Libraries targeting .NET Framework 3.5 (to match Unity Engine).  See [this screenshot](https://i.imgur.com/X7bDnYr.png) for an example of project creation settings in Visual Studio Community 2017 ([free download](https://visualstudio.microsoft.com/vs/community/)).

Additionally, reference the following assemblies in your plugin project:

 * `PulsarPluginLoader.dll` (PPL code)
 * `Assembly-CSharp.dll` (Game code)
 * `UnityEngine.CoreModule.dll` (Engine code)
 * `UnityEngine.*.dll` (optional; specific DLL depends what changes are made)

Plugins must also contain a subclass of `[PulsarPluginLoader.PulsarPlugin]` for plugin initialization.  This class is instantiated once during game startup (currently before `PLGlobal.Awake()`), so do plugin setup its constructor.  The base constructor already loads Harmony, so only overriding `protected string HarmonyIdentifier()` may be enough for simple plugins.  To extend setup, override the constructor with a call to base:

```csharp
class MyPlugin : PulsarPlugin
{
    public MyPlugin() : base()
    {
        // Do additional setup here
    }
    
    [...]
}
```

Using [`Harmony`](https://github.com/pardeike/Harmony) to hook PULSAR methods is strongly recommended due to its simple API and tools that help multiple plugins play nicely when modifying the same methods (stacking hooks instead of overwriting each other, prioritization, etc).  Any class using Harmony decorators will magically hook their methods.

### Basic Plugin Example

```csharp
using PulsarPluginLoader;

namespace ExamplePlugin
{
    class MyPlugin : PulsarPlugin
    {
        protected override string HarmonyIdentifier()
        {
            // Make this unique to your plugin!
            return "com.example.pulsar.plugins";
        }
    }
}
```

```csharp
using Harmony;

namespace ExamplePlugin
{
	[HarmonyPatch(typeof(PLNetworkManager))]
	[HarmonyPatch("Start")]
	class VersionModifier
	{
		static void Postfix(PLNetworkManager __instance)
		{
			__instance.VersionString += "\nCool Kid Version";
		}
	}
}
```

Distribute plugins as `.dll` assemblies.  To install, simply drop the assembly into the `Plugins` folder; any properly-defined `*.dll` plugin assemblies are automatically loaded.