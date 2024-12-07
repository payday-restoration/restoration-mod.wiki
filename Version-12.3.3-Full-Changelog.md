# Localization
* Updated localization files.

# Heists
<details><summary>Rats Day 1</summary>
Fixed a critical crash relating to power boxes.
</details>

<details><summary>Hoxton Breakout Day 1</summary>

* Reduced spawns.

* SWAT Turrets now have lowered range to only guard spawn points to make them less obnoxious.

</details>

<details><summary>Green Bridge</summary>
Reduced spawns.
</details>

<details><summary>Slaughterhouse</summary>
Fixed incorrect scripted spawns.
</details>

<details><summary>Undercover</summary>
Reduced spawns.
</details>

# Weapons
<details><summary>Melee weapons</summary>

* 2-handed melee weapons with a charge time of 2 seconds or more and _without_ an existing special trait are swung 25% faster when at least 90% charged up. This applies to the following melee weapons:
	* Ding-Dong Breaching Tool
	* Alienware Alpha Mauler
	* Baseball Bat
	* Shepherd's Crook
	* Comically Large Spoon
	* Hockey Stick (50% instead of 25%)
	* Two Handed Great Ruler (50% instead of 25%)
	* Unsupported custom melee weapons that utilize any of the above as their base

* Increased the cleave (how many enemies you can strike with a single attack) of some melee weapons
	* Lucille (1 > 2)
	* Ding-Dong (2 >3)
	* Alpha Mauler (2 > 3)
	* Morningstar (1> 2)
	* Mining Pick (1 > 2)

* Increased the range of the Mining Pick (1.8m > 2m)
</details>

<details><summary>Ranged weapons</summary>

* Object damage multipliers now apply to SWAT Turrets
* All weapons with an object damage multiplier of 2.0x had it reduced down to 1.8x
* Increased the handling and reload speed bonuses/penalties of smaller/larger magazine attachments
* Added the "AK 5.45 Kit" exclusive set to the AKMSU and RPK
	* Changes their damage model from 60-36 to 48-24 and scale total ammo appropriately
* Added support for VMP's custom triggers
	* They have been restricted to pistols only
* Added support for soosh's Blue Archive (😭💢💢💢) custom skins that have custom attachments
	* The custom attachments are treated similarly to Gen 1 Legendary attachments; they override the appearance of w/e attachment slot(s) they occupy
</details>

<details><summary>Beardlib custom weapons</summary>

* RJC9000's weapons:
	* ACR (2012 model)
	* Halo MA40
	* MW2022 Vepr-12
	* MW2023 "STG-44"
		* Eat my ass, Sledgehammer Games
* Hylie's weapons:
	* Half-Life 2 AR2
	* Apex Legends G7 Scout
	* PAYDAY 3 M7 Pursuivant
 	* Helldivers 2 AR-23
 	* Valorant Bulldog
		* Altered to behave more similarly to how it does in Valorant; full-auto while hipfired, burst fired while aiming
</details>

# Enemies
* Added damage falloff to SWAT Turrets of all variants.
* DRAK LPFs will now spawn on Federales heists instead of DRAK Flamers.
* DRAK Titandozers now use AA12s on Federales heists and have pushback.

# Other Bug Fixes
* Fixed a capitalization issue in GroupAI that may have caused issues.
* Fixed the MPX's short barrel
* Fixed the swing arc of the Headless Bulldozer Sword melee weapon