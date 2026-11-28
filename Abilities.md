# Abilities System

The core of **CaveCrawlers** allows you to bind powerful active abilities to any item. Whether you want a sword that shoots lightning, a wand that teleports players, or an item that runs a command, you can configure it all directly in-game using commands.

## How to Add an Ability

To add an ability to the item currently in your hand, use the `/cc item edit ability` command followed by the ability name.

**Basic Usage:**
```
/cc item edit ability <ABILITY_NAME>
```

Press **TAB** while typing: the command suggests ability names, then setting names after `{` or `,`, then values (particles, materials, stats, `true`/`false`) after `option:`.

---

## Customizing Abilities (Advanced)

You can customize properties (like mana cost, cooldown, or damage) by adding **settings** right after the ability name, written like JSON:

```
ABILITY_NAME{option:value,option:value}
```

The syntax is forgiving. All of these work and mean the same thing:

```
/cc item edit ability TRANSMISSION{cost:50,name:"Forward"}
/cc item edit ability TRANSMISSION{cost: 50, name: "Forward"}
/cc item edit ability TRANSMISSION{"cost": 50, "name": "Forward"}
```

- Spaces are allowed anywhere between settings.
- Quotes around option names are optional.
- Text values only need quotes when they contain spaces or symbols, e.g. `name:"Fire Blast"`. Single quotes work too: `name:'Fire Blast'`.
- Lists use square brackets: `allowedActions:[LEFT_CLICK_AIR,LEFT_CLICK_BLOCK]`.
- Unknown options are ignored. An invalid value (like `particle:NOT_A_PARTICLE` or `cost:-5`) is rejected with `ERROR! ABILITY NOT FOUND OR SYNTAX ERROR!` and the item is left unchanged.

### Examples

**1. Changing the Mana Cost**
```
/cc item edit ability TRANSMISSION{cost:5}
```

**2. Changing the Name and Description**
```
/cc item edit ability TRANSMISSION{name:"Forward", description:"Teleport Forward"}
```

---

## Universal Ability Options

These options work on **every** ability.

|**Option**|**Description**|**Example**|
|---|---|---|
|`name`|Overrides the display name of the ability in lore/messages.|`{name:"Fire Blast"}`|
|`description`|Sets a custom description text for the ability.|`{description:"Burns enemies!"}`|
|`cost`|Mana required to cast the ability. Must be 0 or more.|`{cost:50}`|
|`cooldown`|Time in **milliseconds** before the ability can be used again (1000ms = 1 second). Must be 0 or more.|`{cooldown:5000}`|

---

## Click-Ability Options

These options apply to every ability triggered by clicking (all abilities below except the bow multi-shots `HURRICANE_SHOT`, `FURY_SHOT` and `DOUBLE_SHOT`).

|**Option**|**Description**|**Example**|
|---|---|---|
|`allowedActions`|Which clicks trigger the ability. Values: `RIGHT_CLICK_AIR`, `RIGHT_CLICK_BLOCK`, `LEFT_CLICK_AIR`, `LEFT_CLICK_BLOCK`, `PHYSICAL` (pressure plates).|`{allowedActions:[LEFT_CLICK_AIR,LEFT_CLICK_BLOCK]}`|
|`displayAction`|Text shown in the lore next to the ability name. By default it is worked out from `allowedActions` (`RIGHT CLICK`, `LEFT CLICK` or `CLICK`).|`{displayAction:"SNEAK RIGHT CLICK"}`|

**Full Example (Combining Universal & Click Options):**
```
/cc item edit ability LIGHTNING{name:"Thor's Hammer", cost:20, cooldown:10000, allowedActions:[LEFT_CLICK_AIR]}
```

### Damage Scaling Options

Abilities marked **(Scaling)** below deal damage that scales with a stat and also accept:

|**Option**|**Description**|
|---|---|
|`statToScale`|Stat the damage scales with, e.g. `INTELLIGENCE`, `STRENGTH`, `DEFENSE` (case does not matter).|
|`baseAbilityDamage`|Base damage (number).|
|`abilityScaling`|Scaling multiplier (number).|
|`crit`|Whether the damage can crit, `true` or `false` (default: `false`).|

