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

---

## List of Abilities

Below is a comprehensive list of all available abilities in CaveCrawlers, including their IDs, default descriptions, and customizable options.

### TRANSMISSION
**Description:** Teleport ahead of you  
**Options:**  
- `blocks` (double): Distance to teleport (default: 8)

### ETHER_TRANSMISSION
**Description:** Teleport ahead of you  
**Options:**  
- `blocks` (double): Distance to teleport (default: 12)

### PORTABLE_SHOP
**Description:** Open a portable shop  
**Options:**  
- `allowedActions` (array): Click actions to trigger

### SUPER_PORTABLE_SHOP
**Description:** Open a portable shop, allowing you to select items to buy automatically by right clicking. Requires Rank  
**Options:**  
- `allowedActions` (array): Click actions to trigger

### FREEZE
**Description:** Freeze mobs near you  
**Options:** (PotionAbility)  
- `duration` (int): Effect duration in ticks  
- `amplifier` (int): Effect strength  
- `potionEffectType` (PotionEffectType): Type of potion effect  
- `range` (double): Effect range (0 for self)  
- `target` (string): "self", "players", "mobs", "all"  
- `allowedActions` (array): Click actions to trigger

### MYTHIC_SKILL
**Description:** Activate your mythic skill!  
**Options:**  
- `skillName` (string): Name of the mythic skill to activate  
- `allowedActions` (array): Click actions to trigger

### HULK
**Description:** Jump up and Smash down  
**Options:** (ScalingClickAbility)  
- `statToScale` (StatType): Stat to scale damage with (default: INTELLIGENCE)  
- `baseAbilityDamage` (double): Base damage  
- `abilityScaling` (double): Scaling multiplier  
- `crit` (boolean): Whether damage is critical (default: false)  
- `powerY` (double): Jump height  
- `radius` (int): Smash radius  
- `allowedActions` (array): Click actions to trigger

### ERROR_SCYTHE_ABILITY
**Description:** Shoot error  
**Options:**  
- `allowedActions` (array): Click actions to trigger

### ERROR_BOOM
**Description:** Does BOOM  
**Options:** (ScalingClickAbility)  
- `statToScale` (StatType): Stat to scale damage with (default: INTELLIGENCE)  
- `baseAbilityDamage` (double): Base damage (default: 1000)  
- `abilityScaling` (double): Scaling multiplier (default: 5)  
- `crit` (boolean): Whether damage is critical (default: false)  
- `allowedActions` (array): Click actions to trigger

### BASIC_LASER
**Description:** Shoot Laser  
**Options:** (ScalingClickAbility + LaserAbility)  
- `statToScale` (StatType): Stat to scale damage with (default: INTELLIGENCE)  
- `baseAbilityDamage` (double): Base damage (default: 100)  
- `abilityScaling` (double): Scaling multiplier (default: 0.1)  
- `crit` (boolean): Whether damage is critical (default: false)  
- `particle` (Particle): Particle effect (default: END_ROD)  
- `range` (int): Laser range (default: 16)  
- `allowedActions` (array): Click actions to trigger

### ZOMBIE_SWORD_HEAL
**Description:** Heals you for [amount]  
**Options:** (ChargedItemAbility)  
- `maxCharges` (int): Maximum charges (default: 4)  
- `chargeTime` (long): Time to recharge in ticks (default: 5000)  
- `healAmount` (double): Flat heal amount  
- `healPercent` (double): Percentage of max health to heal  
- `allowedActions` (array): Click actions to trigger

### TARGET_MOB
**Description:** makes mobs battle  
**Options:**  
- `allowedActions` (array): Click actions to trigger

### POTION
**Description:** Edit this!  
**Options:** (PotionAbility)  
- `duration` (int): Effect duration in ticks (default: 1)  
- `amplifier` (int): Effect strength (default: 1)  
- `potionEffectType` (PotionEffectType): Type of potion effect (default: GLOWING)  
- `range` (double): Effect range (0 for self) (default: 10)  
- `target` (string): "self", "players", "mobs", "all" (default: "players")  
- `allowedActions` (array): Click actions to trigger

### LIGHTNING
**Description:** Strike Lightning on click  
**Options:** (ScalingClickAbility + LightningRodAbility)  
- `statToScale` (StatType): Stat to scale damage with (default: INTELLIGENCE)  
- `baseAbilityDamage` (double): Base damage (default: 100)  
- `abilityScaling` (double): Scaling multiplier (default: 10)  
- `crit` (boolean): Whether damage is critical (default: false)  
- `radius` (int): Lightning strike radius (default: 5)  
- `allowedActions` (array): Click actions to trigger

