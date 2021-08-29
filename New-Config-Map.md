In this mod, it doesn't use the default config map and config object.
But only very little things are different.

```js
{
  "configurations": {
    "pickup_fluid": [
      {
        "levelProvider": {
          "level": 2,
          "name": "ENGINEERING",
          "isTag": false,
          "type": "AOALevel"
        },
        "target": {
          "amount": 1000,
          "nbt": "",
          "name": "minecraft:lava",
          "isTag": false,
          "type": "Fluid"
        }
      }
    ]
  }
}```