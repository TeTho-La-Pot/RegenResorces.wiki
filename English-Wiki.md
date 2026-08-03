# About this MOD

This MOD is a from-scratch remake of **Regen_Ore**, rebuilt for **1.21.1 / NeoForge** (and also available for **1.20.1 / Forge**).<br>
Its main purpose is to regenerate resources over time, making resource management easier on adventure maps and roleplay (RP) servers.<br>
Players can configure regeneration in detail, and targets may include blocks from other MODs.
<br>
<br>
<br>

# Regeneration System

Blocks registered in JSON files regenerate according to your settings (details below).<br>
By default, various vanilla ores and logs (with conditions) are registered.

Example behavior for stone-type ore blocks:<br>

<img width="512" height="360" alt="Regeneration behavior" src="https://github.com/user-attachments/assets/fc33dc5d-1ba1-4c03-a5c4-56b6ea7d4ac7" />


<br>
<br>
<br>

# Settings

## Config

### Survival / natural generation regen

`allowNaturalGenerationRegen = true`
 - When `true`, naturally generated blocks are also eligible for regeneration.


### Command / structure-like placement

`commandLikePlacementEligible = true`
 - When `true`, placement events that do not depend on an entity are treated as eligible, so command placement (and similar) can regenerate.


### Ancient Debris drops

`changeAncientDebrisDrops = true`
 - Replaces Ancient Debris drops with 4 Ancient Fragments. *1


### Temporary workaround for OreHarvester

`massBreakBugWorkaround = true`

Workaround for a bug where vein-mining can still run after you stop sneaking mid-mine.<br>
If vein-mining misfires, regeneration may not run.<br>
When `true`, releasing sneak mid-mine forces vein-mining to stop.<br>
This config is planned to be removed after the upstream bug is fixed.


　

## Registering regeneration

### JSON layout

Regeneration is controlled by placing JSON files under **`config/RegenResources/RegenPresets`**.<br><br>
**From Ver.2.0 onward**, the behavior changed: files stored in that global config location are copied into **every** world (new and existing).<br>
To apply settings to **one world only**, store them under that world’s **`serverconfig/RegenResources/RegenPresets`**.<br>
You can also register and edit regeneration rules with the **in-game UI**.<br>
Open the UI with `/rr settings` or `/regenresources settings`, or use the creative-only **Selection Orb** item.<br>
Invalid files are skipped; only successfully loaded files run.<br>
Reload with a game restart or `/reload`.<br>
By default, presets centered on vanilla regeneration targets are generated.<br>

* `stone_preset.json` — stone ores
* `deepslate_preset.json` — deepslate ores
* `nether_preset.json` — Nether ores
* `debris_preset.json` — Ancient Debris
* `end_preset.json` — End ores (currently unused)
* `stripped_log_preset.json` — logs (anything tagged `#minecraft:logs`)

<br>

### In-game editing