### SPIRIT_SPECTRE
**Description:** Shoots a guided spirit bat, following your aim and exploding for 2,000 damage.  
**Options:** (ScalingClickAbility + SpiritSpectreAbility)  
- `statToScale` (StatType): Stat to scale damage with (default: INTELLIGENCE)  
- `baseAbilityDamage` (double): Base damage  
- `abilityScaling` (double): Scaling multiplier  
- `crit` (boolean): Whether damage is critical (default: false)  
- `radius` (int): Explosion radius (default: 5)  
- `allowedActions` (array): Click actions to trigger

### FIRE_SPIRAL
**Description:** Shoots a spiral of fire!  
**Options:** (ScalingClickAbility)  
- `statToScale` (StatType): Stat to scale damage with (default: INTELLIGENCE)  
- `baseAbilityDamage` (double): Base damage  
- `abilityScaling` (double): Scaling multiplier  
- `crit` (boolean): Whether damage is critical (default: false)  
- `allowedActions` (array): Click actions to trigger

### EARTH_SHOOTER
**Description:** Takes the blocks around you shoots them towards your enemies!  
**Options:**  
- `radius` (int): Block collection radius (default: 5)  
- `allowedActions` (array): Click actions to trigger

### REAPER_IMPACT
**Description:** §fTeleport §a10 blocks §fahead §fof you. §fimplode dealing §c10,000 §c❁ §cDamage §fto nearby enemies §fand granting an §6❤ Absorption §fshield for §e5 §fseconds.  
**Options:** (ScalingClickAbility + SoulReaperAbility)  
- `statToScale` (StatType): Stat to scale damage with (default: INTELLIGENCE)  
- `baseAbilityDamage` (double): Base damage (default: 1000)  
- `abilityScaling` (double): Scaling multiplier (default: 5)  
- `crit` (boolean): Whether damage is critical (default: false)  
- `blocks` (double): Teleport distance  
- `damage` (int): Explosion damage  
- `absorptionTime` (int): Absorption shield duration in seconds  
- `allowedActions` (array): Click actions to trigger

### SHORT_BOW
**Description:** Instantly Shoots  
**Options:**  
- `allowedActions` (array): Click actions to trigger (default: all click actions)

### SHORT_MULTI_SHOT
**Description:** Shoots multiple arrows  
**Options:** (MultiShotAbility)  
- `amount` (int): Number of arrows  
- `maxPowerTime` (long): Max power time  
- `maxPower` (double): Max power multiplier  
- `yawDiff` (int): Yaw difference between arrows  
- `multiShotAbility` (MultiShotAbility): Nested ability settings

### MIDAS
**Description:** Cast a wave of blocks in the direction you are facing! Dealing damage.  
**Options:** (ScalingClickAbility + MidasAbility)  
- `statToScale` (StatType): Stat to scale damage with (default: DEFENSE)  
- `baseAbilityDamage` (double): Base damage  
- `abilityScaling` (double): Scaling multiplier  
- `crit` (boolean): Whether damage is critical (default: false)  
- `material` (Material): Block material (default: GOLD_BLOCK)  
- `allowedActions` (array): Click actions to trigger

### FINAL_BOOM
**Description:** Does BOOM  
**Options:**  
- `damage` (int): Fixed damage amount (default: 10000)  
- `allowedActions` (array): Click actions to trigger

### ARROW_SPIRAL
**Description:** Shoots an arrow with a Spiral around it  
**Options:**  
- `amountOfLines` (double): Number of spiral lines (default: 8)  
- `maxDistance` (double): Max spiral distance (default: 100)  
- `radius` (double): Spiral radius (default: 1)  
- `loopiness` (double): Spiral loopiness (default: 1)  
- `projectileVelocity` (double): Arrow velocity (default: 2)  
- `resolution` (double): Spiral resolution (default: 10)  
- `mainParticle` (Particle): Main particle effect (default: SOUL)  
- `sideParticles` (array): Side particle effects (default: [SOUL_FIRE_FLAME, FLAME])  
- `allowedActions` (array): Click actions to trigger

---

## Custom Abilities

You can create custom abilities in two ways:

1. **Using MythicMobs Skills** — Leverage the MYTHIC_SKILL ability to integrate existing MythicMobs skills.
2. **Using the Plugin API** — Register a new ability programmatically through the CaveCrawlers API for advanced customization.

