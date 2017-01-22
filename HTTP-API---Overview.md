# HomeBridge Server API
## Overview
### [Bridge info and config](Bridge-info-and-config)
- bridgeInfo.json
- saveBridgeConfig
- createConfigBackup

### [Platforms](Platforms)
- installedPlatforms.json
- savePlatformConfig

### [Accessories](Accessories)
- accessories.json

### [Plugins](Plugins)
- searchPlugins
- installedPlugins
- installPlugin
- updatePlugin
- removePlugin

### [Misc](Misc)
- restartHomebridge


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