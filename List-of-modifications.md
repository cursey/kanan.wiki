The following contains a list of modifications provided with kanan along with their respective name and what each of them does.

All the modifications can be found in the `./scripts/` directory, and you can disable them by either adding ".disabled" as a suffix to the respective file's name (`FreeZoom.js` > `FreeZoom.disabled.js`) in the `./scripts/` directory, or add the file name (`BitmapFont.js` for example) to `disabled.txt` in the main directory.

Scripts disabled by default are in italic font.

#### [AlwaysTransCollectMode.js](/cursey/kanan/blob/master/scripts/AlwaysTransCollectMode.js) <br/>Created by [@Rydian](https://github.com/Rydian)

<img align="right" src="http://i.imgur.com/GjeOSsv.png">
The skill Transformation Mastery comes with a collection journal in your character menu, and inside of it is a Collect Mode button. By clicking that button, while holding down ALT enemies will now display additional information regarding their transformation collection status. However, this setting is not saved. It will reset after changing channels or logging out. 

This modification ensures Collect Mode will always be enabled.

#### [AutoSetMTU.js](/cursey/kanan/blob/master/scripts/AutoSetMTU.js) <br/>Created by [@cursey](https://github.com/cursey) and [@Aahzmandius](https://github.com/Aahzmandius)

MTU, short for maximum transmission unit, is the cap of how big a packet can be sent through the internet. The bigger the packet, the longer it takes to send, and as the opposite would imply, a shorter packet would send quicker. Since Mabinogi doesn't make use of big packets, having the MTU set on high (1500 by the default) would be considered a waste. 

This modification reduces the MTU value (386, as low as we can go) used by Mabinogi. The packets will much shorter, take shorter time to send to the server, and as a result reduce latency ("lag") between the client and server.

#### [BitmapFont.js](/cursey/kanan/blob/master/scripts/BitmapFont.js) <br/>Created by [@Blade3575](https://github.com/Blade3575)

<img align="right" src="http://i.imgur.com/03eFcFg.png">
Originally in foreign versions of Mabinogi throughout 2003 to 2011, bitmap font was used to render text on the Mabinogi client. It never made it to the North America service of the game with the exception of modding. This was disabled during the Grandmaster update (Generation 16) with a user interface renewal update. 

This modification enables bitmap font, and overrides every text into it.

#### [BorderlessWindowedMode.js](/cursey/kanan/blob/master/scripts/BorderlessWindowedMode.js) <br/>Created by [@cursey](https://github.com/cursey) & improved by [@Warsen](https://github.com/Warsen)

<img align="right" src="http://i.imgur.com/VmGse8O.png">
<img align="right" src="http://i.imgur.com/OkhRp4M.png">
This file is not a modification, but a script that places Mabinogi in borderless windowed mode. The window of Mabinogi will stretch out to completely fill the screen up until the taskbar, and it will also hide away the border of the window. Note that you must be on windowed mode for this to apply correctly, not full screen.

#### [ChatAllowSameMsg.js](/cursey/kanan/blob/master/scripts/ChatAllowSameMsg.js) <br/>Created by [@cursey](https://github.com/cursey)

<img align="right" src="http://i.imgur.com/CKUFMuF.png">
While talking in chat, sending a message with repeated characters from the previous message will stop the message by being sent and notify you about it with the message "Skipped repeated messages for network stability.".

This modification disables this feature from triggering.

#### [ChatNoRateLimit.js](/cursey/kanan/blob/master/scripts/ChatNoRateLimit.js) <br/>Created by [@cursey](https://github.com/cursey)

<img align="right" src="http://i.imgur.com/ccWMoou.png">
While talking in chat, sending multiple messages (regardless if they are similar or not) in a short span of time will block you from chatting for a new seconds, and will notify you about with the message "You cannot enter multiple messages so quickly. Please wait a moment and try again.".

This modification disables this feature from triggering.

#### [ChatToMiniGamers.js](/cursey/kanan/blob/master/scripts/ChatToMiniGamers.js) <br/>Created by [@cursey](https://github.com/cursey)

<img align="right" src="http://i.imgur.com/0Q3UGxq.png">
Players who participate in a mafia party minigame become unavailable for chatting through the friends list messenger.

This modification allows you to open a conversation window with them regardless if they are in a minigame.

#### [ColorAltText.js](/cursey/kanan/blob/master/scripts/ColorAltText.js) <br/>Created by [@cursey](https://github.com/cursey)

