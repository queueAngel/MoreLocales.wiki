MoreLocales will automatically generate an inflection file for a mod if it can't find certain keys it needs, unless that mod specifies otherwise.  

To opt out, you can use either of these two methods:  

## `Mod.Call` (easiest if not using a project reference) 

In your mod's `Load()` hook, get MoreLocales' instance. If it exists, call MoreLocales' `Mod.Call()` with your mod instance or mod name as a single argument.  

```cs
// In Mod.Load()
if (ModLoader.TryGetMod("MoreLocales", out var moreLocales)
{
    moreLocales.Call(this);
}
```
## `MoreLocales.ProtectModFromInflectionFileGeneration` (easiest if using a project reference)

In your mod's `Load()` hook, call `MoreLocales.ProtectModFromInflectionFileGeneration()` with your mod instance as an argument.  

```cs
// In Mod.Load()
MoreLocales.ProtectModFromInflectionFileGeneration(this);
```

# Note

Doing this also makes it so your mod can never use any adjective inflection features from MoreLocales.
