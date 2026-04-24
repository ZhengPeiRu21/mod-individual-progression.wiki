This module introduces the following changes. All changes can be made optional by excluding the relevant SQL files, but changes marked (Optional) are more frequently modified and have specifically marked SQL files to disable. Changes marked (Configurable) can be modified via config file options. Changes marked (Optional Files) require the optional DBC files to be installed.

# World Changes
* Adds progression aware phasing to all content so it only appears for players who have reached the appropriate level of progression
* Adds progression based limitations to prevent players from entering higher tiered progression content before completing appropriate content
  * For example, restores the door blocking entrance to Caverns of Time until TBC content is reached
* (_Configurable_) Reduce player damage and healing from levels 1-60 and 61-70 to better approximate designed mob difficulty for these levels
* Cap players to correct level caps for each player's progression (60 until completing Naxxramas, 70 until completing Sunwell)
* (_Configurable_) Prevent players from trading or grouping with those in lower progression tiers to prevent sequence breaking
* (_Configurable_) Prevent players from creating Death Knights until reaching WotLK content
  * Death Knights by default start at WotLK progression, so they do not need to repeat the progression required to unlock them
  * This decision is because pre-WotLK content lacks a proper progression path for DKs (no tier gear, class quests, etc.)
* Restore Vanilla World Boss Lord Kazzak
* Restores Upper Blackrock Spire Attunement
* Restore original 40-man Onyxia instance, with correct mechanics, loot, stats, etc. WotLK 10-man and 25-man Onyxia is still available upon reaching the appropriate WotLK progression stage (40-man Onyxia remains available as well at this point, so no content is missable.)
* Restore Vanilla Naxxramas (40-man version,) with the correct mobs, bosses, recipes, behaviors, items, attunements, quests, etc.
* Adjust vanilla Raid boss loot to 1.12 versions (Changed due to removal of Onyxia in WotLK)
* Restore pre-80 spell mana costs to their pre-3.3 versions (Changed in 3.3 to remove difficulty from leveling experience)
* All classes and races have been restored to their original Vanilla and TBC starting gear and skill sets (changed in patch 3.1)
* Restored class skill upgrades taught through item drops, rather than these being taught at trainers
* Restore original mob stats, spells, and Elite status for Vanilla and TBC mobs
* Restore original boss behavior for Vanilla and TBC bosses
* Restored original Vanilla and TBC rep-on-kill values and associated rank caps
* Restore original quests for changed Vanilla and TBC content, including levels, group quest status, XP rewarded, rep rewarded, item required and rewarded, etc.
* Restore removed Vanilla and TBC quests, including Onyxia attunement chain, Hydraxian Waterlords chain, Missing Diplomat quests, and many more
* Restore all items to their original Vanilla and TBC versions
* (_Optional_) Restore all items to their original Vanilla and TBC stack sizes
* (_Optional_) Remove heirlooms, as they contradict with the fundamental idea of individual progression
* Restored original Vanilla and TBC vendors, with correct inventories and prices
* Restore 1.12 Riding requirements and costs
* Restore original TBC requirements and costs for flying mounts, removed flying mount vendors added to level 60 areas
* Restore all original TBC Attunements
* (_Optional_, _Configurable_) Remove quest hints added in 2.4 and 3.2 (sparkly objects, exclamation marks over world objects with hidden quests, map markers, etc.)
* Restore original race and class stats for levels 1-70 (normalized in patch 3.0)
* (_Optional_) Re-route _The Bravery_ to follow its original route to Menethil Harbor instead of Stormwind Harbor - this restores the original design goal to separate between Kalimdor and Eastern Kingdom starting areas.
* (_Optional_) Remove the Zeppelin added in 3.2 between Ogrimmar and Thunder Bluff - this restores the original design goal to separate between starting areas.
* (_Optional_) Remove TBC npcs and gameobjects from the vanilla world until the player progresses to TBC
* Restore original XP tables for levels 1-70
* Restore achievement rewards removed in later WotLK patches (Glory of the Raider)
* Change "badge-style" rewards (badges, emblems, etc.) to drop appropriate rewards for the correct original progression tier of the content when it was released, rather than catch-up badges for the latest tier
* Restore original mechanic immunities (such as bleed immunity for elementals,) spell school resistances, and spell school immunities to all creatures
* Restore original Vanilla and TBC regen values for health and mana (greatly boosted in 3.3 to remove the need for food and drink while leveling)
* Restore removed creatures to the Vanilla world, such as Mana Sprite and Ley Sprite at Deadwind Pass
* Adjust the levels of all non-combat NPCs added in later expansions to previous expansion areas to fit with the correct level ranges for those areas (for example, Locksmiths are no longer among the highest leveled NPCs in capitals just because they were added in a later expansion)
* Restore all "time-limited" items that were removed to create scarcity among players in later patches, such as Ruby Shades from Haris Pilton
* Restore Undercity to its pre-Wrathgate state (abomination guards, Varimathras, etc.)
* Restore reputation requirements to items that originally required them, such as Argent Dawn enchants
* (_Optional_) Add items that were only available to players through out-of-game means (TCG promotional items, real money purchases, etc) to appropriate places in game, such as Tabard of Flame being a rare drop from Ragnaros and Celestial Steed as a rare drop from Algalon the Observer.
* AQ war effort, every player needs to complete a certain amount of resource turn in to progress.
* AQ war, some of it has been restored
* Scourge Invasion, available during the Naxx40 phase
* Into the Breach, opening of the Dark Portal event
* Restore Purgation Isle in Hillsbrad Foothills
* complete overhaul of TBC Skettis area
* 300+ patrols restored in dungeons and the open world
* (_Optional Files_) restore "Increased healing done and damage done for all magical spells and effects." for vanilla and TBC items
* Shattrath phasing and restoration of the recruitment event on Aldor Rise
* Phased TBC/WotLK vendor items in vanilla zones
* WotLK emblems drop based on your progression level
* Complete overhaul of smartAI for vanilla creatures. All zones, all dungeons.
* personal Isle of Quel'Danas Progression based on your Shattered Sun reputation