<img align="right" src="http://i.imgur.com/FGNjk38.png">
<img align="right" src="http://i.imgur.com/jMeYeRz.png">
While holding down ALT, other entities are represented with the color of dark blue. This color is visibly hard to see in dark areas of the game.

This modification overrides that color with a bright shade of white (#FFFFFF).

#### [Defaults.js](/cursey/kanan/blob/master/scripts/Defaults.js) <br/>Created by [@cursey](https://github.com/cursey)

This file is not a modification, but a script that is prepended to every script ran by kanan. It is a requirement to launch scripts and as such should not be disabled.

#### [devCATEffects.js](/cursey/kanan/blob/master/scripts/devCATEffects.js) <br/>Created by [@Rydian](https://github.com/Rydian)

<img align="right" src="http://i.imgur.com/agJRqJC.png">
Within the game files, there is special title called "devCAT" which only employees of devCAT (the development team behind Mabinogi) may attain. This title unlocks various features used by the employees for testing and moderation purposes. While some of these features are not available to be used (such as GM Panel) due to a server check on the account authority level, some client-sided features become enabled by just "pretending" to have the title equipped on our own client.

These are the known features while assuming the devCAT status:
* Current and maximum HP values are displayed underneath HP bars of entities while holding down ALT. <img align="right" src="http://i.imgur.com/Iem4o47.png">
* Right clicking items and entities allows you to copy their itemdb.xml or race.xml identity code, respectively.
* Item tooltips will display their itemdb.xml identity code, and will also display their sharing status, on wether they can be traded, stored in the bank, etc.
* The talent window will display talent debug information, including total experience in each talent, current talent title, and current grandmaster talent.
* Removal of anti-spam measures while chatting, similar to what `ChatAllowSameMsg.js` and `ChatNoRateLimit.js` does.
* Homestead renaming feature becomes available on the homestead window (Not available through normal gameplay means, please proceed with caution).

#### [DisableNagle.js](/cursey/kanan/blob/master/scripts/DisableNagle.js) <br/>Created by [@cursey](https://github.com/cursey)

John Nagle, once created an algorithm named Nagle's algorithm that improves the efficiency of TCP/IP by combining packets and sending them at once as opposed to one by one in order to reduce wasted transmits. However, when it comes to online gaming, this algorithm will hit negatively, packets will take longer to send, and as a result, the user will experience slower gameplay functionality, most commonly known by players as "lag".

This file is not a modification, but a script that disables Nagle's algorithm in Mabinogi, and as such will reduce latency ("lag") if it was not already disabled.

#### [DisableScreenFlash.js](/cursey/kanan/blob/master/scripts/DisableScreenFlash.js) <br/>Created by Step29

While loading or executing the following skills, a white screen flash will occur:
* Charging Strike
* Shuriken Charge
* Meteor Strike
* Thunder
* Critical Hit

This modification will disable that screen flash from occurring.

#### [DLLLoader.js](/cursey/kanan/blob/master/scripts/DLLLoader.js) <br/>Created by [@cursey](https://github.com/cursey)

This file is not a modification, but a script that provides the injection of a .DLL file onto the Mabinogi client.exe. You can use this script to load other utilities that use the .DLL extension.

#### [DontTargetNPCs.js](/cursey/kanan/blob/master/scripts/DontTargetNPCs.js) <br/>Created by [@cursey](https://github.com/cursey)

<img align="right" src="http://i.imgur.com/qbM14aw.png">
While holding down CTRL, entities close to the mouse cursor will be selected for conversation or battle depending on their interaction with the player.

This modification will disable NPCs from being selected, and only enemies will now be selectable.

#### [DungeonMapResize.js](/cursey/kanan/blob/master/scripts/DungeonMapResize.js) <br/>Created by Step29

<img align="right" src="http://i.imgur.com/yPFNMWT.png">
The map of Mabinogi has multiple configurations, one of them being resizing the map. However, while inside of a dungeon, this option will become disabled and the map's size can no longer be adjusted.

This modification will enable resizing the map regardless if inside of a dungeon or not.

#### [ElfLagFix.js](/cursey/kanan/blob/master/scripts/ElfLagFix.js) <br/>Created by [@Blade3575](https://github.com/Blade3575)

Players with higher than moderate latency (100ms and above) will encounter a freeze issue while using the skill Ranged Attack on an Elf character. The character will be momentarily frozen in place, unable to execute any actions as the world around them still runs normally. This issue is known by players as "elf lag", more information regarding the topic can be found [here](http://mabination.com/threads/86509-quot-Elf-Lag-quot).

This modification will replace the way Ranged Attack works with another form, and as such fix the issue.

#### [EnableFFSA.js](/cursey/kanan/blob/master/scripts/EnableFFSA.js) <br/>Created by [@cursey](https://github.com/cursey)

<img align="right" src="http://i.imgur.com/TBC9N1G.png">
<img align="right" src="http://i.imgur.com/wzdkLN3.png">
In the Options menu, within the video tab, there is an option labeled as Full-screen Anti-aliasing. Such as the name implies, it enables anti-aliasing while rendering objects and entities, smoothing out their edges to get a better graphical feeling. On the right side here, you can see an in-game example, notice the collar of  the shirt. You can learn more about anti-aliasing [here](https://blog.codinghorror.com/fast-approximate-anti-aliasing-fxaa/). By default, this option is faded out, with no possible way of clicking or toggling it.

This modification removes the fade, allowing you to click and adjust anti-aliasing to your preferred choice.

#### [EnableInterfaceWhileDead.js](/cursey/kanan/blob/master/scripts/EnableInterfaceWhileDead.js) <br/>Created by [@cursey](https://github.com/cursey)

<img align="right" src="http://i.imgur.com/AcX7wZo.png">
<img align="right" src="http://i.imgur.com/loHEED7.png">
While the player character is in an unconscious status (dead!), they can no longer use various features of the user interface, such as inventory, options, etc. Their only option is to choose a revival method.

This modification removes those limitations, allowing you to access every bit of the user interface while dead. A convenient usage of this modification is to buy Nao Soul Stone through the Cash Shop and withdraw them, should one run out of options.

#### [EnableMultiClient.js](/cursey/kanan/blob/master/scripts/EnableMultiClient.js) <br/>Created by [@cursey](https://github.com/cursey)

<img align="right" src="http://i.imgur.com/ivSjg43.png">
By default, the users can only run no more than one instance of the Mabinogi client. Assuming you somehow managed to get past Mabinogi's launcher "Either Mabinogi is running, or the same launcher. Please check and try again." error message while opening the launcher, another error message will stop you on your way from opening another client, "Another Mabinogi Client is already running." 

This file is not a modification, but a script that is will bypass that error message, and allow the executing of another Mabinogi client.

Take note you will still need another method to launch the client as Mabinogi's launcher still checks if client.exe is running, few of these methods include:
* `kanan auto start.bat`, provided with kanan. This requires modifying the contents of `directory.txt` with the installed path of Mabinogi.
* Modified `client.exe` shortcut. Right click `client.exe` in the Mabinogi directory, send shortcut to desktop and add `code:1622 ver:143 logip:208.85.109.35 logport:11000 chatip:208.85.109.37 chatport:8002 setting:"file://data/features.xml=Regular, USA"` at the end of the line of the target line.
* `MabiDirectLaunch.exe`, provided with UOTiara.
* Modified `Mabinogi.exe`, can be found online through Google (scan beforehand and proceed with caution).

#### [FOVChange.js](/cursey/kanan/blob/master/scripts/FOVChange.js) <br/>Created by [@Rydian](https://github.com/Rydian)

FOV, short for Field of View or Field of Vision determines how much is observable around the player's point of view. _Not_ to be confused with `RenderDistance.js`, which increases the range of vision ranged in the distance. You can learn more about FOV [here](https://en.wikipedia.org/wiki/Field_of_view_in_video_games). Strangely enough, reducing the FOV in Mabinogi actually does what would be in other video games increasing the FOV. By default, Mabinogi's FOV is set to 180. 

This modification reduces the FOV to 120 and as a result increases the observable surronding of the player to provide a better 3D feel. Inside the script, there are examples of other FOV settings, and you can modify the value should you want a different FOV.

#### [FarAltText.js](/cursey/kanan/blob/master/scripts/FarAltText.js) <br/>Created by [@cursey](https://github.com/cursey)

While holding down ALT, entities surrounding the player character will appear with their given name and HP bar (and HP value, if you have `devCATEffects.js` enabled), but only up to the range of 3000. To add perspective, the range of vision is 5000 to 15000 depending on configuration.

This modification removes the limit of 3000, and instead loads any visible entity's information regardless of their distance from the player.

#### [FreeIndoorCamera.js](/cursey/kanan/blob/master/scripts/FreeIndoorCamera.js) <br/>Created by Step29

While inside indoor locations such as Dunbarton's clothing store, or Tir Chornail's general shop, the camera will be angled in place and be locked at that position.

This modification disables that camera lock, allowing you to move the camera around indoor as you please.

#### [FreeZoom.js](/cursey/kanan/blob/master/scripts/FreeZoom.js) <br/>Created by [@cursey](https://github.com/cursey)

There is a limitation when you zoom in and out with the mouse scroll wheel. This limitation caps at 500 and 3000 respectively, and you will not be able to go beyond those.

This modification removes the zooming limitation, allowing you to zoom out as far out as you desire. If you happened to scroll out too much (just for being anarchist), you can open the Options menu to reset back to the default zoom value.

#### [FreezeTimeOfDay.js](/cursey/kanan/blob/master/scripts/FreezeTimeOfDay.js) <br/>Created by [@cursey](https://github.com/cursey)

Time flows every second in Mabinogi, and it can be very immersive, but sometimes this feature can cause nuisance as it makes certain things such as enemies and items are hard to see in the dark.

This modification freezes time completely, and sets it to 12:00 PM, right at noon. Should you want to, inside the script you can modify the value to any hour you want to freeze time at. Take note, the value should be decimal in 24-hours mode. (9 PM = 21.0, 3 AM = 3.0, etc)

#### [GlobalHeightOverride.js](/cursey/kanan/blob/master/scripts/GlobalHeightOverride.js) <br/>Created by [@Rydian](https://github.com/Rydian)

Regardless if they are a player, a pet, an enemy, or a NPC, every character on Mabinogi has an age, and every week on Samhain players and pets age by one year.

This modification breaks this feature, and overrides every entity's age to a Tin Potion's height. Should you want to, inside the script you can modify the value to the desired age (or more accurately, height) you want. Examples are provided inside the script.

#### [HideMainTitle.js](/cursey/kanan/blob/master/scripts/HideMainTitle.js) <br/>Created by [@Rydian](https://github.com/Rydian)

Titles next to player names are there to represent accomplishments, stat choice, or just cosmetic choice, but to some other players, it is nothing but cluster that distracts from the reason you looked there in the first place, the player's name.

This modification hides all titles of every entity. There are some drawbacks provided with it, such as being unable to tell your own title should you forget it, and spotting "the Ancient" enemies via name.

#### [HideNPCCurtains.js](/cursey/kanan/blob/master/scripts/HideNPCCurtains.js) <br/>Created by Step29

While talking to NPCs, or while viewing cutscenes, at the top and the bottom of the screen two black border "curtains" will appear to provide a more cinematic look. 

This modification removes those curtains.

#### _[HideObjects.js](/cursey/kanan/blob/master/scripts/HideObjects.js)_ <br/>Created by [@Poshwosh](https://github.com/Poshwosh)

Objects such as houses, trees and signs are part of the game's graphical features, but the more you render on your screen, the less frames per second your machine will be able to maintain. Weaker machines, such as laptops or low-end personal computers will only be able to render as much before low FPS starts to occur, and eventually freezes. Specifically speaking, Tara.

This modification disables all objects from loading, and as a result drastically increases FPS should you be starving for some.

_Disabled by default:_ Unnecessary for common machines, provides more nuisance than help if FPS is at a good spot.

#### [HideSecondTitle.js](/cursey/kanan/blob/master/scripts/HideSecondTitle.js) <br/>Created by Step29

Similar in reasoning to HideMainTitle.js, only that instead it disables the graphical icons on the right side of a player's name known as secondary titles.

#### [HotkeyAnyItem.js](/cursey/kanan/blob/master/scripts/HotkeyAnyItem.js) <br/>Created by Unknown

By default, players may place any skill or action onto the hotkey bar, and should they want, they may hotkey potions as well.

This modification takes a step forward and allows not just potions to be placed in the hotkey bar, but any sort of item with a "Use" option. As a result, you will be able to hotkey Wings of a Goddess, Holy Water of Lymilark, or even regular Phoenix Feather and Party Phoenix Feather in two different hotkeys.

...

#### [PersistentHideInterface.js](/cursey/kanan/blob/master/scripts/PersistentHideInterface.js) <br/>Created by [@Rydian](https://github.com/Rydian)

While in hiding the interface (Default key: /), using Fighter-related skills will unintentionally trigger the user interface to reveal itself again. This might cause inconvenience while video recording and fighting at the same time.

This modification disables this user interface trigger from happening. 