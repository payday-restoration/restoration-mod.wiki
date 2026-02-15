# Localization
* Updated localization files

# Enemy Units
*
* Tasers and Grenadiers now have a weak spot on their right side in the form of a battery/grenade bag; dealing damage to this weak spot will cause it to detonate, dealing damage while electrocuting/stunning enemies in range of the Taser/Grenadier

# HUD/UI Options
* Sorted the buff trackers

# Weapon Options
* Added toggles for some weapon animations; disabling them allows you to use the vanilla anims or use an animation replacer for them
	* Update 65 reload anims for the G3
	* Alternative reload foley for the M1911 (Crosskill Chunky)
* Added toggles for weapon sounds and behavior
	* An option to enable/disable Resmod's alternative weapon reverb effects
	* Options for alternative weapon sounds for the:
		* Phoenix .500 (S&W 500)
		* RUS-12 (RSh-12)
		* KS12 (ShAK-12)
		* RPK
	* Options for alternative weapon sounds made via attachments for the:
		* AMCAR - "The Patriot" Set
		* Krinkov (AKMSU) - 5.45 Kit
		* Gewehr-3 - Präzision Internals
		* RPK - 5.45 Kit
* Moved the options pertaining to weapons under the "Extra" sub-menu to here instead to reduce clutter in the "Extra" sub-menu; the settings moved here will be reset, sorry

# Player

* Increased minimum armor regen speed from 2.25s to 2.75s
	* Suit: 2.25 > 2.75
	* Light Ballistic Vest: 2.5 > 3
	* Ballistic Vest: 2.75 > 3.25
	* Heavy Ballistic Vest: 3 > 3.5
	* Flak Jacket: 3.5 > 3.75
	* Combined Tactical Vest: 3.75 > 4
	* Improved Combined Tactical Vest: Unchanged at 4.25
* Lowered max movement speed from 35 to 30:
	* Suit: 35 > 30
	* Light Ballistic Vest: >
	* Ballistic Vest: >
	* Heavy Ballistic Vest: >
	* Flak Jacket: >
	* Combined Tactical Vest: >
	* Improved Combined Tactical Vest: Unchanged at 21
* Lowered max stamina from 55 to 45 and increased minimum from 33 to 36
	* Suit: 55 > 45
	* Light Ballistic Vest: >
	* Ballistic Vest: >
	* Heavy Ballistic Vest: >
	* Flak Jacket: >
	* Combined Tactical Vest: >
	* Improved Combined Tactical Vest: 33 > 36
* Dodging attacks will drain stamina by 6.5 points; dodging attacks for extended periods of time will hasten the rate at which you will reach the "fatigued" sprinting threshold, lowering sprinting speeds and the rate of dodge gained while sprinting from Moving Target Aced
* Your choice of armor now has an additional effect on your ammo pickup rate:
	* Suit: 85%
	* Light Ballistic Vest: 92.5%
	* Ballistic Vest: 100%
	* Heavy Ballistic Vest: 105%
	* Flak Jacket: 107.5%
	* Combined Tactical Vest: 112.5%
	* Improved Combined Tactical Vest: 115%
* Flak Jacket, CTV and ICTV have slightly more deflection:
	* Flak Jacket: 20% > 25%
	* Combined Tactical Vest: 15% > 20%
	* Improved Combined Tactical Vest: 10% > 15%
* You take 50% less damage while seated in a vehicle

# Skills

## Mastermind

<details><summary>Uppers</summary>

* Increased cooldown from 60 seconds to 120 seconds
* Fixed a vanilla issue where the cooldown was effectively active at the start of a heist
	* To explain the bug/oversight: if you were to go down within the first _x_ seconds of a heist starting, _x_ being w/e the cooldown of Uppers may be, you will fail the Uppers check and go down despite never having actually used the revive prior

</details>

<details><summary>Shock and Awe</summary>

#### General
* the 50% total Magazine capacity bonus is now exclusive to MG class weapons; a more universal option was given to Rip Tear
	* Ammo capacity increase no longer applies to recharge weapons 
		* i.e. Historic DLC weapons with the Star Wars attachments, Hylie's HD2 Sickle
#### Aced
* Moved the universal 'shoot while sprinting' effect to Moving Target

</details>

