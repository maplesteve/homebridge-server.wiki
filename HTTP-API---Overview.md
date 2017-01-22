# HomeBridge Server API
## Overview
### [Bridge info and config](HTTP-API/Bridge info and config)
- bridgeInfo.json
- saveBridgeConfig
- createConfigBackup

### [Platforms](HTTP-API/Platforms)
- installedPlatforms.json
- savePlatformConfig

### Accessories
- accessories.json
[Documentation](HTTP API: Accessories)

### Plugins
- searchPlugins
- installedPlugins
- installPlugin
- updatePlugin
- removePlugin

[Documentation](HTTP API: Plugins)

### Misc
- restartHomebridge
[Documentation](HTTP API: Misc)


### Bridge info and config
#### `GET /api/bridgeInfo.json`

- **Params:** none
- **Response type:** `application/json`
- **Returns:** JSON object with config and further information of the homebridge instance.

**Example:**
```
curl -X "GET" "http://127.0.0.1:8765/api/bridgeInfo.json"

{
  "bridgePin": "031-45-154",		// 'pin' from config.json
  "bridgeName": "Homebridge",		// 'name' from config.json
  "bridgeUsername": "CC:22:3D:E3:CE:30",   // 'username' from config.json
  "bridgeVersion": "0.4.16",
  "latestVersion": "0.4.16",
  "bridgeMemoryUsed": 12812656,
  "bridgeUptime": 366.257,
  "bridgeHostOS": "Darwin x64, Release 16.4.0"
}
```

#### `POST /api/saveBridgeConfig`
**Params:** xxx
**Response type:** `application/json`
**Returns:** 
**Example:**
```
curl -X „POST“ „http://127.0.0.1:8765/api/saveBridgeConfig“ \
     -H „Content-Type: application/json; charset=utf-8“ \
     -d $’{
  „name“: „neuer name“,
  „key2“: „wert2 mit leer“
}’

{
  „result“: true
}
```

#### `GET /api/createConfigBackup`
Params: none
Response type: `application/json`
Returns: 
Example:
```
curl -X „GET“ „http://127.0.0.1:8765/api/createConfigBackup“
{
  „success“: true,
  „msg“: „Created ‚config.json.bak‘.“
}
```


### Platforms
#### `GET /api/installedPlatforms.json`
Params: none
Response type: `application/json`
Returns: JSON array containing all configured platforms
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

#### `POST /api/savePlatformConfig`


### Acccessories
#### `GET /api/accessories.json`
Params: none
Response type: `application/json`
Returns: JSON array containing all configured accessories
Example: 
```
curl -X "GET" "http://127.0.0.1:8765/api/accessories.json"
```


### Plugins
#### `GET /api/searchPlugins`
Params: A search term
Response type: `application/json`
Returns:
Example:
```
curl -X "GET" "http://127.0.0.1:8765/api/searchPlugins?server"
[
  {
    "package": {
      "name": "homebridge-server",
      "version": "1.0.23",
      "description": "Server plugin for homebridge: https://github.com/nfarina/homebridge",
      "keywords": [
        "homebridge-plugin"
      ],
      "date": "2017-01-12T08:23:19.753Z",
      "links": {
        "npm": "https://www.npmjs.com/package/homebridge-server",
        "homepage": "https://github.com/gismo141/homebridge-server#readme",
        "repository": "https://github.com/gismo141/homebridge-server",
        "bugs": "http://github.com/gismo141/homebridge-server/issues"
      },
      "publisher": {
        "username": "gismo141",
        "email": "michael.r141@gmail.com"
      },
      "maintainers": [
        {
          "username": "gismo141",
          "email": "michael.r141@gmail.com"
        }
      ]
    },
    "score": {
      "final": 0.6096017009244918,
      "detail": {
        "quality": 0.7434894425432235,
        "popularity": 0.10451298085912225,
        "maintenance": 0.9999294996023775
      }
    },
    "searchScore": 0.0003349989,
    "hb_IsInstalled": 1
  },
  { … }
]
```

#### `GET /api/installedPlugins`
Params: none
Response type: `application/json`
Returns: 
Example:
```
curl -X "GET" "http://127.0.0.1:8765/api/installedPlugins"

[
  {
    "name": "homebridge-udp-lightsensor",
    "version": "1.0.1",
    "latestVersion": "1.0.1",
    "isLatestVersion": "1",
    "platformUsage": 0,
    "accessoryUsage": 0,
    "description": "UDP server light sensor plugin for Homebridge",
    "author": "rxseger",
    "homepage": "https://github.com/rxseger/homebridge-udp-lightsensor#readme",
    "homebridgeMinVersion": "n/a"
  }
]
```

#### `GET /api/installPlugin`
Params: xxx
Response type: `text/text`
Returns:

Example:
```
curl -X "GET" "http://127.0.0.1:8765/api/installPlugin?homebridge-camera-ffmpeg"

/usr/local/lib
└─┬ homebridge-camera-ffmpeg@0.0.4 
  └── ip@1.1.4 


{"hbsAPIResult":{"success":true,"msg":0}}
```

#### `GET /api/updatePlugin`
Params: xxx
Response type: `text/text`
Returns:

Example:
```
curl -X "GET" "http://127.0.0.1:8765/api/updatePlugin?homebridge-camera-ffmpeg"

/usr/local/lib
└─┬ homebridge-camera-ffmpeg@0.0.4 
  └── ip@1.1.4 


{"hbsAPIResult":{"success":true,"msg":0}}
```

#### `GET /api/removePlugin`
Params: xxx
Response type: `text/text`
Returns:

Example:
```
curl -X "GET" "http://127.0.0.1:8765/api/removePlugin?homebridge-camera-ffmpeg"

/usr/local/lib
└─┬ homebridge-camera-ffmpeg@0.0.4 
  └── ip@1.1.4 


{"hbsAPIResult":{"success":true,"msg":0}}
```


### Misc
#### `GET /api/restartHomebridge`
Params: none
