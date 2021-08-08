## Explanations
ARCropolis makes use of a configuration file located at ``sd:/atmosphere/contents/01006A800016E000/romfs/arcropolis.toml``.  
This file can be opened with any text editor and is generated on first boot after installing ARCropolis.

## What each field does
### Infos
* ``version``
The latest version that used this configuration file. No point in changing it.
### Paths
* ``arc``  
The path used to locate files for the legacy method of patching. Defaults to ``rom:/arc``.
* ``umm``  
The path used to locate mods for the Ultimate Mod Manager method of patching. Defaults to ``sd:/ultimate/mods/``.
* ``extra_paths``  
Extra paths you can add that uses the Ultimate Mod Manager method of patching.
### Updater
* ``server_ip``  
The IP of the server where ARCropolis checks for updates. This can be set to ``0.0.0.0`` if you never want to check for updates.
* ``beta_updates``  
Used to opt-in for beta updates of ARCropolis. They usually are released shortly before an official release and are mostly to confirm everything is in working order.  
They sometimes provide preview features that are going to be implemented.
### Logger
* ``logger_level``  
Used to define the amount of logs you want to see with the File Logger feature. Defaults to ``Info``.  
The various levels are as such:
    * Off - Cut off all logs
    * Error - Only shows errors (this is currently unused as is no different from Off)
    * Warn - Warns you about some issues that are most likely not threatening to crash the game
    * Info - Default option, gives you warnings and mentions when a file is replaced
    * Debug - Unused so far
    * Trace - See every file being loaded by the game, replaced or not.
### Miscellaneous
* ``debug``  
Unused for the time being. Defaults to ``false``
* ``region``  
Due to complications in reading the region used by the game, you can specify your region in this field. Defaults to ``us_en``.  
All available region names: ``jp_ja``, ``us_en``, ``us_fr``, ``us_es``, ``eu_en``, ``eu_fr``, ``eu_es``, ``eu_de``, ``eu_nl``, ``eu_it``, ``eu_ru``, ``kr_ko``, ``zh_cn``, ``zh_tw``