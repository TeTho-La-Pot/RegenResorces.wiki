# RegenResources Wiki

This MOD is a complete, from-scratch remake of **Regen_Ore**, rebuilt to support version 1.21.1 and NeoForge.
It implements a system where mined blocks automatically regenerate over time.

This tool is ideal for resource management on adventure maps and roleplay (RP) servers, and it includes highly customizable features that support blocks from other MODs.

---

# Regeneration System

Blocks specified in the JSON files will regenerate based on your defined settings.
By default, presets are provided for vanilla ores and logs, allowing them to regenerate automatically.

---

# Settings

## Config

### allowNaturalGenerationRegen (Default: true)
Enables regeneration for naturally generated blocks.
If set to `false`, only blocks placed by players, commands, or structures after the MOD is installed will be eligible for regeneration.

### commandLikePlacementEligible (Default: true)
Determines whether blocks placed via commands (such as `/setblock` or `/fill`) or by structures are eligible for regeneration.
If set to `false`, blocks placed through these methods will not regenerate.

### changeAncientDebrisDrops (Default: true)
Changes the drop behavior of Ancient Debris. When mined, it will drop 4 Netherite Scraps instead of the block itself.
* This feature is included because letting the Ancient Debris block drop normally would allow infinite duplication during its regeneration delay.

### massBreakBugWorkaround (Default: true)
A temporary workaround fix for an issue where blocks sometimes fail to enter the regeneration state when broken using certain vein-mining MODs (such as OreHarvester).

---

## Registering Regeneration Settings

Regeneration settings are managed via JSON files.
These files are located in the `config/RegenResources/RegenPresets` directory.
Changes to the JSON files will take effect upon launching the game, or by executing the `/reload` command.

By default, the following preset files are generated:
* `stone_preset.json`
* `deepslate_preset.json`
* `nether_preset.json`
* `debris_preset.json`
* `stripped_log_preset.json`

### JSON Structure

There are two ways to write the JSON configuration: **Group Format** and **Flat Format**.

#### Group Format
This format allows you to apply a shared preset style to multiple block entries.
```json
{
  "preset": "stone_preset",
  "delay_tick": 1200,
  "entries": [
    {
      "targets": [
        "minecraft:coal_ore"
      ],
      "tick": 600
    },
    {
      "targets": [
        "minecraft:iron_ore"
      ]
    }
  ]
}
```
* **delay_tick**: Specifies the default regeneration time (in ticks) applied to all entries within this group (20 ticks = 1 second).
* **tick**: You can override the default time for a specific entry by defining `tick` inside that entry. In the example above, Coal Ore will regenerate in 600 ticks, while Iron Ore will use the group's default of 1200 ticks.

#### Flat Format
This format is used to define a single, standalone rule for specific targets.
```json
{
  "preset": "stone_preset",
  "targets": [
    "minecraft:diamond_ore"
  ],
  "tick": 6000,
  "dimensions": [
    "minecraft:overworld"
  ]
}
```

---

### Key Explanations


| Key | Type | Description |
| :--- | :--- | :--- |
| `preset` | String | Specifies the visual appearance of the block while it is regenerating. You can choose from default presets (like `stone_preset`) or create a `custom_preset`. |
| `targets` | Array (String) | A list of Block IDs or Block Tags (e.g., `#minecraft:logs`) that this rule applies to. |
| `tick` | Integer | The time required for the block to regenerate, measured in ticks (20 ticks = 1 second). |
| `dimensions` | Array (String) | (Optional) Restricts the regeneration effect to specific dimensions (e.g., `minecraft:overworld`). If omitted, it applies to all dimensions. |
| `natural_regen` | Boolean | (Optional) Overrides the global `allowNaturalGenerationRegen` config setting specifically for the blocks in this rule. |
| `template` | String | Required only when using `custom_preset`. Specifies the model shape of the regenerating block. Choose from: `cube_all`, `cube_column`, `cross`, or `orientable`. |
| `textures` | Object | Required only when using `custom_preset`. Defines the texture paths applied to the block model template. |
| `mining_sample` | String | Required only when using `custom_preset`. Specifies a reference block ID to determine the mining speed and required tool level for breaking the block while it is in its regenerating state. |

---

## Other Specifications & Features

### Target Block Detection
The MOD actively tracks whether a block was naturally generated, placed by a player (in Survival or Creative), or spawned via commands.
Blocks that are moved by Pistons or mechanics from the Create MOD will be disqualified from the regeneration system to prevent technical issues.

### Block Removal Method
If you need to permanently remove a block that is currently in its regenerating state while playing in Survival mode, you must break it using a specific designated tool.

### MOD Compatibility
The regeneration system fully supports the Silk Touch and Fortune enchantments.
It is also compatible with popular vein-mining MODs, including:
* FTB Ultimine
* OreHarvester
* VeinMining

