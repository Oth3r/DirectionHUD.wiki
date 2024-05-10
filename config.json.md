# `config.json` Entries

`version` - Float  
the config file version (DO NOT EDIT)  

`lang` - String  
language for the DirectionHUD server to use  
Options: en_us  

`online-mode` - Boolean  
toggles if the PlayerData file system should use a UUID system or a name based system  

`location` - [Location](https://github.com/Oth3r/DirectionHUD/wiki/config.json#location)  
configures DirectionHUD location settings   

`hud` - [HUD](https://github.com/Oth3r/DirectionHUD/wiki/config.json#hud)  
configures hud settings   

`destination` - [Destination](https://github.com/Oth3r/DirectionHUD/wiki/config.json#destination)  
configures destination settings   

`social` - [Social](https://github.com/Oth3r/DirectionHUD/wiki/config.json#social)  
configures social settings   

`max-color-presets` - Integer  
the max amount of custom color presets a player can store at a time  


# Custom Entry Types


### location

`max-y`, `max-xz` - Integer  
the max coordinate constraints for DirectionHUD locations (both positive and negative)  

### hud
`editing` - Boolean  
toggles the `/hud` command  

`loop-ticks` - Integer  
how fast the HUD refreshes, in ticks  



### destination
`saving` - Boolean  
toggles the saving system for destinations  

`max-saved` - Integer  
the max amount of saved destinations per player  

`global` - Boolean  
toggles the global destination system, a list of destinations that players can access on the server  

`lastdeath` - [Lastdeath](https://github.com/Oth3r/DirectionHUD/wiki/config.json#lastdeath)  
configures death saving system   

`loops-ticks` - Integer  
how fast the destination logic runs, in ticks (20 recommended)  



### lastdeath
`saving` - Boolean  
toggles the logging of death locations  

`max-deaths` - Integer  
the max amount of death locations stored per player  



### social
`enabled` - Boolean  
toggles DirectionHUD social commands  

`cooldown` - Integer  
the cooldown for sending a social command



***
## Default File
```json
{
  "version": 1.6, 
  "lang": "en_us", 
  "location": {
    "max-y": 512, 
    "max-xz": 30000000
  },
  "online-mode": true, 
  "hud": {
    "editing": true, 
    "loop-ticks": 1 
  },
  "destination": {
    "saving": true, 
    "max-saved": 50, 
    "global": true, 
    "lastdeath": {
      "saving": true, 
      "max-deaths": 4 
    },
    "loop-ticks": 20 
  },
  "social": {
    "enabled": true, 
    "cooldown": 10 
  },
  "max-color-presets": 14 
}
```