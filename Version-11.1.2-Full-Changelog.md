# General
* Updated for the Dragon Pack and April Fools' Day updates. 

# Enemy Assets
* Updated Enemy assets. 
* Updated US Grenadier assets. 
* Updated US Skulldozer assets. 

# Skills and Perk Decks
* Pigeon Shooter basic now increases movement speed by 60% while in steelsight. Aced now grants 30% increased range and accuracy while in steelsight.
* Rifleman aced now also increases range by 30% while in steelsight.
	* Allows rifles to secure their role as the easiest weapon to get range on.
* Desperado accuracy buff per stack reduced to 8% from 10%, now grants range proportional to accuracy buff.
* Akimbo basic now increases stability by 16, from 8. Aced no longer increases stability. Now also increases ammo pickup.
	* Makes basic less of a dead skill, and provides another means of working around the inefficiency of Akimbo weapons at range by just having more boolet.
* Walk in Closet's ammo pickup increase has been made baseline. 

# Weapons and Equipment
* Implemented falloff on all player weapons similar to how it is calculated for player Shotguns. 
	* Specific weapon categories have different effective range multipliers:
		* Pistols and SMGs (Both single and akimbo) have a 20% penalty to range, but also offer a 10% increase in ammo pickup to compensate.
		* Sniper Rifles offer a 25% increase in range, emphasizing their role in long range roles. 
* Added Range as a displayed stat on the weapon info screen.  
* Added Ammo Pickup as a displayed stat on the weapon info screen. 
* Removed Threat as a displayed stat on the weapon info screen. 
	* Seemed unnecessary and just a waste of screen space. Most players will probably assume that non-silenced weapons will be more effective at suppressing enemies. 

# Bug Fixes
* Fixed more "Filepath not found" errors appearing in the BLT log. 