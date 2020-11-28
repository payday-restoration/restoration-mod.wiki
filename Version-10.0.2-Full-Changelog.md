# Loud Gameplay
* Generally updated enemy AI overall.
	* Reinforce groups will be less likely to reinforce positions across the map and other weirdness.
* Reduced the spawn caps on Cursed Kill Room, Biker Heist Day 2, Lab Rats, and Goat Sim Day 2.
* Reduced the spawn caps on Skirmish heists. 
	* The lack of playable area combined with the massive jumps in difficulty of later waves made it feel very overwhelming even for experienced players.
* Bravos are now 20% more resistant to intimidation attempts.
* Swat Turrets now take 120 seconds to repair, from 30.
	* Maybe this will get y'all to shoot the fuckers for once.
* Added a 45 second cooldown between Bulldozer spawns.
	* Dozer RNG often lead to very inconsistent difficulty on smaller heists. Adding more consistency should reduce that.
 
# Stealth
* Guard type now scales with difficulty in stealth. Higher difficulties mean you face tougher guards with stronger weapons.
* Civilians that are pacified in stealth will now be marked with a green exclamation point, it will change to red when they are no longer pacified and can sound the alarm.
* Pagers will no longer increase suspicion when they are activated. Increased the suspicion gain from killing a pager guard to make up for this.
* Toned down suspicion gain from a camera spotting you to 0.1 (from 0.2)
* Toned down suspicion gain from a dead civilian to 0.05 (from 0.1)

# Perk Decks
* Grinder now gains stacks from *direct* fire damage, but not the fire DOT effect.

# Weapons and Equipment
* Moved the Gecko Rifle to the 90 damage tier, and adjusted stats to match.
	* It currently sits as the big magazine option in the tier, but loses out on overall handling and concealment.
	* This should make the gun a more accurate representation, and even out the lopsidedness of the assault rifle linup (pls stop making 5.56 rifles aaaaaaa).
* Added support for the Bernetti Rangehitter.
	* The Rangehitter is a 240 damage lever action sniper rifle with extremely high damage but extremely poor handling.
	* Also, we gave it the iron sights it deserved.
* Added support for the Reinfeld 88
	* The Reinfeld 88 is a quick swapping, quick firing pump shotgun with middling stability and fewer shells than the alternatives.
* Added support for the Frenchman Model 87.
	* The Frenchman Model 87 combines the above average firing speed of the Matever and the quick reloads of the Bronco at the cost of worse handling characteristics and concealment than either.
* Decreased the swing speed of the Ice Pick and Mining Pick. Reduced Ice Pick range to 180 from 185.
	* This should help keep these weapons in check by punishing missed swings slightly more heavily.
* Buffed the damage on the Buzzer and Electric Brass Knuckles to 10(20) from 5(10).
	* They have been at an awkward place. This should help nudge them closer to usability.
* The Jackpot now has a 5% chance to deal 10x damage and knockdown. To compensate, its overall speed has been slightly reduced, and its knockdown was reduced to 105(244) from 132(276).
	* Combine with damage skills to *very* rarely get the chance to deal over 4000 damage if you have 1hp, roll its 5% chance to super crit, and also roll a normal crit on a fully charged swing.
	* Of course, you're more likely to win the actual lottery.
* Specialist Knives, Talons, Knuckle Daggers, and Push Daggers stats adjusted and damage reduced, but they now deal double damage for every hit after the first while drawn.
	* Just adding a bit more variety to melee. These are good if you plan on staying in melee, but bad if you want to use your gun.
* Adjusted weapons that deal damage while charging.
	* Reduced Chainsaw damage when charging to 30 every 0.25 seconds from 40 every 0.2 seconds.
	* Reduced Kazaguruma damage when charging to 18 every 0.25 seconds from 20 every 0.2 seconds. Reduced delay before it does charging damage to 0.4 seconds from 0.8 seconds.
		* These melee weapons were a bit too strong when combined with Infiltrator.
		* The faster draw speed on the Kazaguruma stops it from being a weaker chainsaw in most situations.

# Misc Bug Fixes and Improvements
* Fixed compatibility with Update 200.
* Fixed the "Pro-Job" text not properly showing up on the lobby menu.
* Fixed a crash that could occur on some maps when using Scavenger Ace or Professional Ace
* Implemented Difficulty Check Fallback Fix.
* Adjusted default heist environment replacement.
	* The sky should now better match the lighting in heists using this environment (mostly early ones).
* Headshot kills give a more satisfying quelching noise and unique particles, most noticeable on enemies without glass visors.
* The descriptions of the Chainsaw and Kazaguruma now accurately reflect the damage they deal while charging.
* Fixed a typo in the description for Unseen Strike.
* Fixed a typo in the description for Rip and Tear.
* Enemies inflicted with bleed (IE: With Lucille or the Alabama Razor) now periodically spawn blood particles.
* Secret Service on White House will now use 1911s.
	* Don't even try your luck.
* Removed the infinite assault from Hoxton Breakout Day 1
	* The lack of a break and constant pouring in of enemies made it a very miserable experience. This should help remedy this. 
* Fixed the Breakfast in Tijuana heist having incorrect risk assets. 
* Updated Titan SWAT assets.
* Updated enemy goggle assets. 