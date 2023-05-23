# Introduction
This page contains information on the attributes that you can use for your plugin or custom MvM Missions.

## Legend
- **Attribute Name:** The name of the attribute (must be lowercase).
- **Description:** A brief description of the attribute.
- **Value Type:** The data type of the attribute value.
  - **integer:** A value that can be either 0 (false) or 1 (true).
  - **string:** A value that is a sequence of characters.
  - **float:** A value that represents a floating-point number with a decimal point `(1.25, 2.50, 0.7)`.
- **Notes:** Misc/minor details.

# Custom Attributes
| Attribute Name | Description | Value Type|
|:------:|:------:|:------:|
| not solid to players | The player is not solid to other players | integer |
| custom kill icon | Use custom kill icon. Icons are defined in scripts/mod_textures.txt in tf_misc_dir.vpk | string |
| custom weapon fire sound | Custom weapon fire sound. Does not work for the weapon owner | string |
| x | x | x |

# Hidden Attributes
Hidden Attributes are either disabled or unused, but can be re enabled via plugins. We have limited information, but based on the source code for TF2, this is the information.
| Attribute Name | Description | Value Type | Notes |
|:------:|:------:|:------:|:------:|
| parachute disabled | Player cannot deploy parachute | integer | N/A |
| fires milk bolt | Secondary attack: crossbow fires milk bolt. Regenerates every x seconds as set in attribute | float| N/A |
| force distribute currency on death | When a bot is killed, currency is automatically collected | integer | MVM Only, Must be set on TFBot |