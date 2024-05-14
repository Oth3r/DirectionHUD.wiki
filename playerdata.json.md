# Base Entries

`version` - Float  
the file version (DO NOT EDIT)  

`hud` - [HUD](https://github.com/Oth3r/DirectionHUD/wiki/playerdata.json#hud)  
all player HUD configuration   

`destination` - [Destination](https://github.com/Oth3r/DirectionHUD/wiki/dimension‐settings.json#ratio-entry)  
everything to do with destinations   

`color_presets` - List<[Color Preset](https://github.com/Oth3r/DirectionHUD/wiki/dimension‐settings.json#ratio-entry)>  
list of all dimension conversions, enabling AutoConvert support between the dimensions   

`inbox` - List<>  
list of all inbox entries, **editing currently unsupported**   


# Custom Entry Types

## HUD Entry
`module` - [Module](https://github.com/Oth3r/DirectionHUD/wiki/playerdata.json#module)  
module state settings   

`setting` - [Setting](https://github.com/Oth3r/DirectionHUD/wiki/playerdata.json#setting)  
setting configuration   

`order` - List<String>  
order of the modules  
Modules: `coordinates`, `destination`, `distance`, `tracking`, `direction`, `weather`, `time`, `angle`, `speed`

`primary` - [Style](https://github.com/Oth3r/DirectionHUD/wiki/playerdata.json#style)  
primary style   

`secondary` - [Style](https://github.com/Oth3r/DirectionHUD/wiki/playerdata.json#style)  
secondary style   


### module
> state toggle for every HUD module  

Entries:  
`coordinates`, `destination`, `distance`, `tracking`, `direction`, `weather`, `time`, `angle`, `speed`


### setting
`bossbar` - [BossBar](https://github.com/Oth3r/DirectionHUD/wiki/playerdata.json#bossbar)  
BossBar settings   

`module` - [Module](https://github.com/Oth3r/DirectionHUD/wiki/playerdata.json#module-1)  
module settings   

`state` - Boolean  
the HUD state  

`type` - Enum  
how the HUD is displayed  
Options: `actionbar`, `bossbar`


#### bossbar
`color` - Enum  
the color of the BossBar  
Options: `pink`, `blue`, `red`, `green`, `yellow`, `purple`, `white`  

`distance` - Boolean  
if the BossBar should show the distance to the destination via bar progress  

`distance-max` - Integer  
the destination countdown start distance, 0 to automatically set  


#### module
`time_24hr` - Boolean  
time module 24hr clock  

`tracking_type` - Enum  
the tracking module display type  
Options: `simple`, `compact`  

`tracking_target` - Enum  
where the tracking module points to  
Options: `player`, `dest`  

`tracking_hybrid` - Boolean  
if the tracking module should point to the other target if the main target is unavailable  

`speed_3d` - Boolean  
if the speed module should use the player's y level in the speed calculation  

`speed_pattern` - String  
the pattern of how the speed module should display player speed, using java's [DecimalFormat](https://jenkov.com/tutorials/java-internationalization/decimalformat.html)  

`angle_display` - Enum  
how the angle module should display the angle  
Options: `yaw`, `pitch`, `both`  

### Style
`color` - String  
hex color for the HUD style  

`bold` - Boolean  

`italics` - Boolean  

`rainbow` - Boolean  

## Destination Entry
`saved` - List<[Dest](https://github.com/Oth3r/DirectionHUD/wiki/playerdata.json#dest)>  
list of saved destinations   

`dest` - [Loc](https://github.com/Oth3r/DirectionHUD/wiki/playerdata.json#loc)  
currently set destination   

`lastdeath` - List<[Loc](https://github.com/Oth3r/DirectionHUD/wiki/playerdata.json#loc)>  
list of last player deaths  

`setting` - [Setting](https://github.com/Oth3r/DirectionHUD/wiki/playerdata.json#setting-1)  
destination setting configuration   


### setting
`ylevel` - Boolean  
if the current destination matches the player's y-level or not  

`autoclear` - Boolean  
if the destination automatically clears due to certain events  

`autoclear_rad` - Integer  
the radius of AutoClear when reaching the destination  

`autoconvert` - Boolean  
if the destination should automatically try to convert to the dimension that the player changes into  

`features` - [Features](https://github.com/Oth3r/DirectionHUD/wiki/playerdata.json#features)  
destination feature settings   

`particles` - [Particles](https://github.com/Oth3r/DirectionHUD/wiki/playerdata.json#particles)  
destination particle settings   


#### features
`track` - Boolean  
toggles the player tracking feature  

`track_request_mode` - Enum  
the request mode, instant to bypass the request system  
Options: `instant`, `request`  

`send` - Boolean  
toggles the destination sending system  

`lastdeath` - Boolean  
toggles logging deaths per player  


#### particles
`dest` - Boolean  
toggles particles at the destination  

`dest_color` - String  
particle color, as HEX  

`line` - Boolean  
toggles particles leading to the destination  

`line_color` - String  
particle color, as HEX  

`tracking` - Boolean  
toggles particles leading to the tracked player  

`tracking_color` - String  
particle color, as HEX  


### Loc
`x` - Integer  
`y` - Integer  
Optional  
`z` - Integer  
`dimension` - String  


### Dest
`name` - String  
`color` - String  
HEX color string  
`x` - Integer  
`y` - Integer  
Optional  
`z` - Integer  
`dimension` - String  


## Color Preset
`name` - String  
`color` - String  
HEX color string  


***
## Default PlayerData File
```json
{
  "version": 2.0,
  "hud": {
    "module": {
      "coordinates": true,
      "destination": true,
      "distance": true,
      "tracking": false,
      "direction": true,
      "weather": true,
      "time": true,
      "angle": false,
      "speed": false
    },
    "setting": {
      "bossbar": {
        "color": "white",
        "distance": true,
        "distance_max": 0
      },
      "module": {
        "time_24hr": true,
        "tracking_type": "simple",
        "tracking_target": "player",
        "tracking_hybrid": true,
        "speed_3d": true,
        "speed_pattern": "0.00",
        "angle_display": "both"
      },
      "state": true,
      "type": "actionbar"
    },
    "order": [
      "coordinates",
      "distance",
      "tracking",
      "destination",
      "direction",
      "time",
      "weather",
      "speed",
      "angle"
    ],
    "primary": {
      "color": "#2993ff",
      "bold": false,
      "italics": false,
      "rainbow": false
    },
    "secondary": {
      "color": "#ffffff",
      "bold": false,
      "italics": false,
      "rainbow": false
    }
  },
  "destination": {
    "saved": [],
    "dest": {},
    "lastdeath": [],
    "setting": {
      "ylevel": false,
      "autoclear": true,
      "autoclear_rad": 2,
      "autoconvert": false,
      "features": {
        "track_request_mode": "request",
        "track": true,
        "send": true,
        "lastdeath": true
      },
      "particles": {
        "dest": true,
        "dest_color": "#2993ff",
        "line": true,
        "line_color": "#ffee35",
        "tracking": true,
        "tracking_color": "#ff6426"
      }
    }
  },
  "color_presets": [],
  "inbox": []
}
```