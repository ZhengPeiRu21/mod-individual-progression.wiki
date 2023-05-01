**Update 2023-04-20**
This updates to the latest version of AzerothCore and all modules. In particular, this fixes a significant regression that caused Vanilla scaling adjustments to apply at full value to all characters less than level 60, rather than gradually from levels 11-60 as intended.

**Update 2023-04-05**
This updates to the latest version of AzerothCore and all modules. In particular are improvements to TBC content and Naxx 40.

**Update 2023-03-13**
This updates to the latest version of AzerothCore and all modules. Many thanks to @AlvinZhu for his many reported issues and submitted fixes!

**Update 2023-03-01**
This updates to the latest version of AzerothCore and all modules. Many issues are fixed, especially in TBC content. Please see changelogs for AzerothCore master and individual modules for specific details on what was fixed.

Like the previous release, this update introduces some additional config options. If you are updating from an older version, you may see some warning on server startup. These can be safely ignored, but if you would like to resolve them, please use the new config files from the release archive, or just put the correct new lines into your config files as explained in the warning message.

**Update 2023-01-31**
Happy Rabbit Year! This updates to the latest version of AzerothCore and all modules.

This version of the server uses a new version of map data. If you are updating from an older version, please ensure you have downloaded the latest map data as explained in the installation instructions.

This update introduces some additional config options. If you are updating from an older version, you may see some warning on server startup. These can be safely ignored, but if you would like to resolve them, please use the new config files from the release archive, or just put the correct new lines into your config files as explained in the warning message.

Please report any issues in the issue tracker to be fixed!

**Update 2022-11-23**
This updates to the latest version of AzerothCore and all modules, notably fixing an issue where 40-man Onyxia would summon whelps at the wrong level and was not skinnable to create the Onyxia Scale Cloak (thanks blazersrng for pointing out this issue!)

**Update 2022-10-24**
This updates to the latest version of AzerothCore and all modules. Please note that the some DBC files have been changed and need to be updated if updating an existing installation using Update.7z. To update your DBC files:
1. Download IndividualProgression [dbc.zip](https://github.com/ZhengPeiRu21/mod-individual-progression/raw/master/optional/dbc.zip)
2. Place the .dbc files from dbc.zip into the data/dbc directory, overwriting existing files
3. Place the .mpq files from dbc.zip into the Data directory of your WoW client

These steps are not necessary if you are performing a new installation.

**Update 2022-10-17**
This updates to the latest version of AzerothCore and all modules. The bug blocking the Challenge Modes module from working is resolved, so this feature can now be safely enabled. Please let me know if you see any issues!

**Update 2022-10-08**
Fixes an issue where the Death Knight starting progression level was incorrectly being applied to all classes, not just Death Knights. Please update!

**Update 2022-10-07**
This updates to the latest version of AzerothCore and all modules, including many spell bonus coefficients that were fixed in the latest AzerothCore. This fixes spells like Paladin's Judgement.

In addition, this release now includes the new [Challenge Modes](https://github.com/ZhengPeiRu21/mod-challenge-modes) module. This is disabled by default - enable it through the new config file in the configs/modules directory.

**Update 2022-10-02**
This updates to the latest version of AzerothCore and all modules, including fixing a bug where Blood Elf Warlocks were missing the quest to get their imps.
I have also added an optional download, ReenableQuestMarkers.7z. Quest markers are disabled by default in the repack because they were not part of the game until 3.2, so quests were not designed with them and this is the more authentic experience, but many players still miss them; extract this 7z file to your repack directory and run add_quest_markers.bat to re-enable the quest markers. The included .sql files and the .bat file can be deleted once the update is complete. In the future, I will add this as a config option.

**Update 2022-09-28**
In addition to updating to the latest version of AzerothCore and all modules, this update addresses a crash when speaking with the Reagent Banker or Transmog NPCs.