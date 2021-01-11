# Difficulty Tweaks
* Separated Fire/Fire pool damage multipliers. 
	* This allows enemies that are resistant to molotov fire pools to not also be resistant to Flamethrowers or Dragon's Breath shotguns.
* Slightly lowered Grenadier and Autumn gas shoot chance.
	* This should make them feel much less oppressive. 
* Slightly lowered the sprint speeds of most enemy types and made strafing speeds consistent for enemies.
	* Enemies felt a bit oppressive and were significantly faster than players to the point that even heavy units such as Tans could keep up with dodge suit players with ease. This should help any claustrophobic feelings caused during assault waves and give more breathing room between clearing squads. 
* Flank teams will now act more passive and prioritize giving ranged fire support to assault teams before closing distance with the player. 
	* It felt a bit silly that these units would blindly charge at you with assault teams when their strengths lie at range. 
* Tweaked the smoke/flash cooldowns and Cloaker SO timers to be a less dramatic change as difficulty climbs. 
	* Should help make difficulty jumps not feel so huge and be more gradual.
* Set up Civilians to allow fire damage 'grace period' similar to bullet damage. Now you get one free shot with a DB shotgun as an example on a civ without killing them.
* Slightly increased the cooldown on Cloaker attacks to four seconds. (from 3). 
	* Felt a bit much, this might help a wee bit.

# Heists
* Fixed an area trigger bug on the Resmod No Mercy edit. 

# Enemy Assets
* Added Federales Bravo unit VO. 
* Updated GenSec unit assets. 

# Skills and Perk Decks
* The Far Away aced now increases range by 40% from 50%, to match other changes and the general ethos of spread roughly == falloff.
Desperado still does not increase shotgun range, however.
* Messiah's extra down has been moved to the basic effect from the skill. 
	* Should make basic more enticing. Aced is powerful as it is. 
* Disabled Inspire and shouting in general during stealth. 

# Weapons and Equipment
* Shotgun falloff now matches spread more closely. Numbers tuned to feel similar to before on the average gun.
	* Accuracy still influences falloff (less so than before), and stability now influences falloff (but only while moving).
* Slugs now grant a consistent +40 acc/-8 stab, from a variable bonus usually hovering around +60 acc -8 stab. Slugs also now pierce armor/shields/enemies on all shotguns.
* Flechettes have been changed to now lower Shotgun damage by 1 tier, they now add a bleed effect with 100% proc chance that deals 200% of the shotgun's damage over 3 seconds and now pierce body armor. Bleed effect does not stun enemies. 
	* Flechettes felt too plain and almost a no brainer as all they did before was increase range with a slight stability penalty. This should help them fill a unique niche as a sidegrade to Dragon's Breath. 
* Slightly tweaked Dragon's Breath rounds to lower shotgun damage by 1 tier like Flechettes, but increased their fire DoT effect to be 200% of the shotgun's damage over 3 seconds. While the fire DoT effect only has a 50% chance to proc, unlike bleed, fire _does_ stumble enemies allowing it to be very effective at crowd control. 
	* Flechettes and Dragon's breath now come down to user preference between raw damage or being able to lock down assault teams. 
* Increased base reload speeds of the Grimm 12G, Izhma, and AMR-12G by 25%.
* Increased reload speed penalties on extended and drum magazines for Grimm 12G, Izhma, AMR-12G, and Steakout 12G.
* Added accuracy penalties to shotgun drum magazines.
	* These changes are aimed at improving the viability of running light shotguns with non-drum mags, to make the decision of which mag to use more involved.
	* Also mildly nerfs the steakout, since it has extremely strong scaling with skills + drum mag.
* Buck/Flechettes no longer change accuracy or stability.
* Buck/Flechettes reduce/increase range by 25% respectively.
	* Flechettes still seemed a tad underwhelming. Giving them a stronger range buff should help cement their role better.
	* Changes to the shotgun range system over time have indirectly buffed buckshot, this should reverse that trend and bring them more back into their role of powerful close range damage.
	* These changes also give players more direct control over the handling of their shotguns.
* Reduced the stability on the Steakout 12g by 4. 

# Bug Fixes
* Fixed a _critical_ bug that effectively had enemy shots hitting the player when they weren't supposed to. 
	* Excellent find and fix by Hoxi. All props to her!
* Fixed Locke still mentioning vanilla Skirmish modifiers that no longer apply to the Skirmish rework. 
* Fixed a crash with some scripted spawns when playing on Death Sentence. 
* Fixed a few loading screen hints regarding stealth being outdated.
* Fixed a crash when staggering a shield with a bleed weapon. 
* Fixed the ASVAL prototype barrel not properly removing the silencer as intended. 
* Fixed Messiah not properly giving an extra down. 