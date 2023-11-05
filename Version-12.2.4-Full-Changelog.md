# Localization
* Updated localization files.

# General
* Updated SH codebase. 

# HUD
* Updated the down counters for the Alpha HUD. 

# Weapons
* Moved the HK51b to the 60 damage tier; stats adjusted as needed
 	* The 90 damage MGs already have the HK21 and MG42 competing with each other, having another high RoF MG in that damage tier is a bit much in addition to the RPK having no competition in its tier
* BeardLib custom weapons:
 	* Partial support for RJC's Payday 3 GM6 Lynx (unreleased as of writing)

# Skills
* Deep Pockets aced no longer gives increased armor to light armors. Lighter armors base armor values increased to compensate.
 	* The skill was basically mandatory, should make lighter armors more competitive.

# Difficulty Tweaks
* Bravo Dozers can now throw frag grenades on all difficulties.
* Captain Spring/Hatman has 2 more Titan Tasers/Cloakers on DS (from 2 to 4).
* Autumn now has 1 additional Titan Cloaker on DS (from 3 to 4).

# Holdout
* Added a new modifier starting on wave 6 that allows LPFs and Winters to overheal shield units. 

# Mutators
* Mutators now save which ones you have activated and will properly load them when restarting the game. 
* Added an option to disable the color swap for the Assault Banner if mutators are active.

# Stealth Tweaks
* Cameras can now pan their field of view to cover more area. This also allows more counter-play to cameras by taking advantage of their moving field of view.
* You can now mark unalerted civilians in stealth. 
* Guards sounding the alarm will now instead force the suspicion to max, giving you 60 seconds to try and finish stealth. 
 	* To simulate police response, some triggers will still force an instant alarm. 
* Concealment has been replaced with Mobility. It no longer affects your detection range/buildup in stealth, and you're always considered having '3' detection risk compared to the old system. Instead, it contributes to your encumbrance, which still factors into skills like Sneaky Bastard/Low Blow.
 	* This was done to make stealth less binary and allow loud transitions easier.
* Detection Risk has been replaced with Encumbrance.
	* Being above 50 in this stat increases stamina regeneration delays by up to an additional 2 seconds.

# Heists
* Murky units will now spawn on The Bomb: Forest to take back their bomb from the players and Reapers. 
* Removed Autumn from Green Bridge.
* Alaskan Deal now has a more lenient PONR on Pro Jobs. 
* Removed PONR from (Classic) Diamond Heist.
* Updated various heists. 
* OMNIA support squads will now spawn on appropriate Jackal Heists when playing on Death Sentence. 

# Bug Fixes
* Fixed Kickstarter Aced not allowing you to switch weapons.
* Fixed Crit Chance not showing properly as a stat in stat menus. 
* Fixed the achievement "Not Hard Enough" not being rewarded properly. 
* Fixed Titan Snipers sometimes retreating during assaults. 
* Fixed a crash for clients when a Zombie Titanshield spawned. 
* Fixed Headless Hatman having bullet pushback like Spring. 
* Fixed Big Oil Day 1 PONR not triggering correctly.