## Yapping

Ever had someone ask to translate your mod into a language, but that language was not supported in tModLoader by default?
Maybe you're the one who wanted to translate your/a mod into a language that wasn't supported, and you couldn't find an easy way to do so?

The previous two scenarios are actually the whole reason for Localization Plus' existence. Someone came into our Discord asking to translate our mod into Korean, and I wasn't about to let a community member's passion go to waste.

<p align="center">
 <img src="https://github.com/user-attachments/assets/d05478fc-4c1a-49bd-94b5-bd91e06fefce" alt="image" width="350" height="64"/>
    <br>
    <i><sup><sub>'...say that again?'</sub></sup></i>
</p>

So that's what I did. Localization Plus effectively allows you, as a mod developer, to implement localization for these new custom languages in the exact same way you do for the vanilla languages.

## Explanation  

For ease of use, Localization Plus is designed with one-to-one compatibility with vanilla's language options in mind, and this includes the way of implementing localization in your mod.  

If you've already added localization to your mod for a language like Spanish, French, Russian, etc., you already know exactly how to add support for one of Localization Plus' custom languages. If you don't, read [this.](https://github.com/tModLoader/tModLoader/wiki/Localization#adding-a-new-language)  

All of the language codes for languages added by Localization Plus are listed in [this repository's README.md](https://github.com/queueAngel/MoreLocales/blob/master/README.md)  

## Demo  

For this demo, I am using the [Terramon Mod](https://steamcommunity.com/sharedfiles/filedetails/?id=3435381419), which already uses Localization Plus to add Korean localization, as an example.

Terramon structures its localization files like this:

![The localization folder contains sub-folders, each named after their language code.](https://github.com/user-attachments/assets/995147ea-341d-4523-b13f-325b30fd45f4)  

Upon closer inspection, we can see that the Korean localization files are structured the exact same way:

![The it-IT and ko-KR folders contain the same files.](https://github.com/user-attachments/assets/e3875bf7-8f0b-4b2b-a239-1bc8edf3a0f6)  

And their contents as well:

![The files are internally structured the same as well.](https://github.com/user-attachments/assets/2d21961a-721d-4ccf-bbab-d18f756c4eae)  

And yes, it _just works._

<p align="center">
 <img src="https://github.com/user-attachments/assets/a4537184-7d7a-4c21-854d-67a071484152" alt="Terramon's Pokédex UI is seen using Korean localization in-game." width="600" height="520"/>
</p>

## Conclusion

To recap, simply add the localization files needed (using the language code you want), and now, those localizations will work for whoever uses the correct language option from Localization Plus' language menu.
