The config for hiding trackers from certain items is stored in `config/strange_items_hidden.json`.

They are formatted as such:
```json
{
  "conditions": []
}
```
By default, contains an empty array called `conditions`.

Each condition is formatted like this:
```json
{
  "items": [],
  "trackers": []
}
```
`items` is a list of items to target.

`trackers` is a list of trackers to hide.

For example, a condition to hide `Times Dropped` and `Blocks Mined` from a `Copper Pickaxe` and `Diamond Shovel` would look like this:
```json
{
  "items": [
    "minecraft:copper_pickaxe",
    "minecraft:diamond_shovel"
  ],
  "trackers": [
    "strangeitems:times_dropped",
    "strangeitems:blocks_mined"
  ]
}
```
These conditions need to be placed into the `conditions` array.

Here is an example of how `strange_items_hidden.json` should look:
```json
{
  "conditions": [
    {
      "items": [
        "minecraft:netherite_helmet",
        "minecraft:netherite_leggings",
        "minecraft:netherite_boots",
        "minecraft:diamond_helmet",
        "minecraft:diamond_leggings",
        "minecraft:diamond_boots"
      ],
      "trackers": [
        "strangeitems:blocks_mined",
        "strangeitems:times_dropped",
        "strangeitems:mobs_hit"
      ]
    },
    {
      "items": [
        "minecraft:diamond_hoe",
        "minecraft:netherite_hoe"
      ],
      "trackers": [
        "strangeitems:mobs_killed"
      ]
    }
  ]
}
```