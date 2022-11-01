# Introduction
ARCropolis 3.9.0 introduces the ability to load and patch motion_list.bin files in a similar manner to prcx/prcxml in the format of a `motdiff` file. Using a `motdiff` patch will patch the motion_list.bin during runtime, in turn allowing the user to have multiple edits to a particular motion_list.bin file, should they feel like doing so. Like prcx/prcxml, `motdiff` files are not detected by ARC's conflict system. 
# Process
The process requires yamlist.exe, which can be found [here](https://github.com/ultimate-research/motion_lib/releases). It can also be installed directly to cargo using the command `cargo install yamlist`. 
It is also required to have a vanilla motion_list.bin along with the modified file. Be sure the names of the files are different as well.

Place all three files within the same directory and open Command Prompt. Afterwards, enter the following command:
```
yamlist diff <base motion_list>.bin <modified motion_list>.bin -o motion_list.motdiff
```
If done correctly, `motionlist.motdiff` should appear in the same folder.
The file should appear in the same folder directory, and you can place this file as if it were a motion_list.bin file.