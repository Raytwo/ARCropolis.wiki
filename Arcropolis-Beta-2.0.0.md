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
Currently it's a known issue that numdlb/nusrcmdlb conflict or are not unsharing properly with certain characters. Can work if an alt for said char is in play. This is currently known to affect
* Bayonetta
* Byleth
* Cloud
* Corrin (Kamui)
* Ike
* Kazuya (Demon)
* Link
* Olimar/Alph (Pikmin)
* Piranha Plant (Packun)
* Robin (Reflet)
* Wario
* WiiFit

If any model edits are placed on these characters they will infinitely load. This can be avoided by playing with both sets of models in the same match. (ex Male and Female Corrin, AC and Soldier Cloud, Male and Female wii fit etc) There is no known solution to this at the time.

## numdlb/nusrcmdlb not shared, numshb is shared, but requires c00 to load into matches; infinite load if picked solo
* Captain Falcon
* Squirtle
* Ivysaur
* Charizard


## Source Slots unable to be unshared
All characters have a source slot from which the rest of the alts draw their files from. These files are unable to be unshared, so the current code does not affect them. Note that not all source slots are known, a small list is below.
* Bayonetta - Works, read issue above/Slot c00 for Bayo2; Slot c01 for Bayo1
* Brave - Works/No source slot?
* Buddy - Works/Slot c01
* Captain - Works, read issue above/Slot c03
* Chrom - Works/Slot c01
* Cloud - Works, read issue above/Slot Unknown for Soldier, c05 for AC
* Daisy - Works/Slot c03
* Dedede - ????/Slot c02
* Demon - Works, read issue above/Slot Unknown
* Dolly - Works/Slot c04
* Donkey - Works/Slot c02
* Duckhunt - ????/Slot c00
* Edge - Works/Slot c03
* Eflame - Inf Load, read issue above/Slot c00
* Element - Works/No source slot?
* Elight - Inf Load, read issue above/Slot c03
* Falco - Works/Slot c00
* Fox - ????/Slot c00
* Gamewatch - ????/Slot c02
* Ganon - Works/Slot c06
* Gaegaen - Works/Slot c02
* Gekkouga - ????/Slot c01
* Ike - Works, read issue above/Slot c02 for young; c03 for Adult?
* Inkling - Works/No body source slot; Gun source slot c00
* Jack - Inf Load, read issue above/Slot c04
* Kamui - Works, read issue above/Slot c04 for Male; c05 for Female?
* Ken - Works/Slot c04
* Kirby - ????/Slot c00
* Koopa - Works/Slot c02
* KoopaG - Works/Slot Unknown
* Koopajr - ????/Slot c06
* Krool - Works/Slot c00
* Link - Works, read issue above/Slot c00 for Champion?; Slot c01 for Tunic
* Littlemac - Works/Slot c05
* Lucario - Inf Load, read issue above/Slot c02
* Lucas - Works/Slot c05
* Lucina - Works/Slot c06
* Luigi - Works/Slot c00
* Mario - Inf Load, read issue above/Slot c04
* Mariod - Inf Load, read issue above/Slot c01
* Marth - Works/Slot c00
* Master - Works, read issue above/Male Slot c06; Female Slot c07??
* Metaknight - Works/Slot c06
* Mewtwo - Works/Slot c02
* MiiGunner - Works/Slot Unknown
* Mii Swordsman - Works/Slot Unknown
* Murabito - Works/Slot Unknown for Male; Slot c01 for Female
* Nana - Works/Slot c01
* Ness - Works/Slot c04
* Packun - Works, read issue above/Slot c05
* Pacman - Works/Slot c03
* Palutena - Works/Slot c05
* Peach - Works/Slot c03
* Pfushigisoi - Works, read issue above/Slot c05
* Pichu - Inf Load, read issue above/Slot c03
* Pickel - ????/Slot c03
* Pikachu - Works/Slot c02
* Pikmin - Works, read issue above/Slot Unknown for Olimar;Slot c04 for Alph
* Pit - Works/Slot c04
* Pitb - Works/Slot c06
* Plizardon - Works, read issue above/Slot c01
* Popo - Works/Slot c06
* Ptrainer - Works/Male Slot c02;Female Slot c03
* Purin - Inf Load, read issue above/Slot c07 [rip rainbow puff mod]
* Pzenigame - Works; Requires c00 in match/Slot c01
* Reflet - Works, read issue above/Slot c06 for Male, c07 for Female
* Richter - Works/Slot c07
* Ridley - Works/Slot c06
* Robot - Works/Slot c02
* Rockman - Works/Slot c02
* Rosetta - ????/Slot c05
* Roy - Works/Slot c01
* Ryu - Works/Slot c07
* Samus - Works/Slot c00
* Samusd - ????/Slot c04
* Sheik - Works/Slot c00
* Shizue - Works/Slot c00
* Shulk - Inf Load, read issue above/Slot c04
* Simon - Works/Slot c06
* Snake - Works/Slot c06
* Sonic - Works/Slot c00
* Szerosuit - Works/Slot c00
* Tantan - Works/Slot c06
* Toonlink - Works/Slot c02
* Wario - Works, read issue above/Biker Slot c04; Classic Slot c05
* WiiFit - Works, read issue above/Slot c06 for Female, c07 for Male
* Wolf - Works/Slot c03
* Yoshi - Works/Slot c00
* Younglink - Works/c01
* Zelda - Works/Slot c01

If you place a mod on the source slot, the other alts will have texture/model issues either having incorrect colors or appearing invisible. This can be resolved by dumping the characters C00 folder and merging it with the other slots. 

## Mods known to crash the game
Kalos City (Crashes on CSS)
https://gamebanana.com/maps/215661


## Mods known to Keep Smash From Loading at all
* HDR Soul Remix
* Training Modpack
* visualizer.nro (project starlight) 
* Voice mods that are named over each slot (ex vc_captain_c01, vc_captain_c02)