# Profession Changes
* (_Optional Files_) Restore the need to be near a Lexicon of Power to change Glyphs (Changed in patch 3.1)
* (_Optional Files_) Restore original Vanilla and TBC crafting recipes, including pre-nerf versions for recipes nerfed in later patches of the same expansion
* (_Optional Files_) Restore original progression levels (when recipes turn orange, yellow, green and grey) for all profession recipes
* (_Optional Files_) Restore special crafting requirements, such as needing to be at an Alchemy Lab for high level Alchemy recipes
* (_Optional Files_) Restore crafting specializations
* (_Optional Files_) Restore crafting cool down timers
* Limit all crafting recipes to only be available when players reach the appropriate progression tiers
* (_Configurable_) Restore Fishing leveling to its pre-3.1 behavior (requires fishing to be leveling in level-appropriate zones)
* Restore all recipes to their original locations - world drops, boss and raid drops, unique vendor purchases, etc.
* Modify recipes added as catch-up mechanisms (like Spice Bread) so that they can only be learned after they no longer allow the player to skip profession progression - this allows them to still be learned for completionists but no longer skips content
* Restore original progression of secondary skills (First Aid, Fishing, and Cooking) to be learned through the original methods and with original requirements
* Restore progression between profession trainers (Apprentice, Journeyman, Expert, Artisan, Master, Grand Master) for all professions
* Restore unique locations for Artisan trainers
* Restore removed unique skinning items such as Shadowcat Hide
* Mature Black Dragon Sinew once again only drops from Onyxia (was moved when Onyxia was removed)


# Class Specific Changes
* Hunter - Restore original ammo stack sizes (200 instead of 1000) to restore usefulness of ammo pouch/quiver progression. (Changed in patch 3.1)
* Hunter - Restore attack speed bonus to quivers, removed "normalized" haste bonus that was added instead in 3.0.
* Warlock - Restored removed Imp questlines
* Warlock - Require original mount questlines to receive class mounts
* Paladin - Require original mount questlines to receive class mounts
* (_Optional Files_) Rogue - Restore removed Poisons skill and Poison crafting
* Mage - Restore removed Detect Magic flavor spell
* (_Optional Files_) Using patch-V will restore vanilla static mana costs, with the exception of spells that are still used during WotLK.


# PvP Changes
* Simple vanilla pvp system.
* (_Configurable_) Ranks earned based on number of kills.
* (_Configurable_) set TBC and WotLK arena seasons
* Officer rooms in Stormwind and Orgrimmar locked until pvp rank 6 (during vanilla)
* All rewards restored for arena seasons.
* (_Optional Files_) TBC prices restored for pvp items
* Vanilla version of Alterac Valley, mostly restored


***

# Not Changed
* WotLK Talents and Class Designs
  * Firstly, WotLK class design is praised for being fun to play and resolving the issue of certain classes and builds being "non-viable".
  * Secondly, client limitations prevent changing spell behavior and available talents based on level range, so it would require extensive client modification to restore original talents for each progression tier
  * Due to the added stat adjustments at appropriate level tiers, content should be at appropriate original level of difficulty despite increased power of WotLK talents
* New leveling content added in later patches (such as Dustwallow Swamp)
  * This is not catch-up content, but is just more level-appropriate content to do for variety, so I did not feel a need to remove it
* (_Configurable_) TBC Races Available in Vanilla
  * Because of the emphasis on progression, I think it is a better design for players to be able to choose their preferred race rather than choosing a character they do not like and having to complete all progression again on their preferred character
  * A config option is available to allow for unlocking of TBC races for those who prefer to make them require progression to TBC
* Professions added in later expansions
  * I feel it is a better progression flow to allow leveling these professions during the regular progression path, rather than unlocking it later and requiring players to return to low-level content at a high level to progress them.
  * The default stat adjustments were designed with the bonuses from these professions in mind, so they do not disrupt game balance
  * (_Optional Files_) phase the Jewelcrafting and Inscription trainers and vendors until they were originally introduced.