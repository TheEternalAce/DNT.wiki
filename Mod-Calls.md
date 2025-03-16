# Mod Calls
## addDamageElement
Usage: Add default damage types to an Item, Projectile, or NPC.

Where to call: SetStaticDefaults.

`args[]`

`1 (string): Choose what entity to add a damage type to. ("item", "projectile", or "npc")`

`2 (int): The entity's type.`

`3 (int[]): The damage types to add.`

## addResistElemeny
Usage: Add default damage type resistances to a NPC.

Where to call: SetStaticDefaults.

`args[]`

`1 (int): The NPC's type.`

`2 (int[]): The damage types to add resistances to.`

## addImmuneElement
Usage: Add default damage type immunities to a NPC.

Where to call: SetStaticDefaults.

`args[]`

`1 (int): The NPC's type.`

`2 (int[]): The damage types to add immunity to.`

## addVulnerableElement
Usage: Add a default damage type vulnerabilities to a NPC.

Where to call: SetStaticDefaults.

`args[]`

`1 (int): The NPC's type.`

`2 (int[]): The damage types to add vulnerability to.`

## addTemporaryDamageElement
Usage: Add damage types to an Item, Projectile, or NPC during gameplay.

`args[]`

`1 (string): Choose what entity to add a damage type to. ("item", "projectile", or "npc")`

`2 (int): The entity's type.`

`3 (int[]): The damage types to add.`

## addTemporaryResistElement
Usage: Add damage type resistances to a NPC during gameplay.

`args[]`

`1 (int): The NPC's type.`

`2 (int[]): The damage types to add resistances to.`

## addTemporaryImmuneElement
Usage: Add damage type immunities to a NPC during gameplay.

`args[]`

`1 (int): The NPC's type.`

`2 (int[]): The damage types to add immunity to.`

## addTemporaryVulnerableElement
Usage: Add a damage type vulnerabilities to a NPC during gameplay.

`args[]`

`1 (int): The NPC's type.`

`2 (int[]): The damage types to add vulnerability to.`