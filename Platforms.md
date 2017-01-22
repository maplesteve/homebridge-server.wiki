#### `GET /api/installedPlatforms.json`
- **Params:** none
- **Response type:** `application/json`
- **Returns:** JSON array containing all configured platforms

Example:
```
curl -X "GET" "http://127.0.0.1:8765/api/installedPlatforms.json"

[
  {
    "platform": "Server",
    "port": 8765,
    "name": "Homebridge Server",
    "log": "/var/log/homebridge.log",
    "restart": "killall homebridge",
    "modulePath": "/Users/steve/Development/git_local/homebridge-server/",
    "hbServer_pluginName": "homebridge-server",
    "hbServer_active_flag": 1
  },
  {
    "name": "horst",
    "platform": "homebridge-udp-lightsensor"
  }
]
```

***

#### `POST /api/savePlatformConfig`
- **Params:** none
- **Response type:** `application/json`
- **Returns:** JSON array containing all configured platforms

Example:
