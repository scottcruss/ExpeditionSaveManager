# The new Peak v3.2.0 update:

*Expedition Save Manager 2:
- Updated to support Peak v3.2.0 Biome/Variant levels.
- Enhanced matching for Biome/Variants.

- Full support of Peak v3 crossplay.
- New in game Swap players and player items feature added.
- New swap Biome variants while loading saved run.
- New Run timer display added.
- Usage Stats added.

*TrueFinalAscent mod
- Full of support for TrueFinalAscent mod added!
- Directly save and load all TFA runs.
- Full support of Apocalypse mod saving and restoring for regular Peak and TFA runs.
- Daily Runs: save at any time.
    Practice Daily Runs at any time once saved. (Leaderboard not supported)
    Daily Runs do not expire.
  
*Timeout (Multiplayer pause) works perfectly for all Biomes!
- Timeout is disabled during TFA Daily Runs automatically.

***

***
<img width="50%" alt="Image" src="https://github.com/user-attachments/assets/a0a2daec-d383-4e5b-ab8d-50eeaaa593a3" />

<p>

  
# ExpeditionSaveManager
<img width="200" align="left" alt="Image" src="https://github.com/user-attachments/assets/d62500e4-9227-4c02-b5cf-e72fb234d622" />

Peak v3 mod Expedition Save Manager and Timeout (Multiplayer Pause): 

Multiplayer load and save from any location! Stop and continue the game at any time. Complete state including player inventory and all world items saved and restored. Expeditions of saved files are grouped together to allow multiple Expeditions with different players on different days! 

Also includes a Timeout feature! (aka Multiplayer Pause)
</p>
<br clear="all">









***




***

***




***

***




***
# Expeditions Listing
Expeditions are grouped saved files.

<img width="800" alt="Expedition to load 2026-12-01 141717" src="https://github.com/user-attachments/assets/e603b26e-4984-40f9-adef-2228a62c2c9a" />

A new Expedition is created automatically when the first save occurs upon hosting a new game. All new saves will be saved to the Expedition when an Peak run is loaded or created. A new Expedition can be created at any time by starting a new game at the Kiosk from the Airport.

<img width="48" align="left" alt="Image" src="https://github.com/user-attachments/assets/6487da04-7e4f-4e69-b524-3074fe3106db" />
Right clicking an Expedition or clicking purple crayon allows adding a note to an Expedition.
<br clear="left" />


<img width="48" align="left" alt="Image" src="https://github.com/user-attachments/assets/43f8bab2-30ed-4c1f-8972-027b777d6dad" />
Clicking the Trashcan on the left deletes the entire Expedition including all saved files for that Expedition.
<br clear="left" />


***

# Saved Games

<img width="800" alt="save run to load 2026-12-01" src="https://github.com/user-attachments/assets/8f9832e7-5cfe-41d1-9e16-7978202759fe" />

There are 2 loading methods (Settings option). Fast Load (default) and Airport Kiosk mode. Airport Kiosk mode is a complete slower load that resets everything including luggage and Scout Statue Altar. Fast Load does not reset luggage or Scout Statue but is an incredibly faster load.  
Do not open any luggage during Fast Load until all players have connected or the luggage might not be accessible after all players sync.

Option for Host to select Biome/Variant when loading an old unsupported Biome group. Feature enabled in Load Settings. Changing Replacement Level Picked Automatically to Host Picks Replacement Level from List. Enhanced for better Variant matching.

<img width="400" alt="Screenshot 2026-12-20 113912" src="https://github.com/user-attachments/assets/65a5bae7-86d0-4cce-9f2c-682d889b6a5f" />

New added popup notifications when loading saved files.
<img width="800" alt="Image" src="https://github.com/user-attachments/assets/51994ca9-9c47-42c1-8f22-a466ea5c6cba" />
<img width="800" alt="Image" src="https://github.com/user-attachments/assets/7d5df4a7-d128-41eb-bcde-7802380c16bb" />

New added popup shows the players saved in the Expedition and if any players are missing.
<img width="800" alt="Image" src="https://github.com/user-attachments/assets/1c925146-54f9-4976-8cc1-8e8708c439f2" />


