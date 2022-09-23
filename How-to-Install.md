# How to Install

This is an AzerothCore module. It is installed through the same method as other AzerothCore modules.
1. Download the project repo either by:
a. Using Git (`git clone https://github.com/ZhengPeiRu21/mod-individual-progression.git`)
b. Clicking Code->Download Zip in GitHub UI

2. Place the project module folder (mod-individual-progression) in your AzerothCore modules folder. The folder must be named exactly `mod-individual-progression`. Ensure that `-master` is _not_ on the end of the folder name! It is added by GitHub when downloading the ZIP and must be removed. The final structure should look like (AzerothCoreRoot/modules/mod-individual-progression/src).

3. Re-run Cmake to detect the newly installed module
4. Start your AzerothCore build
5. While waiting for the building, run the SQL files. Please pay special attention to the following:
> All files that begin with "optional_" or "zz_optional" have some changes that some players may want to change (for example, correct Vanilla item stack sizes, which tend to be smaller than WotLK,) They are configured to the most commonly desired defaults, but please examine these files to decide if you would like to not use any of them. If you would like to not use a change, simply delete or do not run the SQL file.
> Note that one file, optional_remove_quest_markers, is commented out by default because the majority of players like the quest markers added in late WotLK. If you would like to remove quest markers, please uncomment the four lines in this file.

The SQL files can be run one of two ways:
a. If using the AzerothCore auto-db updater: Copy all files into AzerothCore/data/custom/db_world
b. Manually installed through your SQL interface of choice (SQL CLI, HeidiSQL, etc.)

6. Copy mod-individual-progression/conf/individualProgression.conf.dist to the config/modules directory relative to your AzerothCore binary. If the modules folder does not exist, please create it.
7. Make a copy of the individualProgression.conf.dist file that you just copied, and name it individualProgression.conf. You should have both the .conf and the .conf.dist files in the config/modules/ directory, just as with the worldserver.conf files for base AzerothCore.
8. Please examine the configuration options in individualProgression.conf and adjust them to your preference, though the defaults should be desired by most users.