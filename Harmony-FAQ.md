# Harmony FAQ

[`Harmony`](https://github.com/pardeike/Harmony) is the recommended library for modding the game's code.  With a few well placed "patches", a plugin can add or change just about anything.

Harmony provides a clean API for using, replacing, or adding onto PULSAR's existing C# via non-destructive hooking.  It even helps prioritize or override patches of the same functions, just in case two mods don't play well by default.

## Basic Features

Read the [official documentation](https://github.com/pardeike/Harmony/wiki) for more, but here are features most commonly used in plugins:

### Patching

*See also: [patching](https://github.com/pardeike/Harmony/wiki/Patching)*

Patching is modifying the original code to do extra things, like calling a plugin's code from the main game loop or changing the outcome of some method.

Most often, `Prefix` (run before original) and `Postfix` (run after original) are enough.  These functions can take many [optional parameters](https://github.com/pardeike/Harmony/wiki/Patching#patch-parameters) that grant access to things like the current instance (think `this`), return value, original arguments, and even (private) fields using triple underscore notation.  `ref` can also be used to write back to those variables (e.g., `ref int count`).

Private members are not immediately accessible in these functions' scopes, but can use the `___tripleUnderscore` notation from above or reflection to gain access.

### Reflection

*See also: [utilities](https://github.com/pardeike/Harmony/wiki/Utilities)*

Reflection essentially allows looking into and modify types at runtime, regardless of access modifiers.  This means plugins can use private fields and methods when extending existing types, which wouldn't be possible normally.

Harmony provides a few utilities to simplify reflections, namely [`AccessTools`](https://github.com/pardeike/Harmony/wiki/Utilities#accesstools) and [`Traverse`](https://github.com/pardeike/Harmony/wiki/Utilities#traverse).  These will take care of boilerplate and help keep plugin code readable when reflecting on types.

### Prioritization

*See also: [priority annotations](https://github.com/pardeike/Harmony/wiki/Prioritiy-annotations)*

Patches can be prioritized to ensure multiple patches of the same function run in a certain order, even between two "competing" plugins.  Prioritization can be done numerically, or using another plugin's `HarmonyIdentifier` to guarantee code always runs before/after/other relation to that plugin's code.

Prioritization can be very useful when depending on another plugin's code to run first, such as library-like plugins.

## Usage Examples

### Prefixing and Postfixing Methods

```csharp
// Patch SampleType.SomeMethodName()
[HarmonyPatch(typeof(SampleType))]
[HarmonyPatch("SomeMethodName")]
class ExamplePatches
{
    static void Prefix()
    {
        Console.WriteLine("This line appears BEFORE SomeMethodName() runs.")
    }
    
    static void Postfix()
    {
        Console.WriteLine("This line appears AFTER SomeMethodName() runs.")
    }
}
```

### Patching Constructors
Note that the [official documentation](https://github.com/pardeike/Harmony/wiki/Target-Method-Annotations#constructors) is [out of date](https://github.com/pardeike/Harmony/issues/116) when it comes to constructors.  Instead of just specifying the target class and argument types, `MethodType.Constructor` is also necessary:

```csharp
[HarmonyPatch(typeof(SampleType), MethodType.Constructor)]
class MyPatchClass
{
    static void Prefix(...) { ... }
}
```