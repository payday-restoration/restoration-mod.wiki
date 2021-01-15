# Difficulty Tweaks
* Separated Fire/Fire pool damage multipliers. 
	* This makes it feasible to kill Titan Shields and similar enemies using Flamethrowers or Dragon's Breath Shotguns without being able to easily kill them without flanking or build investment by tossing Molotovs at their feet.
* Slightly lowered Grenadier and Autumn gas shoot chance.
	* This should make them feel much less oppressive when together on smaller maps, and in high level Crime Sprees.
* Slightly lowered the sprint speeds of most enemy types and made strafing speeds consistent for enemies.
	* Enemies felt a bit oppressive and were significantly faster than players to the point that even heavy units such as Tans could keep up with dodge suit players with ease. This should help any claustrophobic feelings caused during assault waves and give more breathing room between clearing squads. 
* Flank teams will now act more passive and prioritize giving ranged fire support to assault teams before closing distance with the player. 
	* It felt a bit silly that these units would blindly charge at you with assault teams when their strengths lie at range. 
* Tweaked the smoke/flash cooldowns and Cloaker SO timers to be a less dramatic change as difficulty climbs. 
	* Should help make difficulty jumps not feel so huge and be more gradual.
* Set up Civilians to allow fire damage 'grace period' similar to bullet damage. Now you get one free shot with a DB shotgun as an example on a civ without killing them.
* Slightly increased the cooldown on Cloaker attacks to four seconds. (from 3). 
	* Felt a bit much, this might help a wee bit.

# Enemy Assets
* Added Federales Bravo unit VO. 
* Updated GenSec unit assets. 

# Skills and Perk Decks
* The Far Away ace now increases range by 40% from 50%
	* To match other changes and the general ethos of spread roughly roughly corresponds to falloff.
* Messiah's extra down has been moved to the basic effect from the skill. 
	* While the skill felt fine when aced, basic was often a poor choice on its own. This should introduce more variety, especially with its natural synergy with the right side of the Revenant Tree.
* Disabled Inspire and shouting in general during stealth. 

# Weapons and Equipment
* Shotgun falloff now generally corresponds to spread (without stance and % skill modifiers), rather than accuracy alone.
	* Accuracy still influences falloff (less so than before), and stability now influences falloff (but only while moving).
	* Serves as a mild buff to light shotguns, but a nerf to heavy shotguns.
* Slugs now grant a consistent +40 acc/-8 stab, from a variable bonus usually hovering around +60 acc -8 stab. Slugs also now pierce armor/shields/enemies on all shotguns.
	* The variability of slugs between different shotguns previously made them difficult to understand.
* 00 Buck now reduces range by 25%, but no longer reduces accuracy.
	* This clarifies their role as close range raw damage tools, and removes edge cases where they would have greater effective range due to higher damage.
* Flechettes have been changed to now lower Shotgun damage by 1 tier, but deals bleed damage equal to 400% of the shotgun's base damage over 3 seconds. Also now pierce body armor and grant 25% increased range. No longer increase shotgun accuracy.
	* Flechettes previously acted like a DLC-locked accuracy attachment that was objectively stronger than other accuracy boosting attachments since they had no concealment penalty, rather than a unique ammo type with unique upsides and downsides.
	* Now serve as a means to increase the effective range of a shotgun and efficiency vs commons and veteran cops, at the expense of raw DPS and time to kill.
* Slightly tweaked Dragon's Breath rounds to lower shotgun damage by 1 tier like Flechettes, but increased their fire damage to be 400% of the shotgun's base damage over 3 seconds. Fire DOT chance is higher at closer ranges, but falls off at longer ranges (based on the range of your shotgun).
	* These changes are intended to the reduce role overlap Dragons Breath had with HE Rounds and Flechettes. Dragon's breath now offers considerable control effects and common-clear in close range, but falls off at longer range compared to the alternatives.
	* Flamethrowers were also changed to correspond to this (-2 damage, +6 fire DOT damage per tick, dot chance scales with damage falloff).
* Increased base reload speeds of the Grimm 12G, Izhma, and AMR-12G by 25%.
* Increased reload speed penalties on extended and drum magazines for Grimm 12G, Izhma, AMR-12G, and Steakout 12G.
* Added accuracy penalties to shotgun drum magazines that were missing them.
	* These changes are aimed at ensuring that all magazines are viable options on magazine fed shotguns, rather than the Drum Mag being the obvious best choice.
* Steakout stability reduced by 4.
	* Mildly nerfs the steakout to compensate for various indirect buffs it has received as a result of ammo, range, and skill tree changes.

# Bug Fixes
* Implemented Hoxi's fixes to cop accuracy behavior.
	* See https://knockout.chat/thread/775/46#post-661882
* Fixed Locke still mentioning vanilla Skirmish modifiers that no longer apply to the Skirmish rework. 
* Fixed a crash with some scripted spawns when playing on Death Sentence. 
* Fixed a few loading screen hints regarding stealth being outdated.
* Fixed a crash when staggering a shield with a bleed melee weapon. 
* Fixed the ASVAL prototype barrel not removing the default barrel.
* Fixed Messiah not giving an extra down.
* Fixed an area trigger bug on the Resmod No Mercy edit. 