Return to Airport button to take all players back to Airport.

New option added to swap out any Biome Variants when loading a saved run.
Right click on any save or click the Biome icon to select a new Biome/Variant.

<img width="400" alt="Screenshot 2026-12-20 124341" src="https://github.com/user-attachments/assets/a7282541-8786-44ca-81f7-67bc9b505561" />

Correction feature button allows correcting game items offset that can occur on only older versions of Peak saves after a major Peak update. aka Apples or Coconuts floating in the air. When enabled this will fix all out of alignment objects. It does not impact new saved files. Correction should not need to be disabled at any time but added as a safe guard. It does not slow down the loading of saved games. This should allow pre update saves to continue to work until the peak is reached!

Autosave option and configurable interval. On by default for new installs. Incredibly fast!
Configurable from the Settings menu.

Save files are saved in the folder: PeakTSaves in the Peak folder. 
Configurable from BepInEx/config/com.scr.peakexpeditionsavemanager.cfg.
All save files are stored in json.

***
# TrueFinalAscent mod support added.
<img width="128" height="128" alt="truefinalascent-icon" src="https://github.com/user-attachments/assets/13a73161-06d9-44fc-87d7-1b8c3efa9cc5" />

Full support for TrueFinalAscent mod added.

TFA mod detection enabled.

Ability to save and load all TFA runs.
Load all TFA saves directly from the Airport or switch between saved runs without having to return to the Airport.

Apocalypse mode fully supported including for standard Peak runs. 
Saved runs can be overwritten at load to enable and disable Apocalypse.
All Apocalypse items and weather conditions saved and restored.

Timeout support added for TFA runs including Apocalypse with cycle timing restored and clock cycles restored.
Timeout is not supported and disabled automatically during Daily Runs.

Daily Runs can be saved at any time.
Once saved, Daily runs can be replayed and do not expire. (Not supported for Leaderboard)
Timeout is not supported during Daily Runs and disabled automatically.

***
# Timeout (aka Multiplayer Pause)

<img width="800" alt="Image" src="https://github.com/user-attachments/assets/09349302-cb35-4172-8d93-c277333f2d39" />
<img width="800" alt="Image" src="https://github.com/user-attachments/assets/107d7552-2f09-4a38-8948-8bf260297c30" />

Since pausing is not possible in multiplayer without all players having the mod, added a Timeout feature like a pause controlled by the Host. All players temporary transported and restricted to the prior campfire. Fog, Time, hunger, Day/Night clocks are all suspended during Timeout. When Timeout is ended, players are restored to prior location, state and environment is reset back to prior state. 
Timeout Host (Settings) controlled feature blocking accessing items at Campfire during Timeout is available.

***
Known issues:  
Only using Airport Kiosk Mode (Settings option) for loads completely resets the entire original state.
Fast Mode does not reset open luggage and Scout Statue states. Placed items like ropes, chains, shelf fungus, etc are not removed between fast loading saved files. 

Loading a Citadel biome while in the Void does not restore correctly. Going back to Airport first is required.

If a player or backpack glitches occur during Fast load, clicking 4 for backpack can reset player or loading the same saved game a 2nd time should correct issues.


***
*Manual Installation:
1. Download and install BepInEx.
2. Run Peak to Generate BepINEx plugins folder.  
---
3. Download ExpeditionSaveManager.
4. Open PEAK Installation: Steam -> PEAK -> Manage -> Browse Local Files
5. Goto BepInEx -> plugins folder.
6. Copy the scr.TSave.dll to the plugins folder ex: BepInEx/plugins/scr.TSave.dll
7. Run PEAK and Host Game.
8. Press ESC and there will be a new menu option below the Settings button called Expedition Save Manager.
***
*Report Bugs:
https://github.com/scottcruss/ExpeditionSaveManager/issues
***
*Comments and suggestions:
https://github.com/scottcruss/ExpeditionSaveManager/discussions
***
*Donations:
https://ko-fi.com/scottcruss
