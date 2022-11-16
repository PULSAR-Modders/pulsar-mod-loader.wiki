All plugins must be C# Class Libraries targeting .NET Framework 4.0+. See this ***OLD*** [screenshot](https://i.imgur.com/X7bDnYr.png) for an example of project creation settings in Visual Studio Community 2017 ([free download](https://visualstudio.microsoft.com/vs/community/)).

Additionally, reference the following assemblies in your mod project as needed:

 * `0Harmony.dll` (Optional; Patching library)
 * `ACTk.Runtime.dll` (Optional; Obscured value access)
 * `PulsarModLoader.dll` (PML code)
 * `Assembly-CSharp.dll` (Game code)
 * `UnityEngine.CoreModule.dll` (Optional; Engine code needed for some value types and methods)
 * `UnityEngine.*.dll` (Optional; Specific DLL depends what changes are made)

Mods must also contain a subclass of `PulsarModLoader.PulsarMod` for your mod to load.  This class is instantiated once during game startup (currently before `PLGlobal.Awake()`), so you can handle mod setup in its constructor. The base constructor already loads Harmony, so only overriding `protected string HarmonyIdentifier()` is required for simple mods.  To extend setup, override the constructor with a call to base:

```csharp
class MyMod : PulsarMod
{
    public MyMod() : base()
    {
        // Do additional setup here
    }
    
    [...]
}
```

Using [`Harmony`](https://github.com/pardeike/Harmony) to hook PULSAR methods is strongly recommended due to its simple API and tools that help multiple plugins play nicely when modifying the same methods (stacking hooks instead of overwriting each other, prioritization, etc).  Any class using Harmony decorators will magically hook their methods.

### Basic Mod Example

```csharp
using PulsarModLoader;

namespace ExampleMod
{
    class MyMod : PulsarMod
    {
        protected override string HarmonyIdentifier()
        {
            // Make this unique to your mod!
            return "Author.ModName";
        }
    }
}
```

```csharp
using Harmony;

namespace ExampleMod
{
	[HarmonyPatch(typeof(PLNetworkManager), "Start")]
	class VersionModifier
	{
		static void Postfix(PLNetworkManager __instance)
		{
			__instance.VersionString += "\nCool Kid Version";
		}
	}
}
```

Distribute mods as `.dll` assemblies.  To install, simply drop the assembly into the `Mods` folder; any properly-defined `*.dll` mod assemblies are automatically loaded.