# Localization
* Updated localization files

# HUD/UI Options
* Sorted the buff trackers

# Skills

<details><summary>Stun Resistance</summary>

* Fixed the display value of the melee knockback reduction; the effect itself is unchanged
* Aced skill now grants a 0.25% knockback reduction to enemy gunfire for every point of armor you have

</details>
<details><summary>OVERKILL</summary>

* Additional trigger on lethal headshots; has no range limitation like non-headshot kills do

</details>

<details><summary>Kilmer (Aced)</summary>

* Now grants a minimum of 25% AP for rifles; does not stack with any AP already present on your rifle(s)
* Lowered reload speed bonus from 25% to 15%

</details>

<details><summary>Aggressive Reload</summary>

* Removed headshot requirement
* Lowered reload speed bonus from 25-50% to 15-30% 
* Lowered duration from 10 seconds to 4 seconds

</details>

<details><summary>Sneaky Bastard (Aced)</summary>

* On proc, now provides armor equal to your dodge rating in addition to the 2% HP regen
* Removed "on first dodge after armor breaks" and changed it to a cooldown of 15 seconds; cooldown is reduced by 3 seconds with every attack you dodge while your armor is broken

Do note, this skill was never meant to be an effective source of HP regen, just a "safety net" if you get caught in a bad spot; hopefully this change extends the scope of said safety net.

</details>

# Perk Decks

<details><summary>Sociopath</summary>

Sociopath has received a full rework to (hopefully) better capture the combo-based gameplay of Hotline Miami

* Card 1
	* Gain a combo meter.
	* Earn a base value of 1 point for every melee kill you perform, up to a maximum of 100 points
		* Elite and Special enemy kills multiply the amount of points earned, with Dozers and Captains granting even more points.
	* Combo lasts for 5 seconds and decays at a rate of 10 points.
	* Lose 10 points when taking health damage; can only happen once every 1.5 seconds as to not have your combo wipe before you can react
	* Lose 30 points when going into bleedout (health is 0)
	* Gain damage resistance the more combo points you have

* Card 3
	* Non-melee kills will refresh your combo decay timer
	* Gain movement speed the more combo points you have

* Card 5
	* Gain stamina on melee kill
	* Regen HP the more combo points you have

* Card 7
	* Combo decay rate is reduced to 5 points
	* Gain dodge-on-melee-kill the more combo points you have

* Card 9
	* Gain panic-chance-on-melee-kill the more combo points you have
	* Features a multi-choice "Mask" option to alter how the perk deck functions:
		* Richard - No additional effects
		* Tony - Bolsters the damage of the "Fists" melee weapon in exchange for lower total ammo and ammo pickup
		* Aubrey - Non-melee kills now contribute to earning points; Non-melee kills will not refresh the decay timer of an active combo
		* Rufus - Doubles the conditions, effects and cap of damage resistance gained through combo; more combo is lost when taking heath damage

		* Tony's Revenge - Bolsters the damage of the "Brass Knuckles" melee weapon in exchange for even lower total ammo and ammo pickup

		* Alex & Ash - Gain combo for alternating between melee and non-melee kills; kills without alternating will only reset your combo decay timer
		* Corey - Doubles the conditions, effects and cap of dodge-on-kill gained through combo; more combo is lost when taking heath damage

</details>

<details><summary>Crook</summary>

Crook was reworked to receive the armor and panic based perks of the original Sociopath to turn the deck into an armor-gate focused perk deck

* Card 1
	* PLACEHOLDER

* Card 3
	* PLACEHOLDER

* Card 5
	* PLACEHOLDER

* Card 7
	* PLACEHOLDER

* Card 9
	* PLACEHOLDER

</details>

# Weapons

* Slight increase to total ammo on shotguns when using slugs
* Adjustments to flechette ammo on shotguns:
	* Base damage is now consistently halved across all shotgun damage tiers
	* Increased headshot damage from 100% to 200%
	* Slightly lowered total ammo
* Fixed snowballs double dipping on AoE damage + it using the wrong effect
* Re-added the akimbo MPXs so you can make proper use of soosh's ~~Cunny~~ Blue Archive "Logic & Reason" skin 
* Hylie's HELLDIVERS 2 weapons now take twice as much ammo from Ammo Bags to account for them having normal damage mults (vs shotguns and LMGs having lowered headshot mults) + having a combat load worth of ammo
	* i.e. With an empty HD2 weapon, using an Ammo Bag with 200% ammo will use the entire bag to fill the weapon to 100% ammo

<details><summary>BeardLib Custom Weapons</summary>

* RJC9000's mods

	* [MW2022 Lockwood Mk2](https://modworkshop.net/mod/42220)\* (Completed attachment support)
	* [HK416D](https://modworkshop.net/mod/42046) (Thanks Lumnyl!)

* Hylie's mods

	* [TOZ-81](https://modworkshop.net/mod/50307) (Updated support for V3)

* \>:3's mods

	* [SKS](https://modworkshop.net/mod/17243)\* (Fixed magazine compatibility)
	* [XM8](https://modworkshop.net/mod/18998) (Thanks Lumnyl!)
		* Needs the use of Zdann's [Normal Map Converter](https://modworkshop.net/mod/27459) to fix its appearance

* Silent Enforcer's mods

	* [QBZ-95](https://modworkshop.net/mod/19933)

\* Missed changes from 12.3.4.2
</details>