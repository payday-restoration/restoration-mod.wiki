# Localization
* Updated localization files

# Extra Options
* Added an experimental/WIP toggle to change shotguns to use a per-pellet damage model as opposed the the vanilla "1 pellet = full damage" system
	* While enabled, shotgun damage is greatly increased but they only benefit from 25% of an enemy's headshot multiplier
		* Calculation goes as: ((X - 1) * 0.25) + 1, where X = enemy headshot multiplier
			* If an enemy's headshot multiplier was 2.5x, the final multiplier would be 1.375x
		* While firing multiple projectiles: hipfire spread is slightly more accurate, ADS spread is slightly less accurate
		* Shotgun damage changes
			* Damage ranges are slightly reduced
			* Auto shotguns go from 90 damage to 240\*; 80 total ammo to 60\*\*
			* Light shotguns go from 120 damage to 360\*; 60 total ammo to 40\*\*
			* Heavy shotguns go from 180 damage to 600\*; 40 total ammo to 24\*\*
			* \*Damage is divided across 9 pellets
			* \*\*Secondary shotguns have half the total ammo
		* Ammo changes
			* 000 Buck
				* No longer increases base damage; damage per-pellet is increased by virtue of having the total damage of all pellets being divided between less pellets, from 9 down to 6
				* No total ammo penalty
			* Flechettes
				* Shotguns with Flechette rounds benefit from 150% of an enemy's headshot multiplier instead of the 25% of buckshot
					* Keep in mind Flechettes still reduce base damage in exchange for longer falloff and higher minimum damage
			* Slugs 
				* No longer increases damage; trade buckshot for a single high powered slug
				* Light and Heavy shotguns with slugs benefit from 50% of an enemy's headshot multiplier instead of the 25% of buckshot
				* Total ammo is halved to counteract the consistent damage output
			* FRAG-12
				* No longer increases damage
				* Total ammo is halved to counteract the consistent damage output
			* Dragon's Breath and Tombstone Buckshot are unchanged


# Weapons
* Increased the headshot damage of the P90, MP7 and Five-seveN
* Non-snipers and auto shotguns w/slugs that can shoot through enemies are now only able to shoot through 1 additional enemy per shot; Snipers and light/heavy shotguns w/slugs remain as they are and can shoot through any number of enemies
* LMG and MMG changes:
	* Faster ADS speeds
	* Reduced movement penalties
	* Better recoil control
	* Slightly better hipfire spread
	* Slightly boosted their optic magnification recoil reduction to 2%
	* They only benefit from 50% of an enemy's headshot multiplier
		* Calculation goes as: ((X - 1) * 0.5) + 1, where X = enemy headshot multiplier
			* If an enemy's headshot multiplier was 2.5x, the final multiplier would be 1.75x

# Skills
* 

# Perk Decks
* 

# Difficulty Tweaks
* 

# Enemies
* 

# Heists
* 

# Buge Fixes
* Fix the A5 scope for the Repeater 1873 missing a zoom description
* Fixed firing an open bolt weapon on full auto with only 1 round in the mag locking you out from some inputs