# Weapons and Equipment
* Updated for the Jiu Feng Smuggler Pack 2
	* Káng Arms X1 Sniper Rifle: A fast firing but comparatively inaccurate light sniper rifle.
	* Miyaka 10 Special Submachine Gun: A fast firing 40 damage primary SMG.
	* Ketchnov Byk-1 Assault Rifle: A Little Friend sidegrade with additional concealment but reduced handling.
	* X1-ZAPper electric grenade: An electric grenade that deals half the damage of its explosive cousins, but tases enemies in the radius.
		* Its usage of electric rather than explosive damage makes it surprisingly effective against Titan Shields.

# Skills and Perks
* Piercing crew ability shield stagger chance doubled.

# Bug Fixes
* The firing animation of the Repeater 1874 is now properly synced to the rate of fire.
* Fixed Sniper Rifles not penetrating body armor.
* Fixed Shield Penetration damage reduction from being calculated incorrectly in very specific situations.
	* Old: shield(0.5x)->some other enemy(0.25x)->shield(0.125x)->some other enemy(0.0625).
	* New: shield(0.5x)->some other enemy(0.5x)->shield(0.25x)->some other enemy(0.25).
* Fixed a potential softlock on Framing Frame 3.
* Fixed free buckshot not having an ammo pickup penalty.