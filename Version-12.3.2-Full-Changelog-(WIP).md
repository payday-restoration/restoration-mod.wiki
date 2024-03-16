# Localization
* Updated localization files.

# Toggle-Sprint QoL
* If using toggle-sprint, ceasing any movement inputs will now clear the "running_wanted" flag
	* The "running_wanted" flag is set whenever you press sprint but otherwise cannot (you are crouched but cannot stand up, not enough stamina, etc.) however there is no way to clear this flag for toggle-sprint without entering a sprint and would lead to a "no-take-backs" scenario. This change allows you to cancel sprint without having to enter it by simply releasing your movement inputs

# Player
* Reverted armor regen timers from the "1,1,1,1,3,1,3" pattern back to the standard "1,1,1,1,2,1,2" pattern

# Deployables
* ECM Feedback range reduced from 25 meters down to 24 (-1 meter lmao but it's for the sake of whole number division that'll be explained below)

# Skills
Another pass on non-deployable based HP regen sources:
<details><summary>test</summary>
testing<br/>
</details>
* Reduced the low end rolls of Gambler's HP regen from 3,4,5 to 2,3,4 (Copycat's variant is lowered from 2 to 1)
	* High rolls are unchanged

* PECM changes; PECM can now be used more frequently for healing but its CC capabilities are more limited:
	* Cooldown reduced from 80 sec to 60 sec, 1/4th standard ECM feedback cooldown
	* Stun interval of lowered from one every 1.6 sec to one every 1.2 sec, same as standard ECM
	* Feedback radius reduced from 10 meters to 6 meters, 1/4th standard ECM feedback range

* Reduced Biker's low armor HP regen bonus from +2 for every 25% armor missing (+10 total when armor is down) to +1 for every 25% of armor missing (+6 total when armor is down)

* Reduced Grinder's stack cooldown from 0.7 seconds to 0.5, making it possible to reach max stacks at base stack duration (3 seconds)
	* Increased the armor loss penalty from 30 to 40
		* 90 armor means that any source of damage equal or greater than 45 (but less than 90, obviously) will now 2 shot your armor

* Reduced Kingpin's injector from healing 30% of damage taken to 25% (Copycat's variant reduced to 15%)

* Ex-President's HP storage on kill reduced from 4-6-8 per kill to 3-4-5 per kill
	* Max HP storage is unchanged, it's just harder to max out said storage for lighter armor vests

* Tag Team base duration reduced from 11 seconds to 8 seconds

# Weapons
* Overhauled melee weapon behaviors to have something akin to swing arcs + cleave
	* Generally speaking, all melee weapons that have you swing your weapon (as opposed to making a jab with it) will have an arc
	* Direction of the swing is considered for any attacks with an arc; if your attack against a line of enemies goes left to right, the right-most enemy will get hit first
		* Cleave is a new stat for melee weapons which dictates how many enemies can be hit with a single melee attack; geometry is not counted against cleave
			* If your melee has 1 cleave, then only that right-most enemy in the lineup will get hit.
			* If your melee has 2 cleave, then the first 2 enemies in the lineup starting from the right will get hit.
* Anti-Material rifles and a few other snipers now leave white/gray vapor trails
* Made underbarrel total ammo to be consistently half of the standard\* primary/secondary weapon's total ammo
	* i.e. A primary weapon typically has enough ammo to deal 7200 raw damage (excluding shotguns and L/MMGs); underbarrels for primaries will only have enough ammo to deal half that at 3600 damage
	* \*Weapons with an underbarrel have less total ammo than the standard weapon; the total ammo of the underbarrel is based off the total ammo of a standard weapon, not the reduced total ammo a weapon has if they have an underbarrel
* Added the Hera CQR GEN.2 stock from the SAINT Victor exclusive set as its own attachment for most AR15s
* Added two new melee weapons taken from "The Diamond" medieval exhibits
* More weapon colors:
	* Splinter Gold (Normal + Dark versions)
		* Renamed the original "Splinter Gold" to "Narva Gold"
	* Static Gold (Normal + Dark versions)
	* Flame Gold (Normal + Dark versions)
	* Laugh on Gold (Smuggler 1)
	* Laugh on White (Smuggler 1)
* Beardlib custom weapon stuff:
	* Re-enabled the use of sights on the VMP HCAR exclusive set
	* Enabled the use of sights on VMP's M16 exclusive set for the HK417
	* Enabled the use of sights on RJC's RAID Bren (I'm not sorry -DMC)

# Asset Updates
* Disabled shoulder pads on some blackdozers to convey that they're lighter/have less HP  ~~if you aren't a cheater that uses healthbar mods like DMC :\^)~~
* Made the Greatsword melee weapon larger in appearance (the grip actually fills out your hand to a degree now and is no longer pencil-thin)

# Bug Fixes
* Fixed dead bodies still screaming if you stuck them with Semtex
* Fixed some weapon parts lacking the "unique" flag in their mat_config files which would result in some parts only adopting the skin/custom color of one weapon if both your primary and secondary had the same attachment
* Fixed the Goat Sim Scout Knife being partially held by the blade
* Fixed Sicario smoke grenades having doubled detonation sounds