# Localization
* Updated localization files.

# Toggle-Sprint QoL
* If using toggle-sprint, ceasing any movement inputs will now clear the "running_wanted" flag
	* The "running_wanted" flag is set whenever you press sprint but otherwise cannot (you are crouched but cannot stand up, not enough stamina, etc.) however there is no way to clear this flag for toggle-sprint without entering a sprint and would lead to a "no-take-backs" scenario. This change allows you to cancel sprint without having to enter it by simply releasing your movement inputs

# Player
* Reverted armor regen timers from the "1,1,1,1,3,1,3" pattern back to the standard "1,1,1,1,2,1,2" pattern

# Weapons
* Overhauled melee weapon behaviors to have something akin to swing arcs + cleave
	* Generally speaking, all melee weapons that have you swing your weapon (as opposed to making a jab with it) will have an arc
	* Direction of the swing is considered for any attacks with an arc; if your attack against a line of enemies goes left to right, the right-most enemy will get hit first
		* Cleave is a new stat for melee weapons which dictates how many enemies can be hit with a single melee attack; geometry is not counted against cleave
			* If your melee has 1 cleave, then only that right-most enemy in the lineup will get hit.
			* If your melee has 2 cleave, then the first 2 enemies in the lineup starting from the right will get hit.
* Anti-Material rifles and a few other snipers now leave white/gray vapor trails
* Made underbarrel total ammo to be consistently half of the standard\* primary/secondary weapon's total ammo
	* i.e. A primary weapon typically has enough ammo to deal 7200 raw damage; underbarrels for primaries will only have enough ammo to deal half that at 3600 damage
	* \*Weapons with an underbarrel have less total ammo than the standard weapon; the total ammo of the underbarrel is based off the total ammo of a standard weapon, not the reduced total ammo a weapon has if they have an underbarrel
* Added the Hera CQR GEN.2 stock from the SAINT Victor exclusive set as its own attachment for most AR15s
* Re-enabled the use of sights on the VMP HCAR exclusive set
* Enabled the use of sights on RJC's RAID Bren (I'm not sorry -DMC)
* More weapon colors:
	* Splinter Gold (Normal + Dark versions)
		* Renamed the original "Splinter Gold" to "Narva Gold"
	* Static Gold (Normal + Dark versions)
	* Flame Gold (Normal + Dark versions)
	* Laugh on Gold (Smuggler 1)
	* Laugh on White (Smuggler 1)

# Asset Updates
* Disabled shoulder pads on some blackdozers to convey that they're lighter/have less HP  ~~if you aren't a cheater that uses healthbar mods like DMC :\^)~~

# Bug Fixes
* Fixed dead bodies still screaming if you stuck them with Semtex