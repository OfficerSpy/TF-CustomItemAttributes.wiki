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
| projectile sound | Changes the projectile sound | string | N/A |
| custom hit sound | Changes the hit sound | string | N/A |
| projectile acceleration | _TBD_ | float | |
| projectile gravity | _TBD_ | float | |
| mod projectile heat aim error | _TBD_ | float | |
| mod projectile heat aim time | _TBD_ | float | |
| mod projectile heat aim start time | _TBD_ | float | |
| projectile acceleration time | _TBD_ | float | |
| projectile acceleration start time | _TBD_ | float | |
| mod projectile heat follow crosshair | _TBD_ | integer | |
| mod projectile heat no predict target speed | _TBD_ | integer | |
| projectile gravity native | Change the projectile's gravity | float | |
| cannot taunt | The player is not allowed to taunt at all | integer | |
| always allow taunt | _TBD_ | integer | |
| kb fall min velocity | Minimum fall speed to trigger fall knockback | float | |
| kb fall stun time | Stun duration for players hit by fall knockback | float | |
| kb fall damage | Damage applied to players hit by fall knockback | float | |
| kb fall force | Push force applied to players hit by fall knockback | float | |
| kb fall radius | Range players can be affected by fall knockback | float | |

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
| scoreboard minigame | Players with this attribute will gain more points per kill, loses those points upon death| int | N/A |
| wet immunity | Players is immune to soaked statuses | int | Immune to Water, Jarate, and Mad Milk (Water immunity to `Crits on Wet Players` attribute) |
| ability master sniper | Alters Sniper's primary weapons to buffed | int | **Huntsman:** Reduces fire time to 40%/70%. **Sniper Rifles:** Reduces zoom time to 40%/70% and increases charge rate 50%/100% (Listed as 200%, but the game has a cap for 100%) |
| last shot crits | Last shot in the magazine guarantee's a Critical hit | int | Spy Revolvers only |
| keep disguise on attack | Player will not lose their disguise before attacking | int | Spy Revolvers only |
| add give health to teammate on hit | With a melee weapon, hit any teammate to heal them, while exchanging your health | float | The value set determines how much health you will give to the teammate |
| airblast functionality flags | Combination of flamethrower flags, used to limit airblast functionality. You have to add those numbers to enable specific functions (by default all are enabled) | int | **1** - Should push players, **2** - put out afterburn, **4** - reflect projectiles, **8** - stun players, **16** - disrupts players aim |
| reverse airblast | Pulls the target towards the Player | int | Likely doesn't work |
| mod minigun can holster while spinning | Unknown | int | N/A |
| sapper deploy time | Unknown | float | N/A |
| kill combo fire rate boost | On kill, give x% fire rate bonus, stacks up 3 times | float | The value set determines how much fire rate bonus the player receives. Killing different classes will reset the combo! |
| mult dispenser rate | How fast/slow the dispenser should distribute ammo/health | float | Values above `1.0` will increase the rate, while values under `1.0` will decrease the rate that the dispenser will dispense |
| mvm sentry ammo | Max ammo multiplier for Sentry Gun | float | Unused upgrade for the Engineer in MvM? |
| build small sentries | Sentry is smaller, less health and less metal required to build | int | Unused / Alt attribute to mini sentry? |
| mult teleporter recharge rate | Teleporter recharge multiplier | float | Likely supposed to be used way early before it was applied as levels for the teleporter |
| disguise as dispenser on crouch | When crouching, the player will appear as a friendly Dispenser to Enemy players | int | Only applies to Spy |
| ubercharge transfer | Unknown | float | N/A |
| teleport instead of die | Upon death: teleport to spawn and get revived with 1 HP | float | The value set determines how much of a chance the player will be teleported to spawn |
| mod projectile heat seek power | Unknown | float | Homing Projectile ? |
| mult dmg vs same class | Player will deal x% damage on an enemy that's the same class as the player | float |  The value set determines how much percentage the damage will be |
| uber on damage taken | Upon damage: player gains Über invincibility that will last for 3 seconds | float | The value set determines how much of a chance the player will gain Über invincibility |
| mult dmgtaken from melee | Damage taken from Melee attacks | float | Values above `1.0` will increase the melee damage taken, while values under `1.0` will decrease the melee damage |
| mult crit when health is below percent | Player is critboosted when below x% health | float | N/A |
| penetration damage penalty | Penetrated players receive only x% damage | float | Bullets only. Can be damage bonus despite the name |
| firing forward pull | Player is pushed x units and speed boosted when firing flamethrower | float | Limited by ground move speed |
| mod soldier buff range | Increases/decreases the buff range from Soldier's backpack item | float | N/A |
| mult rocketjump deploy time | Unknown | float | Possibly changes the weapon switch speed while rocket jumping? |
| aoe heal chance | Upon damage: refire time * (x/60) % chance for aoe heal for 1s (24 hp healed total). use 60 for 100% chance on 1s refire time weapon, 600 for 0.1s | float | N/A |
| crits on damage | Upon damage: refire time * (x/60) % chance for crit boost for 3s.  use 60 for 100% chance on 1s refire time weapon, 600 for 0.1s | float | N/A |
| stun on damage | Upon damage: refire time * (x/60) % chance for stun for 3s. use 60 for 100% chance on 1s refire time weapon, 600 for 0.1s | float | N/A |
| aoe blast on damage | Upon damage: refire time * (x/60) % chance for 100 hu blast that stuns players for 2 seconds and applies bleed. use 60 for 100% chance on 1s refire time weapon, 600 for 0.1s | float | N/A |
| ubercharge ammo | Uses ÜberCharge as ammunition | float | Must be Medic and must be Syringe Gun |
| mul nonrocketjump attackrate | Fire Rate multiplier when not rocket jumping | float | N/A |
| mult dmg with reduced health | Grants up to x% damage bonus based on remaining health | float | Similar to the Equalizer? |
| mult airblast primary refire time | Multiplier on how fast the player pyro can primary fire after airblasting | float | Unused Jungle Inferno attribute? |
| mod flamethrower spinup time | Unknown | float | N/A |
| mult airblast cone scale | Player pushback cone scale | float | Doesn't work after Jungle Inferno? |
| mult sniper charge per sec with enemy under crosshair | Sniper Rifle charge rate increases when crosshair is over enemy players | float | Capped at 200% |
| sniper beep with enemy under crosshair | Alerts the player when a Sniper is directly looking at them while charging/scooped in| int | N/A |