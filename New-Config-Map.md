In this mod, it doesn't use the default config map and config object.
But only very little things are different.

```js
{
  "configurations": { //instead of configs, it is called configurations
    "pickup_fluid": [ //this is the key and value of the map, dividing the config file to different sections for different things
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
}
```