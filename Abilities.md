# Abilities System

The core of **CaveCrawlers** allows you to bind powerful active abilities to any item. Whether you want a sword that shoots lightning or a wand that teleports players, you can configure it all directly in-game using commands.

## How to Add an Ability

To add an ability to the item currently in your hand, use the `/cc item edit ability` command followed by the ability name.

**Basic Usage:**
```
/cc item edit ability <ABILITY_NAME>
```

---

## Customizing Abilities (Advanced)

You can customize properties—like mana cost, cooldown, or damage—by adding **data tags** immediately after the ability name.

### ⚠️ Important Syntax Rule

**Do NOT put spaces after the colon (`:`)!**

- ❌ **Wrong:** `{cost: 50}`
    
- ✅ **Correct:** `{cost:50}`
    

Syntax:

The format looks like this: `ABILITY_NAME{option:value,option:value}`.

### Examples

**1. Changing the Mana Cost**
```
/cc item edit ability TRANSMISSION{cost:5}
```

**2. Changing the Name and Description**
```
/cc item edit ability TRANSMISSION{name:"Forward",description:"Teleport Forward"}
```

---

## Universal Ability Options

These parameters can be added to **any** ability in the plugin. They control the basic requirements and display info.

|**Option**|**Description**|**Example**|
|---|---|---|
|`name`|Overrides the display name of the ability in lore/messages.|`{name:"Fire Blast"}`|
|`description`|Sets a custom description text for the ability.|`{description:"Burns enemies!"}`|
|`cost`|The amount of Mana required to cast the ability.|`{cost:50}`|
|`cooldown`|The time (in **milliseconds**) before the ability can be used again.<br><br>  <br><br>_(1000ms = 1 second)_|`{cooldown:5000}`|

---

## Click-Ability Options

These options only apply to abilities that are triggered by clicking (e.g., wands, staffs, or weapons).

### `allowedActions`

This defines **how** the player must click to activate the ability.

- **Type:** List of Actions `[ ]`
- **Available Actions:** `RIGHT_CLICK_AIR`, `RIGHT_CLICK_BLOCK`, `LEFT_CLICK_AIR`, `LEFT_CLICK_BLOCK`, `PHYSICAL` (pressure plates).

Example:
To make an ability trigger only when you left-click:
```
/cc item edit ability BASIC_LASER{allowedActions:[LEFT_CLICK_AIR,LEFT_CLICK_BLOCK]}
```

**Full Example (Combining Universal & Click Options):**
```
/cc item edit ability LIGHTNING{name:"Thor's Hammer",cost:20,cooldown:10000,allowedActions:[LEFT_CLICK_AIR]}
```
