# Base Entries

`version` - Float  
the file version (DO NOT EDIT)  

`dimensions` - List, [Dimension](https://github.com/Oth3r/DirectionHUD/wiki/dimension‐settings.json#dimension-entry)  
list of all loaded dimensions, missing dimensions will be auto generated and added on server launch   



# Custom Entry Types

## Dimension Entry
`id` - String  
the dimension ID / namespace  

`name` - String  
the friendly name of the dimension  

`color` - String  
the hex color of the dimension  


### time
`enabled` - Boolean  
toggles the time and weather modules for the dimension  


### weather


### night-ticks


### Time Frame
`startTick`, `endTick` - Integer  
tick of the start/end of a time frame (0 - 23999)  


***
## Default File (Fabric)
```json
{
  "version": 1.0,
  "dimensions": [
    {
      "id": "minecraft:overworld",
      "name": "Overworld",
      "color": "#55FF55",
      "time": {
        "enabled": true,
        "weather": {
          "enabled": true,
          "night-ticks": {
            "normal": {
              "startTick": 12542,
              "endTick": 0
            },
            "storm": {
              "startTick": 12010,
              "endTick": 0
            },
            "thunderstorm": {
              "startTick": 0,
              "endTick": 24000
            }
          },
          "icons": {
            "day": "☀",
            "night": "☽",
            "storm": "🌧",
            "thunderstorm": "⛈"
          }
        }
      }
    },
    {
      "id": "minecraft:the_nether",
      "name": "Nether",
      "color": "#e8342e",
      "time": {
        "enabled": true,
        "weather": {
          "enabled": false
        }
      }
    },
    {
      "id": "minecraft:the_end",
      "name": "End",
      "color": "#edffb0",
      "time": {
        "enabled": true,
        "weather": {
          "enabled": false
        }
      }
    }
  ],
  "ratios": [
    {
      "dimension-1": {
        "key": "minecraft:overworld",
        "value": 1.0
      },
      "dimension-2": {
        "key": "minecraft:the_nether",
        "value": 8.0
      }
    }
  ]
}
```