<details><summary>Heavy Impact</summary>

#### Aced
* Added a 'shoot while sprinting' effect that's exclusive to MGs 

</details>


<details><summary>Spray 'N' Pray</summary>

#### Basic
* Universal weapon AP was moved to Rip And Tear

#### Aced
* Consolidated the stacks to be shared between your primary and secondary (S)MGs instead of stacks being per-weapon based
* Removed refresh on shooting
* Lowered damage per stack from 12.5% to 5% but increased max stacks from 4 to 10
	* This means the damage cap is still 50%
* Increased stack decay rate from 1.2 seconds to 4 seconds

The prior buff to Spray N Pray Aced that made stacks decay one at a time made it way too easy to maintain if only demanding you waste a shot every now and then; this should hopefully put some degree of maintenance back in it. Also, while stack build up is slower, stack decay is slower too. 

</details>

## Enforcer

<details><summary>OVERKILL</summary>

#### General
* Additional trigger on lethal headshots; has no range limitation like non-headshot kills do

</details>

<details><summary>Stun Resistance</summary>

#### General
* Fixed the displayed value of melee knockback reductions in the description being way higher than what it actually was; the effect itself in gameplay is unchanged

#### Aced
* Added a 0.25% knockback reduction to enemy gunfire for every point of armor you have

</details>

<details><summary>Scavenger</summary>

#### General
* Lowered the pickup range increase from 50% to 30%
* Every 100 points of base armor you have increases this range by an additional 30% (90% with ICTV)

</details>

<details><summary>Specialist Training (formerly Specialist Equipment)</summary>

#### Basic
* Added a universal 5% reload speed boost

#### Aced
* Added a 25% boost to your minimum ammo pickup i.e. if a weapon has a pickup rate of 4 to 9 rounds (6.5 avg), it now becomes 5 to 9 rounds (7 avg)

</details>

<details><summary>Rip And Tear</summary>

#### Basic
* Added the universal AP originally from Spray 'N' Pray; effect has been reduced from 50% to 25%

#### Aced
* Added a magazine capacity bonus of 25% for all non-special\* weapons
	* \*Weapons that are NOT saws, bows or launchers

</details>

<details><summary>Fully Loaded</summary>

#### Aced
* The throwable pickup increase it provides is now an additive 5% to base pickup instead of setting base pickup to 5%

</details>

## Technician

<details><summary>Bulletproof</summary>

#### Aced
* When your armor breaks you gain 0.25 seconds of damage grace for every 100 points of BASE armor you have
* Changed the armor damage reduction scaling:
	* PREVIOUSLY - While your armor is full, reduce the damage it takes by 15% of your max armor
	* NOW - While you have the first 25% of your armor (to a limit of 50), reduce the damage it takes by 15% of your max BASE armor

</details>

<details><summary>Kilmer</summary>

#### General
* Lowered reload speed bonus from 25% to 15%
	* Split the reload speed bonus between Basic and Aced (5% and 10%, respectively)

#### Aced
* Took the ADS speed bonus from Rifleman and increased the bonus from 7.5% to 10%

</details>

<details><summary>Rifleman</summary>

Separated the ADS spread and range bonuses between Basic and Aced, respectively, in addition to an extra Basic benefit

#### Basic
* Spread while aiming and remaining stationary is reduced by 50%
* Added +2 Stability

#### Aced
* The ADS accuracy bonus applies even while moving
* Range while aiming is increased by 25%
* Added a minimum of 25% AP for rifles; does NOT stack with any AP already present on your rifle(s)

</details>

<details><summary>Aggressive Reload</summary>

#### General
* Lowered reload speed bonus from 25-50% to 20-35% 
* Lowered duration from 10 seconds to 6 seconds

#### Basic
* Added an ADS speed bonus of 20% when Aggressive Reload is triggered 

</details>

<details><summary>Mind Blown</summary>

#### General
* Allow automatic rifles to receive limited effects of this skill:

#### Basic
* Allows for chaining to one additional enemy but does NOT provide the additional chains over range

#### Aced
* Extends the chaining range but does NOT remove falloff for headshots or increase chain damage over range

</details>

## Ghost

<details><summary>Moving Target</summary>

#### Aced
* Now has the universal 'shoot while sprinting' effect that was originally from Shock And Awe

