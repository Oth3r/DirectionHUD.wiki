the global-dest.json file, requires destination.global to be enabled in the config

# Base Entries

`version` - Float  
the file version (DO NOT EDIT)  

`inbox` - List<[Dest](https://github.com/Oth3r/DirectionHUD/wiki/global-dest.json#dest)>  
list of global destinations for all players   

# Custom Entry Types
### Dest
`name` - String  
`color` - String  
HEX color string  
`x` - Integer  
`y` - Integer  
Optional  
`z` - Integer  
`dimension` - String  

***
# Example JSON
```json
{
  "version": 1.0,
  "destinations": [
    {
      "name": "mainIsland",
      "color": "#8c04dd",
      "x": -86,
      "z": -527,
      "dimension": "minecraft:overworld"
    },
    {
      "name": "netherHUB",
      "color": "#d40000",
      "x": 504,
      "y": 71,
      "z": -293,
      "dimension": "minecraft:overworld"
    },
    {
      "name": "endShip",
      "color": "#fffccc",
      "x": -2123,
      "y": 81,
      "z": -234,
      "dimension": "minecraft:the_end"
    }
  ]
}
```