# New Features
* ARCadia-rs (thanks @Coolsonickirby!)
* File unsharing/one-slot support (thanks @blu-dev!)

# Improvements
* Improved file discovery code
* New and much clearer changelog window (thanks @Coolsonickirby!)
* Proper one slot support has been added (with a few exceptions)
* ARCropolis 2.0.0-beta5: Blacklisted fighter/pacman/model/firehydrant/c00/firehydrant.lvd and fighter/pickel/model/forge/c00/forge.lvd to prevent crashes with those files.
* Voice one-slots are now automatically performed. Please make sure to include either a modded or vanilla NUS3BANK file with your audio mods. Thanks to @ClaudevonRiegan for helping me figure this out!

# Changes since last beta
* Animation unsharing is properly supported.
* Weapon unsharing is properly supported.
* No more infinite loads (with what has been tested so far).
* Voice mods have one-slot behavior. Requires nus3bank files to work properly.


## Beta Issues
# Characters that will still function, but submodel not show up.
* Joker - Using a mod over Morgana can make the Morgana invisible on other slots. Works fine if only Morgana has a mod on c07, which then is shared to all slots; mods on other slots causes them to be invisible.

# Voice/sfx files that can't be unshared
* Ike (will share even if there's no nus3bank on unmodded slot, but will work fine if a nus3bank is added. 
Example: Play c03 with no voice mod, but c01 has voice mod, it'll take it from that slot until c03 has a nus3bank)
* Joker's Result Screen (vc_jack_result)


## Chars known to crash the game
* Dark Samus - Is playable, but causes game to crash on trying to load result screen on win. Fine on match quit.
* Squirtle - Crashes when playing All Star mode of Mob Smash and spirt battles.
* Shulk - Is playable, but any numshb mods on c00 causes a crash if selected.


## Mods known to keep Smash from loading at all
Unknown


## Beta-6 issues 
* Custom music doesn't play properly