</details>

<details><summary>Sneaky Bastard</summary>

#### Aced
* On proc, now provides armor equal to your dodge rating in addition to the 2% HP regen
* Removed "on first dodge after armor breaks" and changed it to a cooldown of 15 seconds; cooldown is reduced by 3 seconds with every attack you dodge while your armor is broken

Do note, this skill was never meant to be an effective source of HP regen, just a "safety net" if you get caught in a bad spot; hopefully this change extends the scope of said safety net while keeping it as only a safety net.

</details>

<details><summary>Low Blow</summary>

#### General
* Lowered the rate of crit gained per _x_ points of encumbrance below 30 from 3% to 2.5% and the maximum crit from 30% to 25%

</details>

## Fugitive

<details><summary>Akimbo</summary>

#### Basic
* Grants all pistols, including akimbo pistols, the ability to shoot while sprinting

#### Aced
* Grants all akimbo weapons the ability to shoot while sprinting

</details>

# Perk Decks

<details><summary>Sociopath</summary>

Sociopath has received a full rework to (hopefully) better capture the combo-based gameplay of Hotline Miami

* Card 1
	* Gain a combo meter.
	* Earn a base value of 3 points for every melee kill you perform, up to a maximum of 100 points
		* Elite and Special enemy kills multiply the amount of points earned, with Dozers and Captains granting even more points.
	* Combo decays at a rate of 10 points every 5 seconds.
	* Lose 5 points when taking health damage; can only happen once every 1 second
	* Lose 40 points when going into bleedout (health is 0)
	* Gain 1.5% damage resistance for every 2 combo points you have, up to 15% 

* Card 3
	* Non-lethal melee strikes and non-melee kills will refresh your combo decay timer
	* Gain 1.5% faster movement speed for every 2 combo points you have, up to 15%

* Card 5
	* Regen 10% of your stamina on melee kill
	* Regen 0.3 HP on melee kill for every 5 combo points you have, up to 3 HP

* Card 7
	* For every 100 points of armor you have, your base point value is increased by 1 and it takes 0.5 seconds longer to lose combo between instances of taking health damage.
	* Gain 3% of your dodge rating on kill for every 2 combo points you have, up to 30%
		* Melee kills will increase the amount

* Card 9
	* Combo decay rate is reduced to 5 points
	* Kills gain a 1% chance to spread panic in a 12 meter radius for every 5 combo points you have, up to 10%
		* Melee kills will increase the chance
	* You can choose a "Mask" to alter certain aspects of the perk deck:
		* Richard - No additional effects
		* Tony - Bolsters the damage of the "Fists" melee weapon (And Open Palm Kata) in exchange for lower total ammo, ammo pickup and other penalties
		* Aubrey - Non-melee kills using direct damage now build up your combo by a base value of 1 point; Non-melee kills using direct damage will only add 2 seconds to the decay timer of an active combo while explosive and DoT kills will no longer refresh the decay timer of an active combo
		* Rufus - Increases the combo step requirements, effect and cap of damage resistance gained through combo; more combo points are lost when taking heath damage
		* Zack - Longer combo decay timer but combo decay rate is higher
		* Rick - Base point value is increased to 5; lower max combo
		* Brandon - Increases the combo step requirements, effect and cap of movement speed gained through combo; Combo decays 1 second faster
		* Earl - Lose no combo points upon taking health damage; lose all combo points upon going into bleedout (health is 0) and healing from Card 5 is halved
		* Tony's Revenge - Bolsters the damage of the "Brass Knuckles" melee weapon in exchange for even lower total ammo, ammo pickup and other penalties
		* Mark - Trade dodge-on-kill for armor regen speed; you no longer get movement speed benefits
		* Alex & Ash - You instead build up your combo by alternating between melee and non-melee kills; kills without alternating will only reset your combo decay timer and melee kills no longer boost the amount of dodge-on-kill
		* Corey - Increases the combo step requirements, effect and cap of dodge-on-kill gained through combo; Melee kills no longer boost panic chance and more combo points are lost when taking heath damage

</details>

<details><summary>Crook</summary>

Crook was basically turned into old Sociopath

* Card 1
	* Renamed to Caught for fluff reasons (Fitting Hox thematically + being a HM level name)
	* Damage resistance when in close range of an enemy
	* +5 dodge

