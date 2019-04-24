# BL2 Reborn Game Setup Guide

_The following are instructions on how to hex edit your game to play after the newest borderlands 2 update._

_NOTE: **DO NOT USE BLCMM TO HEX EDIT**. DO NOT USE IT TO SETUP GAME FILES FOR MODS. DO NOT USE IT FOR ANYTHING OTHER THAN WHAT WILL BE OUTLINED IN THIS GUIDE. DONT TOUCH IT. DONT OPEN IT. DONT EVEN LOOK AT IT UNTIL THIS GUIDE LITERALLY TELLS YOU TO USE IT_

STEP 1
-------
The first thing you need to do is download the hex multitool. WE HAVE LINKED THE EXACT VERSION YOU NEED HERE. 
[Hex Multitool v1.25](https://github.com/c0dycode/Borderlands-Hex-Multitool/blob/master/BL%20Hex-Multitool%20.NET%204.5.zip?raw=true)

Unzip the ENTIRE zip folder anywhere, and run hex multitool. **IF YOU DO NOT HAVE VERSION 1.25 - STOP HERE**. YOU DIDNT DOWNLOAD THE HEX MULTITOOL IN THE URL ABOVE. GO BACK AND TRY AGAIN. You CANNOT use it unless its 1.25. No exceptions. Stop here if its not that and download the proper tool. 

You then need to set the filepath to your borderlands2.exe (.\steam\steamapps\common\borderlands2\binaries\win32). If prompted, apply the console patch. Once that's done, set your console key to F9. Don't change it to anything else unless you know what you are doing. Make it F9. Lastly, disable sanity check. ONLY when you've done all of these steps do you click apply.  Reference the picture linked below. 

![](https://i.imgur.com/r2HN3NW.png)

STEP 2
-------
[Download BL2 Reborn off the nexus]( https://www.nexusmods.com/borderlands2/mods/115?tab=description). Place bl2reborn.txt in your Borderlands 2 binaries folder. Reference the picture below. IT CANNOT BE ANYWHERE ELSE OTHER THAN THE BORDERLANDS 2 BINARIES FOLDER.

 ![](https://i.imgur.com/JoPHYZM.png)

STEP 3
-------
Open BLCMM. DO NOT TRY TO HEX EDIT WITH BLCMM. DO NOT TRY TO SETUP GAME FILES FOR MODS. Open bl2reborn.txt that is in your binaries. Do so by by clicking on File in the top left and then open. You can make any changes you want to make to the mod, such as picking optionals, enabling BAR, etc. MAKE SURE YOU SAVE WHEN YOU ARE DONE IF YOU ARE MAKING CHANGES. 
If you do not have it already [you can download it here.]( https://github.com/BLCM/BLCMods/wiki/Borderlands-Community-Mod-Manager).

STEP 4
-------
Launch Borderlands 2. When you are at the character select screen (BE SURE TO BE CONNECTED TO SHIFT FIRST), wait 5-10 seconds then press F9. This WILL bring up your console. Then type

 `exec bl2reborn.txt`

You should get 2 lines of chat in your game saying Running BL2 Reborn 1.4  etc. 

![](https://i.imgur.com/JiYaXRD.jpg)
-------------------------------------------------------------------

# POTENTIAL ISSUES SINCE UPDATE

* If you're game has crashed, whether fatal error 0x0 or other such crashes, verify integrity of files through steam by Right clicking Borderlands 2 and verifying file integrity. You will then need to repeat Step 1's hex edit process. 

* If you are getting Transient Transient.SparkService 6 error, look at the FAQ section on the discord channel. 

* If you are seeing Say: Exec BL2Reborn.txt in the chat, you did not properly hex edit your game, are using an older version of the tool, or have not followed the instructions properly. Repeat step 1.

* If you when you type exec Bl2reborn.txt and no errors or issues above are displayed, your Hex didnt stick for whatever reasons, just redo it with Hex Multitool and click yes when it ask for backup.

* If all your guns have a black appearance (all the materials of your guns, shields, grenades, relics, etc) there's a potential issue in one of your .ini files. You need to go in your documents folder and ultimately remove your ini files related to Borderlands 2. You can locate where they would be here: `Documents\My games\Borderlands 2\WillowGame\Config` Once that is done, you'll need to launch your game to generate new .ini text files and then re-hex your game from step 1. 