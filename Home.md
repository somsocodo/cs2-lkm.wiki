Welcome to the cs2-lkm wiki!

## Keybinds
* ```insert``` - Open/close GUI
* ```mouse1``` - Aim key
* ```mouse4``` - Trigger key

_Note: The ability to edit keybinds from the GUI is a planned feature and not yet implemented._

## Modules
Toggles the visibility of each feature menu in the GUI.
* Visuals - Settings for player/world information overlay.
* Combat - Settings for triggerbot & aimbot for individual weapons.
* Grenades - Manage grenade helper grenades.
* Misc - Miscellaneous settings & config management.

## Visuals
* ESP Nametags - Display the player name & health.
* ESP Hitboxes - Display player hitboxes - seperate colours for visible/occluded.
* ESP Bones - Display player skeletons.
* ESP World - Display dropped weapons & planted bomb information. Ammo is formatted as primary/reserve.

## Combat
* Trigger enabled - Master toggle for triggerbot.
* Aim enabled - Master toggle for aimbot.
* Aim bone - The bone the aimbot will target when aiming at a player.
* Aim FOV - The field of view radius in which the aimbot will target players. 360 fov = target everything.
* Aim smoothing - The ammount of smoothing applied when aiming at a player. 0 = instant.
* Aim shoot delay - Milliseconds until shooting after the aimkey (mouse1) is pressed. Used prevent firing before the aimbot reaches it's target.
* Sniper aim scoped only - Enable/disable aimbot while un-scoped with sniper rifles. 

## Grenades
* Name - The name of the grenade to be displayed at the player's standing position. (Note: The grenade type is saved automatically)
* Action - The action text to be displayed at the throwing position. E.g "Left-click throw" or "Jump throw".
* Save grenade - Adds the grenade name/action and positions to the grenade helper list.

Saved grenades will be displayed as circles on the ground, with the grenade type and name above. When the player is standing in the correct position, the circle will turn orange, and an aim guide will appear. When the player is aiming in the correct position, the aim guide will turn green. 

Note: Grenade positions will only be displayed if the player is holding a grenade.

## Misc
* Ignore team - Enable/disable the exclusion of teammates from visual and combat features. Useful for deathmatch servers when team damage is enabled.
* Save config - Save the current config to disk. Allows config to be stored between sessions.



