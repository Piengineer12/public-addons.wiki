**This wiki isn't finished yet, but I'm trying my best!**

[CCVCCM](https://github.com/Piengineer12/public-addons/tree/ccvccm/ccvccm) is an addon made to ease the creation of user configuration panels.

CCVCCM adds a window that can be invoked with the `ccvccm_open` ConCommand. Users are able to add tabs, categories, text and ConVar controls of nearly every type within user-created root tabs inside the window, as well as save and load the layouts of their user-created root tabs. This lessens the need to trawl through the spawnmenu's menus just to change the value of a single option.

This wiki is based on information from https://github.com/Piengineer12/public-addons/blob/ccvccm/ccvccm/media/ccvccm_notes.md

# Why not the spawnmenu?
The spawnmenu's [DForm](https://wiki.facepunch.com/gmod/DForm), while normally relegated for showing these variables to the user, is only available in Sandbox and can't appropriately handle list-type inputs by itself. A list of blacklisted classes for example can easily exceed hundreds of items, which would be horrible if a simple [TextEntry](https://wiki.facepunch.com/gmod/DForm:TextEntry) is used. However, implementing a window or panel just to allow easy input of such a list can take dozens of hours away from development time, not to mention that ConVars have a rather low character limit for string variables.

CCVCCM's API allows addon developers to add controls to this window without having to write out hundred of lines of UI code that would also work outside of Sandbox. This window can support simple controls such as boolean ConVars, all the way up to complex data structures such as loot tables. If desired, ConVars can also be automatically generated via CCVCCM.

# The `CCVCCM` class
This Lua table is instantiated during Lua initialization. It will not exist until `autorun/ccvccm_load.lua` is called. If you want to call any CCVCCM functions, make sure to do it with the specially made `CCVCCMRun` hook - any functions attached to the hook will run right after CCVCCM fully initializes.