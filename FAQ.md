## What kind information does ARCropolis sendwhen connected online? (Auto-updater, ...)
None at all! While the version of your current ARCropolis is sent to the update server on boot, it isn't stored.  
If it were to change for some reasons (probably usage statistics), it will be opt-in and disabled by default.

## Will it break with future Smash updates?
In theory, no. ARCropolis has been made version agnostic since version ``0.9.5``.  
However, something can still happen if the code changes too much and there isn't much that can do about it except for manually updating the code.

## When is support for "one-slot" mods coming back? The are plenty of "fake one-slot" mods out there
**Short reply**:  
When it's ready.

**Longer reply**:  
Supporting "one-slot" mods is pretty much the equivalent of adding files to the game.  
While making a one-off case to prove that it is doable is possible, adapting the inner workings of ARCropolis to support it as well as moving things around in a massive table of files is quite a lot of work. Support is slowly being worked on, but no ETA can be given.

Do note that all "one-slot" mods that are already out there were made despite multiple warnings that the feature was actually a bug and would eventually be fixed.