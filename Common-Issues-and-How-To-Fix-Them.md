# After booting smash the game infinitely loads
It's likely the update server is down. When this happens, Acropolis waits a long time for an update to come that never does. There are two solutions to this.

1. Disconnect from Wifi/enable airplane mode. 
2. Navigate to /atmosphere/contents/01006A800016E000/romfs and edit arcropolis.toml using notepad or your favorite text editor. Set the server IP to "0.0.0.0" An example is provided below 

![update](https://i.imgur.com/3PlBZC8.png)

Please see the [configuration](https://github.com/Raytwo/ARCropolis/wiki/Configuration) page for more details.

# I've installed a mod, but it doesn't show up in-game. 
Most likely your filepath for your mod isn't correct. Your filepath MUST match the path exactly to the data.arc. You cannot put a folder with a mod name into another folder with a name that does not match the arc filepath.  
Example file path
/ultimate/mods/foldernameofmysmashmod/


# I'm experiencing slowness/freezes in game.
It's likely your SD card is formatted to exfat instead of fat32. exfat is known to cause issues/file corruption

# After installing a texture/model mod, my skin alts are messed up/Invisible
## Acropolis 1.05
This is because smash has files that are shared between slots. By modifying files on one alt, all alts that share that file will be replaced. This can be resolved by installing recolors of that skin. If no recolors exist, the mod is not currently supported in the current stable version of Acropolis.

## Acropolis 2.00 Beta
All characters have a source slot from which the rest of the alts draw their files from. These files are unable to be unshared, so the current code does not affect them. If you place a mod on the source slot, the other alts will have texture/model issues either having incorrect colors or appearing invisible. This can be resolved by dumping the characters C00 "body" folder and merging it with the other slots "body" folders Please see the [beta](https://github.com/Raytwo/ARCropolis/wiki/Arcropolis-Beta-2.0.0) page for more details about unsharing issues.

# After installing tons of mods I can't boot smash/getting freezes/having general instability
If you've tried everything else on this list, it's likely one of your mods is having issues. You may need to disable all your mods and enable them one by one to determine which one is causing issues. This can be done easily with the standalone arcadia mod manager or by using the built in [mod manager](https://github.com/Raytwo/ARCropolis/wiki/Mod-manager)

