RockGen adds the `rockgen:fluid_spread` recipe type which controls what blocks can generate.

Recipes have several features:

- Matching fluid type
- Matching fluid state requirement (Should it be a source block? or flowing? or either?)
- Match block below (Basalt like recipes)
- Target fluid or block type
- Should it apply to falling liquid only?
- Output block selection including weighted random outputs.

Through combinations of these options, you can produce many interesting generation types.

## Specificity

Recipes which specify more conditions to match (such as also requiring a specific block below) are checked before ones that specify fewer conditions.
This means that you can create multiple recipes with the same fluids (for example lava + water) and make some only work in specific conditions. For example: the standard cobble recipe could instead produce andesite if you have bedrock below.

## Example vanilla basalt recipe

```json
{
  "type": "rockgen:fluid_spread",
  "input": {
    "fluid": "minecraft:lava",
    "state": "any"
  },
  "into": {
    "block": "minecraft:blue_ice"
  },
  "above_block": "minecraft:soul_soil",
  "result": "minecraft:basalt"
}
```

## Input type

```json
"input": {
  "fluid": "minecraft:lava",
  "state": "any"
},
```

The input fluid is the fluid which triggers the reaction. It is the fluid that needs to spread. All vanilla recipes use lava as the initiator (including obsidian, but that's a weird one).
Blocks generate at the speed this fluid spreads.

The value for `"fluid"` is a fluid tag name. The ones available in vanilla are `minecraft:water` and `minecraft:lava`. Other mods can add other types.

The value for `"state"` can be one of the following values: `"any"`, `"source"`, or `"flowing"`.
The state condition restricts whether the recipe will match fluids based on whether they are source or flowing blocks.

## Into section

```json
"into": {
  "block": "minecraft:blue_ice"
},
```

The `"into"` section is the other side of the equation. It is the target fluid or block that the input fluid must spread into.

The example above shows a block, but as mentioned this can also be a fluid:

```json
"into": {
  "fluid": "minecraft:water"
}
```

Instead of block IDs, you may also use block tags such as `#forge:ores`:

```json
"into": {
  "block": "#forge:ores"
},
```

## Block below requirement

```json
"above_block": "minecraft:soul_soil",
```

Some recipes (such as the basalt recipe) require that a specific block is underneath the reaction point.
Recipes which do not use this can omit this property.

If specified, the reaction will only happen if the block is below the block where the output would generate.

Instead of block IDs, you may also use block tags such as `#forge:ores`:

```json
"above_block": "#forge:ores"
```

## Output

```json
"result": "minecraft:basalt"
```

The `"result"` property specifies what block (or blocks) are produced through this reaction. In the example above, a single block is provided but you can provide multiple.

### Random output blocks

The output block can either be specified as a single block (as with the example above and all vanilla recipes), or with a list of options.
This can be done by replacing the `"result"` property in the recipe with a list of blocks. 

For example, the basalt recipe could be modified to produce both basalt and smooth basalt:

```json
{
  "type": "rockgen:fluid_spread",
  "input": {
    "fluid": "minecraft:lava",
    "state": "any"
  },
  "into": {
    "block": "minecraft:blue_ice"
  },
  "above_block": "minecraft:soul_soil",
  "result": [
    "minecraft:basalt",
    "minecraft:smooth_basalt"
  ]
}
```

Each of basalt and smooth basalt will be chosen roughly 50% of the time.

### Weighted random

Because sometime you might want some outputs to be more likely than others, the output blocks can be weighted. Instead of specifying just the block name as above, we can instead specify an object which contains the block name and a weight value.

```json
{
  "block": "minecraft:basalt",
  "weight": 10
}
```

The weight value is relative to other outputs. For example if you have 2 outputs, one with a weight of 10 and the other with a weight of 5, that makes the first output twice (10/5 = 2) as likely to be chosen.

Here is the above example again but this time with basalt being chosen 80% of the time

```json
{
  "type": "rockgen:fluid_spread",
  "input": {
    "fluid": "minecraft:lava",
    "state": "any"
  },
  "into": {
    "block": "minecraft:blue_ice"
  },
  "above_block": "minecraft:soul_soil",
  "result": [
    {
      "block": "minecraft:basalt",
      "weight": 80
    },
    {
      "block": "minecraft:smooth_basalt",
      "weight": 20
    }
  ]
}
```

## Stone like recipes

Recipes that should behave like stone generation (generating the block only if the liquid flows down onto another), can specify the `"flowing_down"` property.

```json
"flowing_down": true,
```

These recipes are more restricted than regular recipes. They currently only work with 2 fluids. A fluid and a block will not work.



