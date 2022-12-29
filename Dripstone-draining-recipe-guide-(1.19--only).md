RockGen adds the `rockgen:dripstone_draining` recipe type which controls how dripstone can "drain" fluid from blocks. This is like the vanilla Mud to Clay conversion process.

Recipes have several features:

- Matching block type or tag list
- Controlling the displayed particle effect
- Restricting from the nether
- Probability of conversion
- Output block selection including weighted random outputs.


## Example vanilla mud recipe

```json
{
  "type": "rockgen:dripstone_draining",
  "block_to_drain": "minecraft:mud",
  "ultra_warm": false,
  "fluid_particles": "dripping_dripstone_water",
  "probability": 17.578125,
  "result": "minecraft:clay"
}
```

## Block to drain
```json
"block_to_drain": "minecraft:mud",
```

The block to drain is placed above the pointed dripstone so that there is a regular solid block between the block to drain and the pointed dripstone. 

Instead of listing a specific block, a block tag such as `#forge:ores` may be used:

```json
"block_to_drain": "#forge:ores",
```

## Ultra warm dimension restriction (optional)

```json
"ultra_warm": false,
```

The vanilla mud to clay recipe does not work in the nether. This property can be used to restrict your recipes from working in the nether or other dimensions which are considered "ultra warm". Ultra warm dimensions do not allow water to exist.

A value of `false` will prevent the recipe from working in these dimensions. If omitted, the value is `true` by default, which means that the recipe will work in the nether.

## Conversion probability
```json
"probability": 17.578125,
```

Conversion is based on random ticks and a specified probability. The probability is a percentage from 1 to 100%, that a random tick on the dripstone will cause the conversion to occur.
A lower percentage will make it take longer to occur while a higher percentage will make it take less time.

### Calculating the rough time to conversion

The time to conversion will vary randomly and depends on the random tick speed, but you can calculate an average amount of time it will take.

    average_time = (100 / probability) * 68.27

The value `68.27` comes from the [Random Tick](https://minecraft.fandom.com/wiki/Tick#Random_tick) wiki entry which provides an estimation of the average time between random ticks. If the player or server has modified the gamerule `randomTickSpeed` then the calculation will be different.

If your probability is 10%, then on average the conversion will occur in 682.7 seconds (11.4 minutes). Remember this varies significantly, even with this probability it is possible for the conversion to take 1 second, although less likely.

## Displayed particles (optional)

```json
"fluid_particles": "dripping_dripstone_water"
```

Recipes may also control what particle effects are displayed while the conversion is in progress.
The value is a resource location of the particle effect. You may omit this property. The default is `minecraft:dripping_dripstone_water`. 

This effect is shows at the tip of the pointed dripstone. 
It is just cosmetic and does not fill cauldrons.

Not all particle effects are supported. Only simple effects may be used (effects which take no parameters).

## Output

```json
"result": "minecraft:clay"
```

The `"result"` property specifies what block (or blocks) are produced through this conversion. In the example above, a single block is provided but you can provide multiple.

### Random output blocks

The output block can either be specified as a single block (as with the example above and all vanilla recipes), or with a list of options.
This can be done by replacing the `"result"` property in the recipe with a list of blocks. 

For example, the mud recipe could be modified to produce both clay and terracotta:

```json
{
  "type": "rockgen:dripstone_draining",
  "block_to_drain": "minecraft:mud",
  "ultra_warm": false,
  "fluid_particles": "dripping_dripstone_water",
  "probability": 17.578125,
  "result": [
    "minecraft:clay",
    "minecraft:terracotta",
  ]
}
```

Each of clay and terracotta will be chosen roughly 50% of the time.

### Weighted random

Because sometime you might want some outputs to be more likely than others, the output blocks can be weighted. Instead of specifying just the block name as above, we can instead specify an object which contains the block name and a weight value.

```json
{
  "block": "minecraft:clay",
  "weight": 10
}
```

The weight value is relative to other outputs. For example if you have 2 outputs, one with a weight of 10 and the other with a weight of 5, that makes the first output twice (10/5 = 2) as likely to be chosen.

Here is the above example again but this time with clay being chosen 80% of the time

```json
{
  "type": "rockgen:dripstone_draining",
  "block_to_drain": "minecraft:mud",
  "ultra_warm": false,
  "fluid_particles": "dripping_dripstone_water",
  "probability": 17.578125,
  "result": [
    {
      "block": "minecraft:clay",
      "weight": 80
    },
    {
      "block": "minecraft:terracotta",
      "weight": 20
    }
  ]
}
```

