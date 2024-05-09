```json
{
  // the config version (DO NOT EDIT)
  "version": 1.6, 
  // language for the DirectionHUD server to use, currently supported languages: en_us
  "lang": "en_us", 
  "location": {
    // the max coordinate constraints for DirectionHUD locations (both positive and negative)
    "max-y": 512, 
    "max-xz": 30000000
  },
  // if the PlayerData file system should use a UUID system or a Name based system
  "online-mode": true, 
  "hud": {
    // toggles the /hud command
    "editing": true, 
    // how fast the HUD logic should refresh (in ticks
    "loop-ticks": 1 
  },
  "destination": {
    // toggles destination saving, if disabled, cant view local saved destinations
    "saving": true, 
    // the max amount of saved destinations
    "max-saved": 50, 
    // toggles the global destination system that all players can view
    "global": true, 
    "lastdeath": {
      // toggles global death logging
      "saving": true, 
      // max amount of deaths to store per player
      "max-deaths": 4 
    },
    // how fast destination logic should be run (in ticks) (20 recommended)
    "loop-ticks": 20 
  },
  "social": {
    // toggles DirectionHUD social features, like tracking, destination sending, and the inbox
    "enabled": true, 
    // cool down for social commands, to stop spamming of certain commands
    "cooldown": 10 
  },
  // the max amount of custom color presets a player can store at a time
  "max-color-presets": 14 
}
```