* Card 3
	* Regenerate 20 armor on kill
		* 5 second cooldown with kills reducing it by 0.5 seconds; melee kills reduce it by 1.5 seconds

* Card 5
	* Melee kills regenerate 2% HP and 20% of your stamina
		* Shares its cooldown with Card 3, even if not triggered prior

* Card 7
	* Kills within 18 meters regenerates 15 armor; regen is doubled for melee kills
		* Shares its cooldown with Card 3, even if not triggered prior
	* +5 dodge

* Card 9
	* Renamed to Release for fluff reasons (Fitting Hox thematically + being a HM level name in lieu of this deck being old-Socio)
	* Kills within 18 meters have a 20% chance to spread panic; panic chance is doubled for melee kills
		* Shares its cooldown with Card 3, even if not triggered prior

</details>

<details><summary>Armorer</summary>

Armorer was given some of Crook's "armor and dodge for vests", giving Armorer a dodge aspect

* Card 1
	* +10% more armor
	* +10% more armor for Ballistic Vests

* Card 3
	* +10% more armor
	* +5 dodge

* Card 5
	* +5% more armor
	* +5 dodge for Ballistic Vests

* Card 7
	* +10% armor regen speed
	* +5 dodge for Ballistic Vests

* Card 9
	* +5% armor regen speed
	* +10% more armor for Ballistic Vests

</details>

<details><summary>Stoic</summary>

A big issue Stoic faced in Resmod is the chip damage taken from enemies; it gets dealt at a pace that negating it with the Flask isn't worth it while it would simultaneously drain your health.
To make up for the reduced damage of common enemy units, Stoic now reduces grace periods by 50% while armor is broken to allow for chip damage to build up into something worth negating.

When negating damage, either via Flask or via auto-negation once unlocked, you have a grace period that lasts for the standard duration (depends on difficulty) as to not have the regenerated health get immediately demolished

Stoic's damage-over-time also no longer resets armor regen delays.

</details>

<details><summary>Ex-President</summary>

Slightly bumped up the amount of stored HP and armor regen speed on kill for heavier armor sets
* Flak Jacket
	* Armor regen speed from 6% to 8%
* CTV
	* Armor regen speed from 4% to 6%
* ICTV
	* Armor regen speed from 2% to 4%
	* Stored HP from 8 to 12

</details>

<details><summary>Leech</summary>

While the Ampule is active, segment regen is now always worth 10% of your HP (20 HP at 200 base) regardless of segmentation amount:
* To explain, the original segment regen was worth exactly 1 segment of health; this scales with the health segmentation the perk deck provides, depending on perk deck level
	* Base segmentation was in chunks of 10% - triggering regen would have you regen 10%/20 HP
	* Card 7 would increase segmentation to 5% - While this does increase EHP while the Ampule is active (20 hits until down vs the base 10) this also halves the amount of HP regen you get from kills to 5%/10 HP
* As a fix for this, Card 7 now also increases the regen to 2 segments worth 10%/20 HP total, removing the downside the increased segmentation originally had

</details>


<details><summary>Grinder</summary>

Health-over-time stacks stack like other stacking sources - they expire one at a time and earning a stack while at max stacks will simply refresh the stack decay timer

* HP regen per stack has been lowered from 2/3/4 HP/s to 1/2/3 HP/s (20HP/s to 15HP/s at max stacks)
	 	* Since stacks decay one at a time you are left with more time healing
 	 	 	* OG system, assuming you hit max stacks ASAP (2 seconds minimum), this would lead to you getting roughly 20HP/sec for around 3 seconds before it would quickly drop off as it expired over another 2 seconds
 	 	 	* New system, for one, is much easier to maintain at 5 stacks - you reap the benefits of 20HP/sec for the full 5 seconds (which can last indefinitely if you keep dealing damage) and when that stack expires, unlike the old system, it lowers only down to 16HP/sec that lasts for another 5 seconds, then 12HP/sec over the next 5 seconds, etc. so lowering the regen feels warranted to avoid it getting out of hand

</details>

<details><summary>Rouge</summary>

Health-over-time stacks stack like other stacking sources - they expire one at a time and earning a stack while at max stacks will simply refresh the stack decay timer

