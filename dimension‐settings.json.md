# Base Entries

`version` - Float  
the file version (DO NOT EDIT)  

`dimensions` - List<[Dimension](https://github.com/Oth3r/DirectionHUD/wiki/dimension‐settings.json#dimension-entry)>  
list of all loaded dimensions, missing dimensions will be auto generated and added on server launch   

`ratios` - List<[Ratio](https://github.com/Oth3r/DirectionHUD/wiki/dimension‐settings.json#ratio-entry)>  
list of all dimension conversions, enabling AutoConvert support between the dimensions   


# Custom Entry Types

## Dimension Entry
> Information that DirectionHUD uses for processing dimensions

`id` - String  
the dimension ID / namespace  

`name` - String  
the friendly name of the dimension  

`color` - String  
the hex color of the dimension  

`time` - [Time](https://github.com/Oth3r/DirectionHUD/wiki/dimension‐settings.json#time)  
dimension time settings  

### time
`enabled` - Boolean  
toggles the time and weather modules for the dimension  

`weather` - [Weather](https://github.com/Oth3r/DirectionHUD/wiki/dimension‐settings.json#weather)  
dimension weather settings  

### weather
`enabled` - Boolean  
toggles the weather module for the dimension  

**\* Optional if `enabled` is `false`:**  

`night-ticks` - [Night Ticks](https://github.com/Oth3r/DirectionHUD/wiki/dimension‐settings.json#night-ticks)  
night times for certain time and weather events for the dimension  

`icons` - [Night Ticks](https://github.com/Oth3r/DirectionHUD/wiki/dimension‐settings.json#icons)  
weather icons for the dimension  

### night-ticks
> the time frame for sleep for the dimension

`normal` - [Time Frame](https://github.com/Oth3r/DirectionHUD/wiki/dimension‐settings.json#time-frame)  
ticks for a normal night in the dimension  

`storm` - [Time Frame](https://github.com/Oth3r/DirectionHUD/wiki/dimension‐settings.json#time-frame)  
ticks for a stormy night in the dimension  

`thunderstorm` - [Time Frame](https://github.com/Oth3r/DirectionHUD/wiki/dimension‐settings.json#time-frame)  
ticks for a thunderstorm night in the dimension  

### icons
> icons for the weather module for the dimension  

`day` - String  
the daytime icon  

`night` - String  
the nighttime icon  

`storm` - String  
the storm icon  

`thunderstorm` - String  
the thunderstorm icon  


### Time Frame
`startTick`, `endTick` - Integer  
tick of the start/end of a time frame (0 - 23999)  

## Ratio Entry
`dimension-1` - [Dimension Ratio](https://github.com/Oth3r/DirectionHUD/wiki/dimension‐settings.json#dimension-ratio)  
info for the first dimension in the ratio  

`dimension-2` - [Dimension Ratio](https://github.com/Oth3r/DirectionHUD/wiki/dimension‐settings.json#dimension-ratio)  
info for the second dimension in the ratio  

### Dimension Ratio
`key` - String  
the dimension id  

`value` - Double  
the amount of blocks for the ratio part  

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