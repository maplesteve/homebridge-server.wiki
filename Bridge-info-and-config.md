#### `GET /api/bridgeInfo.json`

- **Params:** none
- **Response type:** `application/json`
- **Returns:** JSON object with config and further information of the homebridge instance.

Example:
```
curl -X "GET" "http://127.0.0.1:8765/api/bridgeInfo.json"

{
  "bridgePin": "031-45-154",		   // 'pin' from config.json
  "bridgeName": "Homebridge",		   // 'name' from config.json
  "bridgeUsername": "CC:22:3D:E3:CE:30",   // 'username' from config.json
  "bridgeVersion": "0.4.16",
  "latestVersion": "0.4.16",
  "bridgeMemoryUsed": 12812656,            // Bytes
  "bridgeUptime": 366.257,                 // Seconds
  "bridgeHostOS": "Darwin x64, Release 16.4.0"
}
```

***

#### `POST /api/saveBridgeConfig`
- **Params:** xxx
- **Response type:** `application/json`
- **Returns:** 

Example:
```
curl -X „POST“ „http://127.0.0.1:8765/api/saveBridgeConfig“ \
     -H „Content-Type: application/json; charset=utf-8“ \
     -d $’{
  „key1“: „value1“,
  „key2“: „value2“
}’

{
  „result“: true
}
```

***

#### `GET /api/createConfigBackup`
- **Params:** none
- **Response type:** `application/json`
- **Returns:** 

Example:
```
curl -X „GET“ „http://127.0.0.1:8765/api/createConfigBackup“
{
  „success“: true,
  „msg“: „Created ‚config.json.bak‘.“
}
```