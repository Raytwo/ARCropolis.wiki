# New Features
* Integrated mod manager (Arcadia)
* One slot mods (see Beta Issues below)
* New file discovery system

# Beta Issues
## Characters that will not function with any mods installed (Infinite Load)
* Dr.Mario
* Jigglypuff
* Joker
* Lucario
* Mario
* Pichu
* Pyra/Mythra (possibly due to def_light_004_prm_nutexb being shared between body and sword folder)
* Shulk

These characters will still function if no mods are installed.


## Numdlb/Nusrcmdlb conflict (Infinite Load)
Currently it's a known issue that numdlb/nusrcmdlb conflict or are not sharing properly with certain characters. This is currently known to affect
* Bayonetta
* Byleth
* Cloud
* Corrin (Kamui)
* Ike
* Link
* Olimar/Alph (Pikmin)
* Piranha Plant (Packun)
* Robin (Reflet)
* Wario
* Wiifit

If any model edits are placed on these characters they will infinitely load. This can be avoided by playing with both sets of models in the same match. (ex Male and Female Corrin, AC and Soldier Cloud, Male and Female wii fit etc) There is no known solution to this at the time.

## numdlb/nusrcmdlb not shared, numshb is shared, but requires c00 to load into matches; infinite load if picked solo
* Captain Falcon
* Squirtle
* Ivysaur
* Charizard


## Source Slots unable to be unshared
All characters have a source slot from which the rest of the alts draw their files from. These files are unable to be unshared, so the current code does not affect them. Note that not all source slots are known, a small list is below.
* Banjo c01
* Bowser (koopa)-C02
* Byleth(master)-Male slot C06
* Captain Falcon-C03
* Chrom-C01
* Ganon-C06
* Ken-C04
* Ike-C00 for young,C07 for adult
* Incineroar(gaegaen)-c02
* Joker-C00
* Krool-C00
* Link-C01?
* Luigi-C00
* Min Min-c02
* Megaman(rockman)-C02
* Mewtwo-C02
* Palutena-C05
* Peach-C00 & C01
* Rob(robot)-C02
* Robin-C00 for male, C01 for female
* Roy-C01
* Ryu-C07
* Toon Link-C02
* Wario-classic c05
* Wiifit-C02 for Female,C03 for Male
* Wolf-C01
* Young Link-C01
* Zelda-C01

If you place a mod on the source slot, the other alts will have texture/model issues either having incorrect colors or appearing invisible. This can be resolved by dumping the characters C00 folder and merging it with the other slots. 

## Mods known to crash the game
Kalos City (Crashes on CSS)
https://gamebanana.com/maps/215661


## Mods known to Keep Smash From Loading at all
* HDR Soul Remix
* Training Modpack
* visualizer.nro (project starlight) 
* Voice mods that are named over each slot (ex vc_captain_c01, vc_captain_c02)






