# Introduction

One of Localization Plus' features is the ability for modders to add their own localizable cultures. The process is quite simple, but you **will** need to have `MoreLocales.dll` as a project reference. You can use either a weak reference or a strong reference, but note that a strong reference will require Localization Plus to be downloaded by the player.  

**The .dll file is available as a release on this repo! You can also download the .xml file and put it next to the .dll file when referencing to get documentation!**

Localization Plus does not have an API via `Mod.Call` due to usage complexity and difficulty to maintain.  

For more info on crossmodding, [you may read the guide on the tModLoader wiki.](https://github.com/tModLoader/tModLoader/wiki/Expert-Cross-Mod-Content)  

If you wish to use a strong reference, note that this mod is not designed to be used as a `dllReference`. Use it as a `modReference` instead.  

# Registering a Culture

There are two ways to register a new culture, depending on which style of coding you prefer. These are nearly equal in actual functionality, and are listed below.  

## Automatic _`(ModCulture)`_  

You may automatically register a culture by overriding the `ModCulture` class. The only thing that you **have** to override inside this class is `ModCulture.LanguageCode`. 

For an example on how to use the other things you can override here, check out [ExampleCulture.](https://github.com/queueAngel/MoreLocales/blob/master/Resources/Examples/ExampleCulture.cs)

You can get a reference to a culture that is registered in this way by using `MoreLocalesAPI.GetCulture<T>` or `MoreLocalesAPI.TryGetCulture`.

## Manual _`(MoreLocalesAPI)`_  

You may register a new culture manually as well. Maybe you wish to guarantee certain cultures are loaded in a specific order, or simply prefer this style.  

LocalizationPlus provides you with the `MoreLocalesAPI.RegisterCulture` method, which **has to be called in a `Load` method.** It will not work if it's called earlier than `Load` or after it. This is to ensure cultures are properly ordered.  

Some examples of using `MoreLocalesAPI.RegisterCulture` can be found inside this repository, specifically inside `MoreLocalesAPI.RegisterVanillaCultures` and `MoreLocalesAPI.RegisterNativeCustomCultures`.  

All of the methods and structures involved in this process are thoroughly documented, so you should have no trouble with this. 

## Beyond Registering

If your culture's language has adjectives whose form change depending on the noun they're attached to, you might want to consider making an [inflection file](https://github.com/queueAngel/MoreLocales/wiki/Inflection-Files-(LPlus-Files)). These are used for item prefix stuff. The system is a little incomplete, but it may prove useful.

## Conclusion  

Hopefully this guide has enough information for you to be able to register a custom culture if you so wish. If you have any further questions, ask away in [the Discord server.](https://discord.gg/4PDwPnz9Jm)