* Health-over-time stacks from dodging has been capped to 10, down from being uncapped
	* technically the original cap was 67 (this existed as the cap prior to THAT so lmao) but it's impossible to get that many active stacks with the old system anyways

</details>

<details><summary>Infiltrator</summary>

Health-over-time stacks stack like other stacking sources - they expire one at a time and earning a stack while at max stacks will simply refresh the stack decay timer

</details>

# Deployables

* The Medic Bag now also grants an additional 10 deflection for its duration
* Trip-Mines on sensor mode will now mark all enemies that trip them

# Weapons

* Reworked melee swing arcs to have hit prioritization
	* i.e. you swing your melee weapon to the right as you approach from the left flank of a crouched down enemy - your melee weapon first connects with their back and continues up to the head
		* The original melee code would make no effort to resolve what should be hit and instead of to always hit the first area hit on the enemy - their back in this case
			* While probably more realistic and/or requiring more finesse on the player's end, it more often than not lead to frustrating moment where headshots just won't connect for attacks that were clearly aimed at the head but otherwise hit the enemy somewhere else first
		* The improved melee code how prioritizes the best area to hit on an enemy if your swing makes contact with them in multiple areas by bumming hit prioritization from vanilla shotgun code - so long as your melee weapon's swing crosses over a prioritized hitbox, you will now hit it
			* Prioritization generally goes: Head > Dozer face armor > everywhere else
	* A more limited version of hit prioritization was given to objects - some objects have breakable parts to them but are otherwise all considered to be one entity i.e. Titan cameras can have their glass viewports broken
		* The original code made damaging the viewport extremely difficult, especially with a weapon with a wide swing as all your attacks would hit the impervious outer shell first and the only way to break it would to awkwardly aim your attacks to where your melee weapon's swing starts - in the case of the earlier example where you swing your weapon to the right, you'd have to position the viewport of the camera somewhere on the right side of your screen
		* The new code now prioritizes breakable parts on objects - in the case of the Titan cameras, so long as your attack crosses over the viewport, you will now hit it
			* The limitation here is that if there are areas on an object that can "break" but otherwise remain to register damage will take priority over other breakable areas on the same object i.e. having an attack swing over a car's windshield and then the driver side window will always result in you hitting the windshield as the windshield, even when "broken" and cracked, is still there to register damage
* You can now switch to and from your underbarrel attachment while sprinting
* Gave non-explosive, non-perk deck throwables an increased ammo box pickup chance over their original 1%:
	* Ace of Spades and Throwing Knives: 12%
	* Throwing Axe: 8%
	* Javelin and Throwing Stars/Shuriken: 6%
* Adjusted the stats of the Javelin due to it being significantly slower to use than the Throwing Axe:
	* Damage from 360 to 540
	* Carry capacity from 6 to 4
* Adjusted the stats of the Snowball so they require a bit more activity on the user's end to get the most out of them:
	* Regen cooldown from 25 seconds to 35 seconds
	* Picking up ammo boxes now reduces cooldown by 2.5 seconds
* Accuracy stat has a small impact on horizontal recoil
* Hipfire accuracy is capped to a minimum of 1° in most instances
* Hipfire accuracy for all rifles was lowered to make them less reliable in close quarters; use a pistol or SMG.
* Range for all SMGs was lowered slightly to make them less reliable at range; use a rifle or MG.
* Slight increase to total ammo on shotguns when using slugs
* Increased the handling penalty of extended magazines from 0.025 per point of mobility to 0.05 per point of mobility
	* This is increased further to 0.075 per point of mobility if the mobility hit is 4 or more
* Adjustments to flechette ammo on shotguns:
	* Base damage is now consistently halved across all shotgun damage tiers
	* Increased headshot damage from 100% to 150%
	* Slightly lowered total ammo
	* Lowered minimum damage increase
* Adjustments to Poison Buckshot to act more like a sidegrade to standard buckshot:
	* Halves base damage - the lost damage is instead turned into Poison DoT
	* Poison DoT is applied over 3 seconds (6 ticks); duration diminishes over range to a minimum of 0.5 seconds (1 tick)
	* Versus standard buckshot:

		\+ Guaranteed some form of stun (knockdown 
takes priority and may lead to a shorter stun than what the DoT might apply)

		\+ Poison DoT guarantees a consistent level of minimum damage at range

		\- Lower base damage makes head/meatshots less effective

		\- Lower pickup

		\- Reduced effectiveness against DoT resistant enemies like Medics and Grenadiers
