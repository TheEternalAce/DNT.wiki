# Mod Calls
## addDamageElement
Usage: Add default damage types to an Item, Projectile, or NPC.

Where to call: SetStaticDefaults.

`args[]`

`1 (string): Choose what entity to add a damage type to. ("item", "projectile", or "npc")`

`2 (int): The entity's type.`

`3 (int[]): The damage types to add.` [See here](https://github.com/TheEternalAce/DNT/wiki/Element-ID's).

## addResistElemeny
Usage: Add default damage type resistances to a NPC.

Where to call: SetStaticDefaults.

`args[]`

`1 (int): The NPC's type.`

`2 (int[]): The damage types to add resistances to.` [See here](https://github.com/TheEternalAce/DNT/wiki/Element-ID's).

## addImmuneElement
Usage: Add default damage type immunities to a NPC.

Where to call: SetStaticDefaults.

`args[]`

`1 (int): The NPC's type.`

`2 (int[]): The damage types to add immunity to.` [See here](https://github.com/TheEternalAce/DNT/wiki/Element-ID's).

## addVulnerableElement
Usage: Add a default damage type vulnerabilities to a NPC.

Where to call: SetStaticDefaults.

`args[]`

`1 (int): The NPC's type.`

`2 (int[]): The damage types to add vulnerability to.` [See here](https://github.com/TheEternalAce/DNT/wiki/Element-ID's).

## addTemporaryDamageElement
Usage: Add damage types to an Item, Projectile, or NPC during gameplay.

`args[]`

`1 (string): Choose what entity to add a damage type to. ("item", "projectile", or "npc")`

`2 (int): The entity's type.`

`3 (int[]): The damage types to add.` [See here](https://github.com/TheEternalAce/DNT/wiki/Element-ID's).

## addTemporaryResistElement
Usage: Add damage type resistances to a NPC during gameplay.

`args[]`

`1 (int): The NPC's type.`

`2 (int[]): The damage types to add resistances to.` [See here](https://github.com/TheEternalAce/DNT/wiki/Element-ID's).

## addTemporaryImmuneElement
Usage: Add damage type immunities to a NPC during gameplay.

`args[]`

`1 (int): The NPC's type.`

`2 (int[]): The damage types to add immunity to.` [See here](https://github.com/TheEternalAce/DNT/wiki/Element-ID's).

## addTemporaryVulnerableElement
Usage: Add a damage type vulnerabilities to a NPC during gameplay.

`args[]`

`1 (int): The NPC's type.`

`2 (int[]): The damage types to add vulnerability to.` [See here](https://github.com/TheEternalAce/DNT/wiki/Element-ID's).