Open the editor UI with the command or the Selection Orb.<br>
Create a new preset or select an existing one to edit.<br>
Editable fields match manual JSON editing — see [Writing formats](#writing-formats) below.<br><br>
<img width="512" height="360" alt="UI" src="https://github.com/user-attachments/assets/0c278f20-d593-42b9-bfd1-04f29f4af2dc" />


### Writing formats

There are two main formats:

* **Flat** — a single rule
* **Group** — shared preset + entry list

Use Flat for one rule. Use Group when several rules share the same preset.

<br>
<br>

***

<br>

### Fields

| **Key** | **Type** | **Required** | **Default** | **Description** |
| :---: | :---: | :---: | :---: | :---: |
| preset | string | yes | - | Visual name<br> See [Visual list](#visual-list) |
| entries | array | yes | - | Entry array (may be empty).<br>※ Group format |
| delay_tick | long | either this or `tick` | - | Same role as tick.<br>※ Group format<br>See usage notes below |
| tick | long | either this or `delay_tick` | - | Delay until regen<br> 20 ticks = 1 s |
| targets | string[] | yes | - | Block IDs / tags |
| dimensions | string[] | no | unrestricted | Dimension IDs |
| dimension_exclusion | bool | no | false | Treat `dimensions` as an exclusion list |
| natural_regen | bool | no | mod config | Whether natural generation is eligible<br>Overrides the global config for this rule |
| template | string | required only when `preset:"custom_preset"` | - | Template name<br> See [Template list](#template-list) |
| textures | object | required only when `preset:"custom_preset"` | - | Slot name → sprite ID<br> See [custom_preset examples](#custom_preset-examples) |
| mining_sample | string | no | minecraft:stone | Mining reference block<br>While regenerating, tool requirements and mining speed follow this block. |

<br>

**Group format example**
```
{
  "preset": "stone_preset",
  "entries": [
    {
      "tick": 200,
      "targets": ["minecraft:coal_ore", "minecraft:iron_ore"]
    },
    {
      "tick": 6000,
      "targets": ["minecraft:diamond_ore"],
      "dimensions": ["minecraft:overworld"]
    }
  ]
}
```
Uses the stone preset: coal and iron regenerate in 10 seconds.<br>
Diamond regenerates in 300 seconds, Overworld only.
<br>
<br>

**Flat format example**
```
{
  "visual": "stone_preset",
  "delay_ticks": 200,
  "targets": ["minecraft:coal_ore", "minecraft:iron_ore"],
  "dimensions": ["minecraft:overworld"]
}
```
Uses the stone preset: coal and iron regenerate in 10 seconds, Overworld only.

<br>
<br>

***

<br>

### Using `tick` and `delay_tick`

Be careful with `tick` and `delay_tick` when editing JSON.

`delay_tick` is for **group format only**.<br>
Write it **outside** `entries`. It applies when an entry has no `tick`.<br>
If an entry has `tick`, that value wins.<br>
<br>

**Example**
```
{
  "preset": "stone_preset",
  "delay_ticks": 200,
  "entries": [
    {
      "tick": 400,
      "targets": ["minecraft:sandstone"]
    },
    {
      "targets": ["minecraft:red_sandstone"]
    }
  ]
}
```
Sandstone uses `"tick": 400` because it is set on the entry.<br>
Red sandstone has no `tick`, so `"delay_tick": 200` applies.

<br>
<br>


***

<br>

### Visual list

| **preset value** | **Appearance** | **Mining check** | **Notes** |
| :---: | :---: | :---: | :---: |
| stone_preset | Stone-based | Stone | Stone ore preset |
| deepslate_preset | Deepslate-based | Deepslate | Deepslate ore preset |
| nether_preset | Netherrack-based | Netherrack | Nether ore preset |
| debris_preset | Ancient Debris-based | Ancient Debris | Ancient Debris preset |
| stripped_log_preset | Stripped look of the target log + scar<br>Log textures apply automatically | Target log | Log preset (`#minecraft:logs`) |
| custom_preset | `template` + `textures` | From `mining_sample` | Player-defined custom look |
| mimic | Mimics the original block textures | - | Advanced use |

Recommendation: omitting `_preset` may still work, but keep the `_preset` suffix for safety.

<br>
<br>


***

<br>

### Template list

| **template value** | **Look** | **Slot names (`textures` keys)** |
| :---: | :---: | :---: |
| cube_all | Same on all 6 faces | `all` |
| cube_column | One texture for ends, one for sides<br>(upright log style) | `end` , `side` |
| cube_bottom_top | Separate top / side / bottom<br>(Ancient Debris style) | `top` , `side` , `bottom` |
| cube | Per-face | `up` , `down` , `north` , `south` , `east` , `west` |

※ As a rule, fill every slot required by the template.

<br>
<br>

***

<br>

### custom_preset examples

**Example 1: Dirt regenerates with iron-block look**
```
{
  "preset": "custom_preset",
  "entries": [
    {
      "tick": 60,
      "natural_regen": false,
      "targets": ["minecraft:dirt"],
      "template": "cube_all",
      "textures": { "all": "minecraft:block/iron_block" },
      "mining_sample": "minecraft:iron_block"
    }
  ]
}
```
<br>

**Example 2: Cobblestone regenerates as upright-log style**
```
{
  "preset": "custom_preset",
  "entries": [
    {
      "tick": 200,
      "targets": ["minecraft:cobblestone"],
      "template": "cube_column",
      "textures": {
        "end": "minecraft:block/oak_log_top",
        "side": "minecraft:block/oak_log"
      },
      "mining_sample": "minecraft:oak_log"
    }
  ]
}
```
<br>

**Example 3: Per-face textures**
```
{
  "preset": "custom_preset",
  "entries": [
    {
      "tick": 100,
      "targets": ["minecraft:gravel"],
      "template": "cube",
      "textures": {
        "up":    "minecraft:block/jukebox_top",
        "down":  "minecraft:block/note_block",
        "north": "minecraft:block/jukebox_side",
        "south": "minecraft:block/jukebox_side",
        "east":  "minecraft:block/jukebox_side",
        "west":  "minecraft:block/jukebox_side"
      },
      "mining_sample": "minecraft:gravel"
    }
  ]
}
```

<br>
<br>

***

<br>

### Dimension control

| **dimensions** | **dimension_exclusion** | **Result** |
| :---: | :---: | :---: |
| omitted | - | All dimensions |
| array | false | Only listed dimensions |
| array | true | All except listed dimensions |
| empty array | - | Unrestricted |
<br>
**Example**
```
"dimensions": ["minecraft:the_nether", "minecraft:the_end"],
"dimension_exclusion": true
```
→ Excludes the Nether and the End

<br>
<br>

## Other

### How eligibility is decided

| **Case** | **Default** | **`natural_regen: false`** |
| :---: | :---: | :---: |
| Blocks in naturally generated chunks | Regen (depends on config) | No regen |
| Player-placed in Creative | Always regen | Always regen |
| Blocks that already regenerated once | Always regen | Always regen |
| Moved by pistons / Create contraptions | No regen | No regen |
| Trees grown outside Creative<br>(natural growth / Survival bone meal) | No regen | No regen |
| Trees grown in Creative | Always regen | Always regen |
| Eligible blocks after a version change | Works if broken before regen shell<br>Fails if already regenerating | Same |

<br>

In practice, only Creative / command placements regenerate unless you allow natural generation via config or JSON.<br>
If natural regen is enabled, naturally generated or grown targets can regenerate.<br>
Moving blocks with pistons or Create **also disables regeneration**.

<br>
<br>

***

<br>

### Breaking regenerating blocks

In Creative you can remove blocks regardless of regen state.<br>
In Survival, use the dedicated removal tool (Destruction Orb) to clear regenerating resource blocks.<br>
Hold it in the off-hand; sneak + right-click toggles mode.<br>

<img width="512" height="360" alt="2026-05-09_09 07 26" src="https://github.com/user-attachments/assets/2e10614e-194f-4c7d-812f-daf9e76b8af8" />

<br>

<img width="512" height="360" alt="Removal tool" src="https://github.com/user-attachments/assets/08c5add4-818c-4dbb-98ef-cfa5649abc3a" />

<br>
<br>

***

<br>

### Enchantments

Vanilla enchantment behavior has been verified.<br>
Silk Touch and Fortune work as expected.<br>

<img width="512" height="360" alt="Silk Touch" src="https://github.com/user-attachments/assets/13fce3ed-4b42-425d-aab4-e5b15cbe6609" />   <img width="512" height="360" alt="Fortune" src="https://github.com/user-attachments/assets/f00a69e3-0f0a-4b1d-9c6d-00ee2851c77c" />

<br>
<br>

***

<br>

### Ancient Debris drop change

Because of the debris preset’s appearance, dropping the full block felt odd, so Ancient Fragments were added and the default drop was adjusted to keep a similar yield.<br>
Fortune and Silk Touch are respected with this change.<br>

You can turn this off in config if you prefer the vanilla drop.<br>

<img width="512" height="360" alt="2026-05-09_11 48 59" src="https://github.com/user-attachments/assets/4de06146-16c8-4745-bfd2-5415f79b6e4b" />


<br>
<br>

***

<br>

### Vein mining

Compatible with FTB Ultimine, OreHarvester, and VeinMining.<br>

※ OreHarvester can vein-mine at unintended times due to a bug, so some behavior is overridden (toggleable in config). As of 2026/5/10.
<br>

<img width="512" height="360" alt="Vein mining" src="https://github.com/user-attachments/assets/b98b37dc-e766-4eb9-a8ea-da34c7dad9a9" />

<br>
<br>

***

<br>

### Other MOD compatibility

Aside from multiblocks and blocks with highly special logic, most blocks can be registered as regeneration targets.<br>

<br>
<br>