* Adjustments to Dragon's Breath:
	* Base damage is no longer lowered
	* Base damage + Fire DoT is now equal to the total damage of 000 Buck
	* Lowered total ammo to be in line with 000 Buck
	* Lowered pellet count from 16 to 12
	* Versus 000 Buck:

		\+ Way more forgiving due to a higher pellet count in relation to spread

		\+ Fire DoT guarantees a greater minimum degree of damage for glancing shots

		\+ Better pickup

		\+ Better max damage range

		\- Fire DoT proc is chance based

		\- Much harsher falloff

		\- Reduced effectiveness against DoT resistant enemies like Medics and Grenadiers
* Fixed snowballs double dipping on AoE damage + it using the wrong effect (effect is still bugged for clients)
* Re-added the akimbo MPXs so you can make proper use of soosh's ~~Cunny~~ Blue Archive "Logic & Reason" skin 
	* Also Steam release :sob::anger:
* Hylie's HELLDIVERS 2 weapons now take twice as much ammo from Ammo Bags to account for them having normal damage mults (vs shotguns and LMGs having lowered headshot mults) + having a combat load worth of ammo
	* i.e. With an empty HD2 primary and a full secondary, using an Ammo Bag with 200% ammo will use the entire bag to fill the HD2 weapon to 100% ammo

<details><summary>BeardLib Custom Weapons</summary>

* RJC9000's mods
	* [MW2022 Lockwood Mk2](https://modworkshop.net/mod/42220)\* (Completed attachment support)
	* [HK416D](https://modworkshop.net/mod/42046) (Thanks Lumnyl!)
	* [Howa Type 20](https://modworkshop.net/mod/52587)
	* [Howa Type 89](https://modworkshop.net/mod/52466)
	* [AK-15 (2020 Model)](https://modworkshop.net/mod/53522)
	* [MAS-38](https://modworkshop.net/mod/53418)
	* [Bioshock Infinite Crank Gun](https://modworkshop.net/mod/52763)
	* [MW2023 CZ Bren Family](https://modworkshop.net/mod/51770)
	* [BO7 XR3 Ion](https://modworkshop.net/mod/54194)
	* [BO7 M8A1](https://modworkshop.net/mod/54057)
	* [BO7 Peacemaker Mk1](https://modworkshop.net/mod/54213)
	* [BF6 6P67 KORD](https://modworkshop.net/mod/40181)

* Hylie's mods

	* [TOZ-81](https://modworkshop.net/mod/50307) (Updated support for V3)
	* [AK-19](https://modworkshop.net/mod/53538)
	* [VSK-94](https://modworkshop.net/mod/53540)
	* [PD3 FSA-12G](https://modworkshop.net/mod/53517)
	* [MGSΔ Mk22](https://modworkshop.net/mod/53677)
	* [PASAM SMG](https://modworkshop.net/mod/53794)
	* [HD2 R-6 Deadeye](https://modworkshop.net/mod/51915)
	* [HD2 R-2 Amendment](https://modworkshop.net/mod/52300)
	* [HD2 AR-2 Coyote](https://modworkshop.net/mod/53689)

* \>:3's mods

	* [SKS](https://modworkshop.net/mod/17243)\* (Fixed magazine compatibility)
	* [XM8](https://modworkshop.net/mod/18998)\*\* (Thanks Lumnyl!)

* Silent Enforcer's mods

	* [QBZ-95](https://modworkshop.net/mod/19933)

* Tangerine Paint's mods

	* [DDR5](https://modworkshop.net/mod/52265)
	* [Commando 556](https://modworkshop.net/mod/52430)
	* [Eagle Light](https://modworkshop.net/mod/52744) (Resmod support is part of the mod itself)
	* [Mamba Mk2](https://modworkshop.net/mod/54755) (Resmod support is part of the mod itself)

* Lumnyl also added support for a multitude of older weapons

\* Missed changes from 12.3.4.2

\*\* Needs the use of Zdann's [Normal Map Converter](https://modworkshop.net/mod/27459) to fix its appearance
</details>