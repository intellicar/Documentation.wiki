# Standard APIs
## Table of Contents
1. [Getting Started](#getting-started)
2. [Conventions](#conventions)
3. [Rate Limit](#rate-limt)
4. [Common API parameters defined](#common-api-parameters-defined)
5. [APIs](#apis)
    1. [Access Control](#access-control)
    2. [Administrative](#administrative)
    3. [Location Information](#location-information)
    4. [Fuel Information](#fuel-information)
    5. [Battery Information](#battery-information)

## Getting Started
- The Standard APIs are organised around REST. It accepts JSON request bodies and
    responds with JSON.
### General Response Structure
Reponse bodies conform to the following structure:
  ```json
        {
            "status": "SUCCESS|FAILURE",
            "data": {"<data>"},
            "err": "<Error-code>",
            "msg": "<Description>"
        }
  ```
- Content in angular braces (< >) signifies the actual content mentioned and
    not to be considered verbatim (including the actual datatype i.e.
    replace the content mentioned with the appropriate datatype).
- The pipe (|) symbol in the `status` part signifies an OR.
- In the event that `err` parameter is is non-null, `data` is expected to be
    null.
- `data` can be either an Object ({}) type or an Array ([]) type.

## Conventions
- All time parameters are expected to be in UTC Epoch time (milliseconds).
    - For example, the date `Monday, February 23, 2015 12:00:00 AM IST/UTC+05:30`
      would be 1424629800000 in the prescribed standard.
- The word "last" in the context of some data (example: last location status),
  refers to the last available data from an entity (vehicle). This data could
  be from a minute ago or from a year ago depending on various factors.
- Some APIs are subject to the **availability of the data**.
- These APIs are marked as **Restricted** right below the API group heading.

## Rate Limt
- | API Type           | No of API calls/vehicle/day |
  |--------------------|-----------------------------|
  | History Data API's | 24/vehicle/day              |
  | Latest Data API's  | 720/vehicle/day             |
  
  Note: For example, if the rate limiter is set to "720 API calls/vehicle/day," it means that each vehicle can only make up to 720 API calls per day.

## Common API parameters defined
- `vehicleno` - Represents the vehicle registration number
- `starttime` - Represents the time **starting from** which the desired data is
    fetched.
- `endtime` - Represents the time **till** which the desired data is
    fetched.

## APIs
### Access Control
#### Get Token
- `JSON Web Token` is used for access control. Every API (other than this)
   expects a `token` key to be present in the request body containing the
   generated token.
- Token is generated as follows:
 ```bash
    curl https://apiplatform.intellicar.in/api/standard/gettoken \
        --header 'Content-Type: application/json' \
        --data '{"username": "<username>", "password": "<password>"}'
 ```
- Response structure:
 ```json
    {
       "status": "SUCCESS|FAILURE",
       "data": {
           "token": "<token>",
           "username": "<username>"
       },
       "err": "<err>",
       "msg": "<msg>"
    }
 ```
 - This API is first one that needs to be used before all else in an
     application/a script.
 - If the credentials provided are incorrect or expired, a 401 status code is returned.
 - Every token has an expiry time (~15 days) post which it isn't valid.

### Administrative
#### Change Password
- Password can be changed as follows:
 ```bash
    curl https://apiplatform.intellicar.in/api/standard/changepassword \
        --header 'Content-Type: application/json' \
        --data '{"token": "<token>", "username": "<username>", "newpassword": "<newpassword>"}'
 ```
 - `username` can refer to any user the API calling user has access to.
 - Password requirements:
     - Minimum 6 characters.
     - No whitespace.
     - Should NOT contain `username`.

#### List Vehicles
- Vehicles which are accessible to the API calling user can be listed using the
    following API:
 ```bash
    curl https://apiplatform.intellicar.in/api/standard/listvehicles \
        --header 'Content-Type: application/json' \
        --data '{"token": "<token>"}'
 ```
- Response structure:
 ```json
    {
       "status": "SUCCESS|FAILURE",
       "data": [
           {
               "vehicleno": "<vehicleno>"
           }
       ],
       "err": "<err>",
       "msg": "<msg>"
    }
 ```

#### List Users
- Users which are accessible to the API calling user can be listed using the
    following API:
 ```bash
    curl https://apiplatform.intellicar.in/api/standard/listusers \
        --header 'Content-Type: application/json' \
        --data '{"token": "<token>"}'
 ```
- Response structure:
 ```json
    {
       "status": "SUCCESS|FAILURE",
       "data": [
           {
               "username": "<username>"
           }
       ],
       "err": "<err>",
       "msg": "<msg>"
    }
 ```

#### Vehicle Information
 - Vehicle info/meta can be accessed using the following API:
 ```bash
    curl https://apiplatform.intellicar.in/api/standard/getvehicleinfo \
        --header 'Content-Type: application/json' \
        --data '{"token": "<token>", "vehicleno": "<vehicleno>"}'
 ```
- Response structure:
 ```json
    {
       "status": "SUCCESS|FAILURE",
       "data": {
           "vehicleno": "<vehicleno>",
           "createdat": "<utc-epoch>",
           "createdby": "<username>",
           "type": "<vehicle-type>",
           "model": "<vehicle-model>",
           "assignedgroups": [
             {
               "groupname": "<groupname>"
             }
           ]
       },
       "err": "<err>",
       "msg": "<msg>"
    }
 ```

#### Bound Devices
 - The device(s) bound to a vehicle can be accessed using the following API:
 ```bash
    curl https://apiplatform.intellicar.in/api/standard/getdeviceforvehicle \
        --header 'Content-Type: application/json' \
        --data '{"token": "<token>", "vehicleno": "<vehicleno>"}'
 ```
- Response structure:
 ```json
    {
       "status": "SUCCESS|FAILURE",
       "data": [
           {
               "deviceid": "<deviceid>"
           }
       ],
       "err": "<err>",
       "msg": "<msg>"
    }
 ```

### Location Information
#### Last Location Status
 - Last location status can be obtained using the following API:
 ```bash
    curl https://apiplatform.intellicar.in/api/standard/getlastgpsstatus \
        --header 'Content-Type: application/json' \
        --data '{"token": "<token>", "vehicleno": "<vehicleno"}'
 ```
- Response structure:
 ```json
    {
       "status": "SUCCESS|FAILURE",
       "data": {
           "commtime": "<utc-epoch>",
           "lat": "<latitude>",
           "lng": "<longitude>",
           "alti": "<altitude>",
           "devbattery": "<device-battery-voltage>",
           "vehbattery": "<vehicle-battery-voltage>",
           "speed": "<speed>",
           "heading": "<heading>",
           "ignstatus": "<ignition-status>",
           "mobili": "<mobility-status>"
           "dout_1":"<int>",
           "dout_2":"<int>",
       },
       "err": "<err>",
       "msg": "<msg>"
    }
 ```
note:- mobili:- 0 - mobilized, 1 - Immobilized
#### Location History
 - Location history can be obtained using the following API:
 ```bash
    curl https://apiplatform.intellicar.in/api/standard/getgpshistory \
        --header 'Content-Type: application/json' \
        --data '{"token": "<token>", "vehicleno": "<vehicleno>", "starttime": "<epoch-utc>", "endtime": "<epoch-utc>"}'
 ```
- Response structure:
 ```json
    {
       "status": "SUCCESS|FAILURE",
       "data": [
           {
               "commtime": "<utc-epoch>",
               "lat": "<latitude>",
               "lng": "<longitude>",
               "alti": "<altitude>",
               "devbattery": "<device-battery-voltage>",
               "vehbattery": "<vehicle-battery-voltage>",
               "speed": "<speed>",
               "heading": "<heading>",
               "ignstatus": "<ignition-status>",
               "mobili": "<mobility-status>"
           }
        ],
       "err": "<err>",
       "msg": "<msg>"
    }
 ```
#### Distance Travelled
 - Distance travelled can be obtained using the following API:
 ```bash
    curl https://apiplatform.intellicar.in/api/standard/getdistancetravelled \
        --header 'Content-Type: application/json' \
        --data '{"token": "<token>", "vehicleno": "<vehicleno>", "starttime": "<epoch-utc>", "endtime": "<epoch-utc>"}'
 ```
- Response structure:
 ```json
    {
       "status": "SUCCESS|FAILURE",
       "data": {
           "startodo": "<start-odometer>",
           "endodo": "<end-odometer>",
           "starttime": "<epoch-utc>",
           "endtime": "<epoch-utc>",
           "lastignon": "<epoch-utc>",
           "lastignoff": "<epoch-utc>",
           "distance": "<distance-travelled>",
           "startLoc": [
             "<start-lat>",
             "<start-lng>"
           ],
           "endLoc": [
             "<end-lat>",
             "<end-lng>"
           ]
       },
       "err": "<err>",
       "msg": "<msg>"
    }
 ```
#### Distance Travelled Bulk
 - Distance travelled in Bulk can be obtained using the following API:

 **Vehicleno field in data is optional, if not provided, then data for all the vehicles under the user will be provided**
 ```bash
    curl https://apiplatform.intellicar.in/api/standard/getdistancebulk \
        --header 'Content-Type: application/json' \
        --data '{"token": "<token>", "vehicleno": "<vehicleno>" / ["<vehicleno>","<vehicleno>","<vehicleno>",...], "starttime": "<epoch-utc>", "endtime": "<epoch-utc>"}'
 ```
- Response structure:
 ```json
    {
       "status": "SUCCESS|FAILURE",
       "data": [
           {
               "distance": "<distance-travelled>",
               "vehicleno": "<vehicleno>"
           },
           {
               "distance": "<distance-travelled>",
               "vehicleno": "<vehicleno>"
           },
           {
               "distance": "<distance-travelled>",
               "vehicleno": "<vehicleno>"
           }
       ],
       "err": "<err>",
       "msg": "<msg>"
    }
 ```
### Fuel Information
**Restricted/Subject to availability of CAN data**
#### Fuel History
 - Fuel history can be obtained using the following API:
 ```bash
    curl https://apiplatform.intellicar.in/api/standard/getfuelhistory \
        --header 'Content-Type: application/json' \
        --data '{"token": "<token>", "vehicleno": "<vehicleno>", "inlitres": "<boolean>", "starttime": "<epoch-utc>", "endtime": "<epoch-utc>"}'
 ```
- Response structure:
 ```json
    {
       "status": "SUCCESS|FAILURE",
       "data": [
           {
               "time": "<epoch-utc>",
               "value": "<fuel-percentage>|<fuel-litres>"
           }
       ],
       "err": "<err>",
       "msg": "<msg>"
    }
 ```
#### Fuel Used
 - Fuel used can be obtained using the following API:
 ```bash
    curl https://apiplatform.intellicar.in/api/standard/getfuelused \
        --header 'Content-Type: application/json' \
        --data '{"token": "<token>", "vehicleno": "<vehicleno>", "starttime": "<epoch-utc>", "endtime": "<epoch-utc>"}'
 ```
- Response structure:
 ```json
    {
       "status": "SUCCESS|FAILURE",
       "data": {
           "fuelused": "<fuel-used-litres>",
           "starttime": "<epoch-utc>",
           "endtime": "<epoch-utc>",
           "startfl": "<fuel-percentage>",
           "endfl": "<fuel-percentage>",
           "startfl_litres": "<fuel-litres>",
           "endfl_litres": "<fuel-litres>",
           "lastignon": "<epoch-utc>",
           "lastignoff": "<epoch-utc>",
           "refueling_events": []
       },
       "err": "<err>",
       "msg": "<msg>"
    }
 ```
#### Last Fuel Status
 - Last fuel status can be obtained using the following API:
 ```bash
    curl https://apiplatform.intellicar.in/api/standard/getlastfuelstatus \
        --header 'Content-Type: application/json' \
        --data '{"token": "<token>", "vehicleno": "<vehicleno>"}'
 ```
- Response structure:
 ```json
    {
       "status": "SUCCESS|FAILURE",
       "data": {
           "fueltime": "<epoch-utc>",
           "fuellevel": "<fuel-percentage>",
           "fuellevellitres": "<fuel-litres>"
       },
       "err": "<err>",
       "msg": "<msg>"
    }
 ```
### CAN Information
**Restricted/Subject to availability of CAN data**
#### Last CAN Metrics
 - Last CAN Metrics can be obtained using the following API:
 ```bash
    curl https://apiplatform.intellicar.in/api/standard/getlatestcan \
        --header 'Content-Type: application/json' \
        --data '{"token": "<token>", "vehicleno": "<vehicleno>"}'
 ```
 - Response structure:
 ```json
    {
       "status": "SUCCESS|FAILURE",
       "data": {
           "soc": {
               "value": "<val>",
               "timestamp": "epoch-utc"
            },
           "battery_temp": {
               "value": "<val>",
               "timestamp": "epoch-utc"
           },
           "battery_voltage": {
               "value": "<val>",
               "timestamp": "epoch-utc"
           },
           "current": {
               "value": "<val>",
               "timestamp": "epoch-utc"
           }
       },
       "err": "<err>",
       "msg": "<msg>"
    }
 ```
#### Battery Metrics History
 - Battery Metrics history can be obtained using the following API:
 ```bash
    curl https://apiplatform.intellicar.in/api/standard/getbatterymetricshistory \
        --header 'Content-Type: application/json' \
        --data '{"token": "<token>", "vehicleno": "<vehicleno>", "starttime": "<epoch-utc>", "endtime": "<epoch-utc>"}'
 ```
 - Response structure:
 ```json
    {
       "status": "SUCCESS|FAILURE",
       "data": [
           {
               "soc": "<soc>",
               "soh": "<soh>",
               "battery_temp": "<battery-temp>",
               "battery_voltage": "<battery-voltage>",
               "charge_cycle": "<charge-cycle>",
               "current": "<current>",
               "time": "<utc-epoch>"
           }
    ],
       "err": "<err>",
       "msg": "<msg>"
    }
 ```
 #### Vehicle Immob/Mob
 - Vehicle can be Immobilised using the following API:
 - Note: 'type' field in data is mandatory, input type based on the immob/mob type available on the vehicle/battery (charge/discharge are for battery power cut off logics).
 - Note: 'immediate' field in data is optional, by default it is taken as false, this field is only effective for Flash device Ign Immob connected via iot o/p pin, immediate - true will ign immobilize vehicle immediately regardless of vehicle moving state, immediate - false will wait for vehicle ign to be off to ign immobilize
 ```bash
    curl https://apiplatform.intellicar.in/api/standard/immobilize \
         --header 'Content-Type: application/json' \
         --data '{"vehicleno":  "<vehicleno>", "type": "<ignition|crank|movement|can|charge|discharge|chargendischarge>", "token": "<token>" , "immediate": <false|true>}'
 ```
 - Response structure:
 ```json
    {
        "status": "SUCCESS|FAILURE",
        "data": "<Ignition|Crank|can|charge|discharge|chargendischarge> Immobilize command sent for Vehicle <vehicleno>",
        "err": "<err>",
        "msg": "<msg>"
    }
 ```
- Vehicle can be Mobilised using the following API:
- Note: 'type' field in data is mandatory, input type based on the immob/mob type available on the vehicle/battery (charge/discharge are for battery power cut off logics).
 ```bash
    curl https://apiplatform.intellicar.in/api/standard/mobilize \
         --header 'Content-Type: application/json' \
         --data '{"vehicleno":  "<vehicleno>", "type": "<ignition|crank|movement|can|charge|discharge|chargendischarge>", "token": "<token>"}'
 ```
 - Response structure:
 ```json
    {
        "status": "SUCCESS|FAILURE",
        "data": "<Ignition|Crank|can|charge|discharge|chargendischarge> Mobilize command sent for Vehicle <vehicleno>",
        "err": "<err>",
        "msg": "<msg>"
    }
 ```
### Last CAN Information
**Restricted/Subject to availability of CAN data**
#### Last CAN data 
 - Last CAN data can be obtained using the following API:
 ```bash
    curl https://apiplatform.intellicar.in/api/standard/getlatestcan \
        --header 'Content-Type: application/json' \
        --data '{"token": "<token>", "vehicleno": "<vehicleno>"}'
 ```
 - Response structure:
 ```json
    {
       "status": "SUCCESS|FAILURE",
       "data": {
           "soc": {
               "value": "<val>",
               "timestamp": "epoch-utc"
            },
           "battery_temp": {
               "value": "<val>",
               "timestamp": "epoch-utc"
           },
           "battery_voltage": {
               "value": "<val>",
               "timestamp": "epoch-utc"
           },
           "motor_temperature": {
               "value": "<val>",
               "timestamp": "epoch-utc"
           }
       },
       "err": "<err>",
       "msg": "<msg>"
    }
 ```

### Get Vehicle Device Mapping Information
#### Vehicle Device Mapping 
 - Vehicle Device Mapping can be obtained using the following API:
 ```bash
    curl https://apiplatform.intellicar.in/api/standard/listvehicledevicemapping \
        --header 'Content-Type: application/json' \
        --data '{"token": "<token>"}'
 ```
 - Response structure:
 ```json
    {
       "status": "SUCCESS|FAILURE",
       "data": [
            {
                "deviceno": "1234",
                "vehicleno": "TS08XXX1"
            },
            {
                "deviceno": "1235",
                "vehicleno": "TS08XXX2"
            },
            {
                "deviceno": "1236",
                "vehicleno": "TS08XXX3"
            },
            {
                "deviceno": "1237",
                "vehicleno": "TS08XXX4"
            }
         ]
       "err": "<err>",
       "msg": "<msg>"
    }
 ```

### Get ArbID CAN_params Mapping Information
#### ArbID CAN_params Mapping 
 - ArbID CAN_params Mapping can be obtained using the following API:
 ```bash
    curl https://apiplatform.intellicar.in/api/standard/getarbidparammap \
        --header 'Content-Type: application/json' \
        --data '{"token": "<token>", "vehicleno": "<vehicleno>"}'
 ```
 - Response structure:
 ```json
    {
       "status": "SUCCESS|FAILURE",
       "data": {
            "0x5XX6": [
                "battery_voltage",
                "current"
            ],
            "0x5XX8": [
                "acceleration_pedal_position",
                "brake_pedal"
            ],
            "0x5XX9": [
                "odometer",
                "vehicle_speed"
            ]
         }
       "err": "<err>",
       "msg": "<msg>"
    }
 ```
 
### Get BleTag History Information
**Restricted/Subject to availability of BleTag data**
**and Maximum of 7 days worth of data can be queried**
#### BleTag History data 
 - BleTag History data can be obtained using the following API:
 ```bash
    curl https://apiplatform.intellicar.in/api/standard/getbletagshistory \
        --header 'Content-Type: application/json' \
        --data '{"token": "<token>", "vehicleno": "<vehicleno>", "starttime": "<epoch-utc>", "endtime": "<epoch-utc>"}'
 ```
 - Response structure:
 ```json
    {
       "status": "SUCCESS|FAILURE",
       "data": [
         {
            "time": "epoch-utc",
            "hall1_detected1": "<val>",
            "hall2_detected1": "<val>",
            "humi1": "<val>",
            "lux1": "<val>",
            "mov_detected1": "<val>",
            "temp1": "<val>"
        },
        {
            "time": "epoch-utc",
            "hall1_detected1": "<val>",
            "hall2_detected1": "<val>",
            "humi1": "<val>",
            "lux1": "<val>",
            "mov_detected1": "<val>",
            "temp1": "<val>"
        },
        {
            "time": "epoch-utc",
            "hall1_detected1": "<val>",
            "hall2_detected1": "<val>",
            "humi1": "<val>",
            "lux1": "<val>",
            "mov_detected1": "<val>",
            "temp1": "<val>"
        }
         ]
       "err": "<err>",
       "msg": "<msg>"
    }
 ```
 
### Vehicle Bulk Lock and Unlock
#### Vehicle bulk Lock 
 - Bulk lock can be performed using the following API:
 ```bash
    curl https://apiplatform.intellicar.in/api/standard/lock \
        --header 'Content-Type: application/json' \
        --data '{"token": "<token>", "vehicleno": ["<vehicleno>", "<vehicleno>", "<vehicleno>"]}'
 ```
 - Response structure:
 ```json
    {
       "status": "SUCCESS|FAILURE",
       "data": {
          "LockCmndSentSuccess": [
             "<vehicleno>",
             "<vehicleno>"
          ],
          "LockCmndSentFailure": [
             "<vehicleno>"
          ]
       },
       "err": "<err>",
       "msg": "<msg>"
    }
 ```
 #### Vehicle bulk Unlock 
 - Bulk unlock can be performed using the following API:
 ```bash
    curl https://apiplatform.intellicar.in/api/standard/unlock \
        --header 'Content-Type: application/json' \
        --data '{"token": "<token>", "vehicleno": ["<vehicleno>", "<vehicleno>", "<vehicleno>"]}'
 ```
 - Response structure:
 ```json
    {
       "status": "SUCCESS|FAILURE",
       "data": {
          "UnlockCmndSentSuccess": [
             "<vehicleno>",
             "<vehicleno>"
          ],
          "UnlockCmndSentFailure": [
             "<vehicleno>"
          ]
       },
       "err": "<err>",
       "msg": "<msg>"
    }
 ``` 

 ### Vehicles Alerts/Alarms Info 
 - vehicles alarm/alert info can be fetched using the following API:
 ```bash
    curl https://apiplatform.intellicar.in/api/standard/alarms \
        --header 'Content-Type: application/json' \
        --data '{"token": "<token>", "vehicleno": ["<vehicleno>", "<vehicleno>", "<vehicleno>"],"starttime": "<epoch-utc>", "endtime": "<epoch-utc>", "alarmtypes": ["<alarmtype>", "<alarmtype>"]}'
 ```
 - Response structure:
 ```json
    {
       "status": "SUCCESS|FAILURE",
       "data": {
          "vehicleno": [
             "<alert_details>",
             "<alert_details>"
          ],
          "vehicleno": [
             "<alert_details>",
             "<alert_details>"
          ]
       },
       "err": "<err>",
       "msg": "<msg>"
    }
 ``` 


 