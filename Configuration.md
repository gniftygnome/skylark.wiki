
# Skylark Configuration

## How it works

Skylark is intended to be a pure server-side mod, at least for now.  Therefore there is not configuration GUI.  Instead you will need to configure the mod via its configuration file (typically in the server's home directory under a sub-directory named `config`).  The file will be named `skylark.toml`.  See further below for an example configuration you can use if you want to preconfigure the mod.


## Configuration options

### spawnPlatform

ArrayList of String values which should each be valid Minecraft Identifiers for a placeable feature.  Technically, they must be configured features, not placed features, but you can ignore this if you do not know what it means.

The default is a long list of Minecraft tree types.

Example:
`spawnPlatform = ["minecraft:grass_block", "dark_oak"]`


### spawnRingRadius

Distance from the origin (0, 0) to the ring where players' starting features are placed.  Players will be spawned as far apart as possible given existing placements in the ring (f.e., the first two players will be 2 * spawnRingRadius apart).  Do not specify a negative number.  The special case value `0` means to place all players on a single feature at the origin.

Default: 0

Example:
`spawnRingRadius = 1000`


### spawnHeight

The height (altitude) to place spawn features in the Overworld.  This number must be above minY (typically, -63) and far enough below the max build height to allow space for the features to generate (typically anywhere below 200 should be OK).

Default: 120

Example:
`spawnHeight = 88`


## Example configuration

Here's the default configuration, with comments.  You can use this file to configure Skylark ... but Cloth Config will delete all the comments.  If you know how to disable that, please tell me...

```toml
#
# Skylark mod default configuration
#

# spawnPlatform
#
# This is the list of features Skylark will randomly select from whenever it needs to place a spawn platform.
# Features should be valid Minecraft Identifiers.  You can omit "minecraft:" if you like.
#
# Valid feature types as of this writing:
#   Any solid block.  The spawn feature will be placed as just one of the selected block.
#   Any configured feature.  F.e. trees, shrubs, cactus, etc.  (But watch out if it breaks for lack of soil.)
#   Structure features are not supported at this time.
#
spawnPlatform = ["acacia", "azalea_tree", "birch", "dark_oak", "fancy_oak", "fancy_oak_bees", "jungle_tree", "mangrove", "tall_mangrove", "mega_jungle_tree", "mega_pine", "mega_spruce", "oak", "pine", "spruce", "super_birch_bees"]

# spawnRingRadius
#
# This is the distance from origin (0, 0) to the circle on which player spawn positions will be allocated.
# The placement pattern is similar to E, W, N, S, NE, SE, SW, NW, NNE, ENE, ESE, SSE, SSW, wSW, WNW, NNW.
#
# Setting the radius to 0 (its default value) causes all players to spawn on a single feature at the origin.
# This or fairly small radius values are the only way to have spawn points in fully force loaded chunks.
#
spawnRingRadius = 0

# spawnHeight
#
# The spawn height sets the Y value at which the bottoms of the spawn features are placed.  The value must
# not be below the bottom of the world or high enough to cause features to attempt to place beyond the top
# of the world.  (Practically speaking, keep it between -60 and 200 and it should be fine.)
#
spawnHeight = 120
```