---

## List of Abilities

Every ability below also accepts the universal options, and click abilities accept the click options. Defaults are the values used when an option is not set.

### COMMAND
**Description:** Runs a command when the item is clicked. Lets admins make items that do anything a command can.  
**Options:**
- `command` (text): The command to run, with or without the leading `/`. `%player%` is replaced with the player's name, and PlaceholderAPI placeholders work when PlaceholderAPI is installed.
- `console` (true/false): Run the command as the console instead of the player (default: `false`, runs as the player with the player's permissions).

If the command is empty or does not exist, no mana is spent and no cooldown starts.

```
/cc item edit ability COMMAND{command:"spawn", name:"Go Home"}
/cc item edit ability COMMAND{command:"give %player% diamond 1", console:true, cooldown:60000}
```

> ⚠️ With `console:true` the command runs with full console power. Only use placeholders players cannot change (like `%player%`). Placeholders such as nicknames are typed by players and end up inside a console command.

### TRANSMISSION

[[images/abilities/transmission.gif|alt=TRANSMISSION in action]]

**Description:** Teleport ahead of you  
**Options:**
- `blocks` (number): Distance to teleport (default: 8)

### ETHER_TRANSMISSION

[[images/abilities/ether_transmission.gif|alt=ETHER_TRANSMISSION in action]]

**Description:** Teleport ahead of you or to targeted block while sneaking  
**Options:**
- `blocks` (number): Distance to teleport (default: 12)
- `maxDistance` (whole number): Max distance to the targeted block while sneaking (default: 60)
- `particle` (Particle): Particle effect (default: PORTAL)

### PORTABLE_SHOP

[[images/abilities/portable_shop.gif|alt=PORTABLE_SHOP in action]]

**Description:** Open a portable shop. Needs the `cavecrawlers.portableshop` permission.  
**Options:**
- `shopId` (text): Shop to open. When not set, the item's `shopId` NBT tag is used.

### SUPER_PORTABLE_SHOP / AUTO_PORTABLE_SHOP
**Description:** Open a portable shop, allowing you to select items to buy automatically by right clicking. Requires Rank  
**Options:**
- `shopId` (text): Shop to open. When not set, the item's `shopId` NBT tag is used.
- `slotId` (whole number): Shop slot to buy automatically. When not set, the item's `slotId` NBT tag is used.
- `silent` (true/false): Buy without purchase messages (default: `true`)

### AUTO_FULL_SHOP
**Description:** Open a portable shop. Automatically buys all items. Requires Rank  
**Options:** Same as AUTO_PORTABLE_SHOP.

### POTION

[[images/abilities/potion.gif|alt=POTION in action]]

**Description:** Edit this!  
**Options:**
- `duration` (whole number): Effect duration in ticks (default: 1)
- `amplifier` (whole number): Effect strength (default: 1)
- `potionEffectType` (Potion effect): Type of potion effect, e.g. `SPEED` (default: GLOWING)
- `range` (number): Effect range, 0 for self (default: 10)
- `target` (text): `self`, `players`, `mobs` or `all` (default: `players`)

### FREEZE

[[images/abilities/freeze.gif|alt=FREEZE in action]]

**Description:** Freeze mobs near you  
**Options:** Same as POTION (defaults: `duration:100`, `amplifier:5`, `potionEffectType:SLOWNESS`, `range:5`, `target:"mobs"`)

### BUFF

[[images/abilities/buff.gif|alt=BUFF in action]]

**Description:** Increase a stat for a while  
**Options:**
- `statType` (Stat): Stat to increase (default: STRENGTH)
- `amount` (whole number): How much to add (default: 10)
- `activeTime` (whole number): Duration in milliseconds (default: 10000)
- `sound` (Sound): Sound played on use (default: ENTITY_WOLF_GROWL)

### MYTHIC_SKILL

[[images/abilities/mythic_skill.gif|alt=MYTHIC_SKILL in action]]

**Description:** Activate your mythic skill! Only available when MythicMobs is installed.  
**Options:**
- `mythicSkill` (text): Name of the MythicMobs skill to cast (default: SummonSkeletons)

### BASIC_LASER

[[images/abilities/basic_laser.gif|alt=BASIC_LASER in action]]

**Description:** Shoot Laser  
**Options:** (Scaling: INTELLIGENCE, base 100, scaling 0.1)
- `particle` (Particle): Particle effect (default: END_ROD)
- `range` (whole number): Laser range in blocks (default: 16)

### GOLDEN_LASER
**Description:** Shoots golden laser  
**Options:** Universal and click options only.

### LIGHTNING

[[images/abilities/lightning.gif|alt=LIGHTNING in action]]

**Description:** Strike Lightning on click  
**Options:** (Scaling: INTELLIGENCE, base 100, scaling 10)
- `radius` (whole number): Lightning strike radius (default: 5)

### HULK

[[images/abilities/hulk.gif|alt=HULK in action]]

**Description:** Jump up and Smash down  
**Options:** (Scaling: STRENGTH, base 1000, scaling 10)
- `powerY` (number): Jump height (default: 2)
- `radius` (number): Smash radius (default: 5)
- `particle` (Particle): Smash particle (default: EXPLOSION)

### SAND_STORM

[[images/abilities/sand_storm.gif|alt=SAND_STORM in action]]

**Description:** Summons a circle of blocks around you, expanding outward and dealing damage!  
**Options:** (Scaling: STRENGTH, base 10000, scaling 2)
- `material` (Material): Main block (default: SAND)
- `fillerMaterial` (Material): Alternating block (default: RED_SAND)
- `particle` (Particle): Main particle (default: CLOUD)
- `secondaryParticle` (Particle): Secondary particle (default: FLAME)
- `radius` (number): Starting radius (default: 2)
- `blocks` (whole number): How far the storm expands (default: 8)

### MIDAS_STAFF / SHIELD_THROW

[[images/abilities/midas_staff.gif|alt=MIDAS_STAFF in action]]

**Description:** Cast a wave of blocks in the direction you are facing! Dealing damage.  
**Options:** (Scaling: DEFENSE, base 10000, scaling 2)
- `material` (Material): Block material (default: GOLD_BLOCK)

### SPIRIT_SPECTRE

[[images/abilities/spirit_spectre.gif|alt=SPIRIT_SPECTRE in action]]

**Description:** Shoots a guided spirit bat, following your aim and exploding for 2,000 damage.  
**Options:** (Scaling: INTELLIGENCE, base 100, scaling 10)
- `radius` (whole number): Explosion radius (default: 5)

### FIRE_SPIRAL

[[images/abilities/fire_spiral.gif|alt=FIRE_SPIRAL in action]]

**Description:** Shoots a spiral of fire!  
**Options:** (Scaling: INTELLIGENCE, base 100, scaling 10)
- `distance` (number): How far the spiral travels (default: 8)
- `radius` (number): Spiral radius (default: 1)
- `metersPerSecond` (number): Forward speed (default: 1.5)
- `radiansPerSecond` (number): Spin speed (default: 9.42, about 3π)
- `period` (number): Seconds between steps (default: 0.05)

### REAPER_IMPACT

[[images/abilities/reaper_impact.gif|alt=REAPER_IMPACT in action]]

**Description:** Teleport 10 blocks ahead of you, implode dealing 10,000 Damage to nearby enemies and granting an Absorption shield for 5 seconds.  
**Options:** (Scaling: INTELLIGENCE, base 1000, scaling 5)
- `blocks` (number): Teleport distance (default: 10)

### ERROR_BOOM

[[images/abilities/error_boom.gif|alt=ERROR_BOOM in action]]

**Description:** Does BOOM  
**Options:** (Scaling: INTELLIGENCE, base 1000, scaling 5)

### FINAL_BOOM
**Description:** Does BOOM. Deals fixed damage to every mob within 3 blocks of you, ignoring your stats.  
**Options:**
- `damage` (whole number): Damage dealt to each mob (default: 10000)

### ERROR_SCYTHE_ABILITY

[[images/abilities/error_scythe_ability.gif|alt=ERROR_SCYTHE_ABILITY in action]]

**Description:** Shoot error  
**Options:** Universal and click options only.

### EARTH_SHOOTER
**Description:** Takes the blocks around you shoots them towards your enemies!  
**Options:**
- `radius` (whole number): Block collection radius (default: 5)

### ZOMBIE_SWORD_HEAL

[[images/abilities/zombie_sword_heal.gif|alt=ZOMBIE_SWORD_HEAL in action]]

**Description:** Heals you for [amount]. Uses charges instead of a cooldown.  
**Options:**
- `healAmount` (number): Flat heal amount (default: 120)
- `healPercent` (number): Percentage of max health to heal (default: 5)
- `maxCharges` (whole number): Maximum charges (default: 4)
- `chargeTime` (whole number): Time for one charge to come back, in milliseconds (default: 5000)

The description is always rebuilt from `healAmount` and `healPercent`, so a custom `description` is replaced.

### TARGET_MOB

[[images/abilities/target_mob.gif|alt=TARGET_MOB in action]]

**Description:** makes mobs battle  
**Options:** Universal and click options only.

### ARROW_SPIRAL

[[images/abilities/arrow_spiral.gif|alt=ARROW_SPIRAL in action]]

**Description:** Shoots an arrow with a Spiral around it  
**Options:**
- `amountOfLines` (number): Number of spiral lines (default: 8)
- `maxDistance` (number): Max spiral distance (default: 100)
- `radius` (number): Spiral radius (default: 1)
- `loopiness` (number): Spiral loopiness (default: 1)
- `projectileVelocity` (number): Arrow velocity (default: 2)
- `resolution` (number): Spiral resolution (default: 10)
- `mainParticle` (Particle): Main particle effect (default: SOUL)
- `sideParticles` (list of Particles): Side particle effects (default: `[SOUL_FIRE_FLAME,FLAME]`)

### SHORT_BOW

[[images/abilities/short_bow.gif|alt=SHORT_BOW in action]]

**Description:** Instantly Shoots  
**Options:** Universal and click options only (default `allowedActions`: all clicks).

### MULTI_SHORT_BOW

[[images/abilities/multi_short_bow.gif|alt=MULTI_SHORT_BOW in action]]

**Description:** Instantly Shoots, firing several arrows at once  
**Options:** Click options, plus the multi-shot options below (default: `amount:3`).

### HURRICANE_SHOT / FURY_SHOT / DOUBLE_SHOT

[[images/abilities/hurricane_shot.gif|alt=HURRICANE_SHOT in action]]

**Description:** Shoots multiple arrows when you fire a bow (not a click ability).  
**Options:**
- `amount` (whole number): Number of arrows (defaults: HURRICANE_SHOT 5, FURY_SHOT 3, DOUBLE_SHOT 2)
- `maxPowerTime` (whole number): Draw time in milliseconds for full power (default: 1000)
- `maxPower` (number): Max power multiplier (default: 3)
- `yawDiff` (whole number): Angle between arrows (defaults: HURRICANE_SHOT 5, FURY_SHOT/DOUBLE_SHOT 4)

### MULTI_ABILITY
**Description:** Puts several click abilities on one item. Each click runs the abilities whose `allowedActions` match that click, so one item can do one thing on right click and another on left click.  
**Options:**
- `abilities` (list of ability IDs): The click abilities to combine. Each entry can have its own settings. Inside an entry, use single quotes for text.

The item's own `allowedActions` are taken from its abilities.

```
/cc item edit ability MULTI_ABILITY{abilities:["BASIC_LASER", "TRANSMISSION{name:'Dash', allowedActions:[LEFT_CLICK_AIR,LEFT_CLICK_BLOCK]}"]}
```

---

## Custom Abilities

You can create custom abilities in three ways:

1. **Using commands** — The COMMAND ability runs any command (as the player or the console) when the item is clicked.
2. **Using MythicMobs Skills** — The MYTHIC_SKILL ability casts an existing MythicMobs skill.
3. **Using the Plugin API** — Register a new ability through the CaveCrawlers API. Mark fields with `@Setting` to make them configurable with `{option:value}` and to get tab completion for them automatically.
