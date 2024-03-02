# Creating custom tools/weapons
## Support
If you need more support come to the [KubeJS discord!](https://discord.gg/lat)

## Crossbow
A vanilla like crossbow that can support any type of arrows tagged with `#minecraft:arrow`
```js
// This will create a crossbow item without a texture named `kubejs:test_crossbow`
StartupEvents.registry("item", (event) => {
    event.create("test_crossbow", "crossbow");
});
```
## Fishing Rod
A vanilla like fishing rod that can fish like any other rod
```js
// This will create a fishing rod item without a texture named `kubejs:test_fishingrod`
StartupEvents.registry("item", (event) => {
    event.create("test_fishingrod", "fishingrod");
});
```
## Paxel
A paxel that can break pickaxe, shovel, and axe blocks
```js
// This will create a paxel item without a texture named `kubejs:test_paxel`
StartupEvents.registry("item", (event) => {
    event.create("test_paxel", "paxel");
});
```
## Scythe
A scythe, similar to a sword with larger sweeping attacks
```js
// This will create a scythe item without a texture named `kubejs:test_scythe`
StartupEvents.registry("item", (event) => {
    event.create("test_scythe", "scythe");
});
```
## Sickle
A sickle can break grass like blocks in a specified range around the center block
```js
// This will create a sickle item without a texture named `kubejs:test_sickle` and with a range of 5, if no range is specified it will default to 3
StartupEvents.registry("item", (event) => {
    event.create("test_sickle", "sickle").range(5);
});
```
## Watering Can
A watering can can water farmland or crops to make them grow faster
```js
// This will create a watering can item without a texture named `kubejs:test_wateringcan`, with a range of 5, and a growth/watering chance of 100%. If no range is specified it will default to 3. If no chance is specified it will default to 100
StartupEvents.registry("item", (event) => {
    event.create("test_wateringcan", "wateringcan").range(5).chance(20);
});
```