Sure! Below is the content formatted in GitHub Markdown:


**Input**
JSON Web Token is used for access control. Every API expects a token key to be present in the request body containing the generated token.

```json
{
  "vehicleid": 142472,
  "vehicletype": "vehicle",
  "token": "<TOKEN>"
}
```

**API (POST)**
```
https://apiplatform.intellicar.in/api/commands/getvehiclehistory
```

**Example**
```bash
curl 'https://apiplatform.intellicar.in/api/commands/getvehiclehistory' \
  -H 'sec-ch-ua: "Not.A/Brand";v="8", "Chromium";v="114", "Google Chrome";v="114"' \
  -H 'Accept: application/json, text/plain, */*' \
  -H 'Content-Type: application/json' \
  -H 'Referer: https://track.intellicar.in/' \
  -H 'sec-ch-ua-mobile: ?0' \
  -H 'User-Agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/114.0.0.0 Safari/537.36' \
  -H 'sec-ch-ua-platform: "macOS"' \
  --data-raw '{"vehicleid":142472,"vehicletype":"vehicle","token":"<TOKEN>"}' \
  --compressed
```

**Response structure**
```json
{
  "status": "SUCCESS",
  "data": [
    {
      "deviceid": "035BDDE3C0E0A022",
      "cmdtype": "KLEUNLOCK",
      "cmdid": 23,
      "cmdsrc": "SERVER",
      "time": 1689581518526,
      "createdby": "omkar@intellicar.in",
      "data": [
        {
          "ignstatus": 0,
          "islocked": 0,
          "isimmobilized": 0,
          "gpstime": 1689581007087,
          "lat": 28.457381666666667,
          "lng": 76.98480166666667,
          "cantime": 1689581027738,
          "ischarging": 1,
          "updatedat": 1689581518526,
          "cmdstatus": "CMD_PICKED_UP_BY_SERVER",
          "lastcommtime": 1689581517651,
          "vehspeed": 1.01,
          "devstate": "stopped"
        },
        {
          "ignstatus": 0,
          "islocked": 0,
          "isimmobilized": 0,
          "gpstime": 1689581007087,
          "lat": 28.457381666666667,
          "lng": 76.98480166666667,
          "cantime": 1689581027738,
          "ischarging": 1,
          "updatedat": 1689583036789,
          "cmdstatus": "CMD_SENT_TO_DEVICE_BY_SERVER",
          "lastcommtime": 1689581027917,
          "vehspeed": 1.01,
          "devstate": "stopped"
        },
        {
          "ignstatus": 1,
          "islocked": 0,
          "isimmobilized": 0,
          "gpstime": 1689583027087,
          "lat": 28.457381666666667,
          "lng": 76.98483333333333,
          "cantime": 1689582922664,
          "ischarging": 1,
          "updatedat": 1689583046098,
          "cmdstatus": "DEVICE_CMD_EXECUTION_STARTED",
          "lastcommtime": 1689583036545,
          "vehspeed": 0.98,
          "devstate": "stopped"
        },
        {
          "ignstatus": 1,
          "islocked": 0,
          "isimmobilized": 0,
          "gpstime": 1689583027087,
          "lat": 28.457381666666667,
          "lng": 76.98483333333333,
          "cantime": 1689582922664,
          "ischarging": 1,
          "updatedat": 1689583046105,
          "cmdstatus": "DEVICE_CMD_EXECUTION_SUCCESS",
          "lastcommtime": 1689583036585,
          "vehspeed": 0.98,
          "devstate": "stopped"
        }
      ]
    },
    {
      "deviceid": "035BDDE3C0E0A022",
      "cmdtype": "KLELOCK",
      "cmdid": 24,
      "cmdsrc": "SERVER",
      "time": 1689581615211,
      "createdby": "omkar@intellicar.in",
      "data": [
        {
          "ignstatus": 0,
          "islocked": 0,
          "isimmobilized": 0,
          "gpstime": 1689583047087,
          "lat": 28.457138333333333,
          "lng": 76.98479666666667,
          "cantime": 1689583050242,
          "ischarging": 1,
          "updatedat": 1689583071908,
          "cmdstatus": "CMD_SENT_TO_DEVICE_BY_SERVER",
          "lastcommtime": 1689583050377,
          "vehspeed": 4,
          "devstate": "stopped"
        },
        {
          "ignstatus": 0,
          "islocked": 0,
          "isimmobilized": 0,
          "gpstime": 1689581007087,
          "lat": 28.457381666666667,
          "lng": 76.98480166666667,
          "cantime": 1689581027738,
          "ischarging": 1,
          "updatedat": 1689581615211,
          "cmdstatus": "CMD_PICKED_UP_BY_SERVER",
          "lastcommtime": 1689581611125,
          "vehspeed": 1.01,
          "devstate": "stopped"
        },
        {
          "ignstatus": 0,
          "islocked": 0,
          "isimmobilized": 0,
          "gpstime": 1689583047087,
          "lat": 28.457138333333333,
          "lng": 76.98479666666667,
          "cantime": 1689583050242,
          "ischarging": 1,
          "updatedat": 1689583073035,
          "cmdstatus": "DEVICE_CMD_EXECUTION_STARTED",
          "lastcommtime": 1689583066620,
          "vehspeed": 4,
          "devstate": "stopped"
        },
        {
          "ignstatus": 0,
          "islocked": 1,
          "isimmobilized": 0,
          "gpstime": 1689583047087,
          "lat": 28.457138333333333,
          "lng": 76.98479666666667,
          "cantime": 1689583050242,
          "ischarging": 1,
          "updatedat": 1689583073042,
          "cmdstatus": "DEVICE_CMD_EXECUTION_SUCCESS",
          "lastcommtime": 1689583066671,
          "vehspeed": 4,
          "devstate": "stopped"
        }
      ]
    }
  ],
  "err": null,
  "msg": "Command history fetched successfully"
}
```

**View from Track**
**ignstatus** - Ignition status of vehicle at the current point of time

**islocked** - Lock status of the vehicle at the current point of time

**isimmobilized** - Immobilized status of the vehicle at the current point of time

**gpstime** - Latest GPS data timestamp

**lat/lng** - Latitude and Longitude

**cantime** - Latest CAN data timestamp

**ischarging** - Vehicle charge state at the current point of time

**updatedat** - Time of state change

**lastcommtime** - Last communication time of the device

**vehspeed** - Vehicle speed at the current point of time


 **devstate** - Device state at the current point of time
```
       1. pullout
       2. noncomm 
       3. running 
       4. stopped
```


**cmdstatus** - Current state of the command. Below are the different commands:

> **CMD_PICKED_UP_BY_SERVER** - Command received by the server

> **CMD_SENT_TO_DEVICE_BY_SERVER** - Command sent to the device by the server

> **DEVICE_CMD_EXECUTION_STARTED** - Device started command execution

> **DEVICE_CMD_EXECUTION_INPROG** - Command execution is in progress 

> **DEVICE_CMD_EXECUTION_SUCCESS** - Command executed successfully

> **DEVICE_CMD_EXECUTION_FAILED** - Command execution failed

> **CMD_DROPPED_BY_SERVER** - Command execution validity has expired (1hr - configurable)  



`Note`
Retry logic by server is set for 10s for 5 retry (configurable)

