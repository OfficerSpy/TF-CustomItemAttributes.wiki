# Introduction
This page contains information on the attributes that you can use for your plugin or custom MvM Missions.

## Legend
- **Attribute Name:** The name of the attribute (must be lowercase).
- **Description:** A brief description of the attribute.
- **Value Type:** The data type of the attribute value.
  - **int:** A value that can be either 0 (false) or 1 (true).
  - **string:** A value that is a sequence of characters.
  - **float:** A value that represents a floating-point number with a decimal point `(1.25, 2.50, 0.7)`.
- **Notes:** Misc/minor details.

# Custom Attributes
| Attribute Name | Description | Value Type | Notes |
|:------:|:------:|:------:|:------:|
| not solid to players | The player is not solid to other players | int | Player can phase through player enemies, but not to NPC Entities (Halloween Bosses, Tank Boss, Skeletons) |
| custom kill icon | Use custom kill icon. Icons are defined in scripts/mod_textures.txt in tf_misc_dir.vpk | string | N/A |
| custom weapon fire sound | Custom weapon fire sound | string | Does not work for the weapon owner |
| custom impact sound | Custom sound played when a rocket / projectile / bullet hits something | string | N/A |
| custom weapon reload sound | Custom weapon reload sound | string | N/A |
| set weapon model | Weapon uses a custom model | string | Changes Worldmodel and Viewmodel |
| mult stun resistance | Stun and slow multiplier | float | Value 0 for stun immunity |
| mult step height | Allows the player to not have the need to jump to get to an elevated surface on map geometry | float | Step height multiplier `(x * 18hu)`; x = the float value |
| cannot be sapped | Bots cannot be sapped by the Spy's Sapper | int | MvM only, TFBot only |
| parachute redeploy | Allows the player to redeploy the chute mid-air | int | Adds Pre-Jungle Inferno mechanic back |
| custom projectile size | Changes the hitbox scale of the projectile | float | N/A |
| projectile no deflect | Projectile cannot be deflected by any means, from `Attack Projectiles` attribute and Pyro's flamethrower airblast | int | The Short Circuit's Energy Orb can still delete the projectile |
| projectile trail particle | Use a custom trail for the projectile. Use the projectile trail particle name | string | Prefix the particle name with `~` to remove the original particle |
| mult dmg vs giants | Damage multiplier vs Giants | float | MvM only or any plugin that makes use of the `m_bIsMiniBoss` netprop |
| mult projectile scale | Changes the model scale of the projectile | float | N/A |
| is dropped weapon | This weapon is dropped upon death | int | MvM disables this feature, likely due to that players could potentially pick up Robot weapons with their attributes |

# Hidden Attributes
Hidden Attributes are either disabled or unused, but can be re enabled via plugins. Limited Info
| Attribute Name | Description | Value Type | Notes |
|:------:|:------:|:------:|:------:|
| parachute disabled | Player cannot deploy parachute | int | N/A |
| fires milk bolt | Secondary attack: crossbow fires milk bolt. Regenerates every x seconds as set in attribute | float| N/A |
| force distribute currency on death | When a bot is killed, currency is automatically collected | int | MvM only, TFBot only |
| airblast dashes | Airblasting pyro gets pushed instead | int | N/A |
| melee cleave attack | Player's melee attack will damage nearby enemies | int | N/A |
| extra damage on hit penalty | Each hit reduces damage | int | Likely doesn't work |
| extra damage on hit | Each hit increases damage | int | N/A |
| mod teleporter speed boost | When teleporting, player gets 4 seconds of speed boost | int | N/A |
| set turn to ice | Dead ragdoll will turn into an ice statue | int | Only works on feigned deaths from the Dead Ringer|
| can breathe under water | Player cannot suffocate underwater | int | Won't take drowning damage |
| cannot swim | Player cannot swim (?) | int | Prevents the player from swimming (?) |
| swimming mastery | Player moves/swims faster in water | int | N/A |
| ability doubletap teleport | player moves their teleporter with double tapped movement keys (?) | int | Likely doesn't work |
| mod ignore resists absorbs | Ignores Battalion's Backup 35% damage reduction | int | Overall worse verison than `dmg pierces resists absorbs` attribute |