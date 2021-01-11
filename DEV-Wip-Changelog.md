# Enemies
* Separated damage resistance to fire pools (IE: Molotov fires on the ground) and other forms of fire damage.
	* This makes it feasible to kill Titan Shields and similar enemies using Flamethrowers or Dragon's Breath Shotguns without being able to easily kill them without flanking by tossing Molotovs at them.
* Heavies no longer react when their body armor is shot, and react less when damaged. A unique sound and particle effect is created when their armor is hit and not pierced.
	* Should help Heavies feel more, uhhh, heavy.
* Grenadiers and Autumn throw tear gas slightly less often.
	* Their gas stacking on maps such as cook-off lead to a fair number of complaints, and the abundance of Tear Gas in high Crimespree levels was a tad too constricting.
* Adjusted AI for enemy groups more suited to long range or flanking combat to be less likely to charge at players.
* Slightly reduced enemy sprinting speeds.

# Skills
* Messiah's extra life moved to basic from ace.
	* While the skill offered plenty of value when aced, the benefits for only leveling it up to basic were generally underwhelming.

# Weapons
* Shotgun Rework
* Shotgun range now corresponds to spread rather than accuracy alone (Far Away Basic and Desperado notwithstanding).
* Reduced range bonus from Far Away to 40% from 50%.
	* This makes Stability a more meaningful stat to shotguns, rather than being optimal to dump as low as possible. Since it has an impact on range while moving and accuracy alone has a weaker effect on range.
	* It also evens out the range more between the different damage tiers, rather than heavy shotguns typically offering the best range outright.
* 00 Buckshot no longer reduces accuracy, instead applies a 25% range reduction.
* Flechettes no longer increase accuracy, instead they grant a 25% range bonus, reduce damage tier by 1, and add bleed damage over time based on the tier of the shotgun.
	* Flechettes previously acted like a DLC-locked accuracy attachment that was objectively stronger than other accuracy boosting attachments rather than a unique ammo type with unique upsides and downsides.
	* Now serve as a means to increase the effective range of a shotgun and efficiency vs commons and veteran cops, at the expense of raw DPS and time to kill.
* Slugs now all pierce shields/enemies/walls regardless of shotgun tier, and grant a consistent +40 accuracy rather than a variable amount.
	* This should make this ammo type considerably simpler to understand, and make auto/semi-auto shotguns with slugs more worthwhile.
* Dragon's Breath now reduces damage tier by 1 and applies fire damage over time based on the tier of shotgun. Chance to apply fire now scales with range, short range shots have a higher chance of applying fire than long range shots.
	* This reduces the role overlap issues that Dragon's Breath has with Flechettes and HE Rounds, and mitigates their relative lack of tradeoffs.
	* Flamethrowers have also been updated to match these changes (-2 base damage, +6 fire damage per DOT tick, fire chance scaling with range).
* Shotguns with non-drum magazines now reload considerably faster.
* Drum magazines on shotguns now consistently apply a -5 accuracy penalty.
	* This should open up a wider array of viable magazine options for these types of shotguns.
* Increased reload speed penalty of Steakout drum mag, and reduced Steakout stability by -4.
	* These changes are aimed at mitigating indirect buffs the Steakout has received from ammo, range, and skill tree changes over time.

# Bug Fixes and Misc Improvements
* Fixed a crash when hitting shields with a melee weapon that applies bleed while using Iron Man Ace.
* Implemented Hoxi's fixes to cop aiming.
	* See https://knockout.chat/thread/775/46#post-661882
* Fixed the prototype barrel for the ASVAL not removing the default barrel.
* The '1-hit-grace' period that civilians have now applies to fire damage.
* Fixed Messiah not giving one extra life a the start of a heist.
* Bots can no longer be called to mask up in stealth.
	* The idea didn't work that well in practice, and generally just lead to accidental stealth failures.
* Removed a few inaccurate loading screen tips.