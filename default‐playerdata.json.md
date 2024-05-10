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