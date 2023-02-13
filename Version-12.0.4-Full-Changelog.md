# Localization
* Updated Russian Localization. 
* Updated Chinese Localization. 
* Updated Korean Localization.

# Mutators
* Mutators no longer reduce mission rewards or disable achievements.
	* Didn't really seem necessary, given that most of these make the game objectively harder. 
* Updated the BFFs mutator. 
	* It didn't even work in vanilla. 

# Extra Options
* Cereal Mode covers localization easter-eggs now too
* Weapon Handling Options (Options > Mod Options > Restoration Mod > Extra > Weapon Handling)
	* Added a multi-choice option for auto recoil recovery:
		* Disabled: Self-explanatory, Default setting 
		* Weapon specific: Amount recovered is weapon specific, largely influenced by weapon category; is never 100%
		* Full: Recoil fully resets by 100%, _similar_ to vanilla behavior. The delay until it starts and actual speed of the reset are longer than vanilla for balance purposes
			* Generally speaking, you'd have to be shooting at roughly ~50% of your weapon's max firerate to have recoil fully reset between each shot

# Weapons and Equipment
* Made several attachments available to weapons they weren't available to originally
	* The AK exclusive muzzle brakes and suppressors from the McShay Mod Pack DLC and 3rd McShay Weapon DLC are no longer AK exclusive and are available on anything that can take AR/SMG muzzle brakes/suppressors
	* The Strike Mag from the McShay Mod Pack DLC is not longer exclusive to a 5.56 AR15's and is available to anything that uses STANAG magazines
	* All AR15 pistol grips are now available to all weapons that can use AR15 pistol grips
	* The ShAK-12's brake and suppressor are now available on anything that can take AR/SMG muzzle brakes/suppressors
	* Most of the no-stat muzzle attached suppressors are available on anything that can take AR/SMG muzzle brakes/suppressors
* Weapons that can switch between full-auto and semi-auto now fire 15% slower on semi-auto
* Increased the Deagle's damage to 180
	* Ammo was adjusted accordingly, some stats were changed but AP capabilities remain as they are
* Added support for weapons and attachments included with McShay Weapon Pack 3
* BeardLib custom weapon support:
	* KillerWolf's FG42
		* Recategorized as a rifle
	* RJC's MW2022 AKs
		* Several attachments' stats (mainly handguards) were made to emulate their behavior in MW2022
	* Tangerine's AK/AR Parts

# Skills
* Body Expertise:
	* Basic: Grants machine guns 100% armor piercing; other weapons only receive 50% armor piercing
		* The AP granted is in addition to w/e AP the weapon may already have
	* Aced: Each kill with a machine gun without releasing the trigger increases its damage by 10%; stacks up to 5 times and has a 1 second grace period to give you time to acquire new targets
* Reduced OVERKILL's Aced duration to 8 seconds
* Mind Blown:
	* Reduced additional chains over range from 4 to 3
		* By extension this reduces the damage increase effect from the Aced version from a total of 110% to 100%
	* Increased the range requirement for additional chains/damage from 7 meters to 8 meters
* Cleaner (Aced):
	* Now provides 12.5% of your dodge on headshot kill
		* This is in addition to 75% of your dodge granted from backshot kills
* Trigger Happy:
	* Reworked stacks to slow down the damage ramp up given it's an on-hit trigger
		* Stacks now grant +5% damage per-stack, up to 5/10 times for 4/8 seconds for the Basic/Aced version of the skill


# Perk Decks
* Copycat:
	* Removed the conditional "kills with drawn weapon" from Tactical Reload's (1st card) description since the skill is triggered from any kill
	* Max dodge given through Copycat's unique cards was reduced from 10 points to 5 points
		* Mimicked decks whose original decks offered 15+ points of dodge now offer 5 points of dodge as well
	* Max health given through Copycat's unique cards was reduced from 30% to 20%
	* Max armor given through Copycat's unique cards was reduced from 20% to 15%
	* Specific nerfs for some of the mimicked perk decks for the final card

# Enemies
* Added DRAK Medic and SRT units to Reaper Faction

# Heists
* Added exclusive pro job event spawns to Brooklyn 10-10

# Bug Fixes
* Fixed akimbo Deag extended mags
* Fixed some pistol muzzle attachments not being parented to the barrel/slide correctly
* Fixed Hitman Temp HP decaying slightly faster than described
* Fixed Kingpin's final card having the wrong localization
* Fixed visual contour issue with DRAK Titandozer
* Fixed Zombie Cloakers not spawning for clients on DW
* Fixed an incorrect tooltip regarding Burglar.
* Fixed Marshal Shields being buffed by the ASU.
* Fixed Captains sometimes not spawning causing HO to be softlocked at the end of wave 9