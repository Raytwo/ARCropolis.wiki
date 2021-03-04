## What are the differences between a Workspace and a Modpack

#### Modpack
A group of mods you can toggle on and off in ``sd:/ultimate/umm`` or ``rom:/arc/``.
#### Workspace
The ``/umm`` and ``/arc`` directory themselves.

Changing your workspace means you swap these directories by different ones.  
Tools such as [Quasar](https://github.com/Mowjoh/Quasar) can build workspaces for you so you can have multiple sets of modpacks ready on the go.

## How can I use this on Yuzu/Ryujinx?
You can't. I have no plans to work on emulator support, as I find it hard enough to work on Switch hardware without having to deal with emulators having their own bunch of issues on the side.

However, [Shadòw](https://github.com/shadowninja108) (Skyline's creator and maintainer), has been working on adding support for Ryujinx.

## Can my Switch get banned if I use ARCropolis?

Nintendo could definitely try to stop ARCropolis and its users if they wanted to, but nothing has happened yet.  
I think this is in part because we do not try to tamper with the online experience of Smash and so I'd like people to behave accordingly when using it online.  
Don't make Sakurai-san angry, please.

### The general consensus is:
* Do not mod files that can give you some form of advantage online (parameter tweaks, movesets, ...)
* Do not have weird online activity (Playing Giga Bowser in public arenas or quickplay, ...)

People usually refer to their mods as ``wifi safe``. However, **always** think for yourself and do not take things as face value.  
In the end there is no way to answer to this question with certainty, but behave properly online and you'll be fine. The chances of getting banned are extremely slim and virtually never happened so far.  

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