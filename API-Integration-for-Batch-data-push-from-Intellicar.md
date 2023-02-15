## The data will be pushed in JSON format to Client Endpoint. Below is the format of the request body.

#### Batch Data Example 
```json
{
"bulkdata": [
	{
		"_comment": "at timestamp t1 (will be part of module data)"
		"vehicleno": "VEHICLE_NO1",  
		"type" : "gps",
		"data" : {}
        },
        {
	        "_comment": "at timestamp t2"
		"vehicleno": "VEHICLE_NO1",
		"type" : "can",
		"data" : {}
        },
        {
	        "_comment": "at timestamp t2"
		"vehicleno": "VEHICLE_NO2",  
		"type" : "gps",
		"data" : {}
        },
        {
	        "_comment": "at timestamp t3"
		"vehicleno": "VEHICLE_NO2",
		"type" : "can",
		"data" : {}
        },
        {
	        "_comment": "at timestamp t3"
		"vehicleno": "VEHICLE_NO3",  
		"type" : "gps",
		"data" : {}
        },
        {
                "_comment": "at timestamp t4"
		"vehicleno": "VEHICLE_NO4",
		"type" : "can",
		"data" : {}
        },
        {
	        "_comment": "at timestamp t5"
		"vehicleno": "VEHICLE_NO1",  
		"type" : "gps",
		"data" : {}
        }
    ]
}
```

#### GPS module data example
```json
{
	"vehicleno" : "VEHICLE_NO1",
	"type" : "gps",
	"data" :  {
                "_comment": "epoch milliseconds"
		"time" : 1612092829000, 
		"latitude" : 12.964287,
		"longitude" : 77.591894,

                "_comment": "meters"
		"altitude" : 815,

		"_comment": "kmph"
		"speed" : 23, 

		"_comment": "0: ignition_off, 1: ignitoin_on"
		"ignstatus" : 0, 

		"_comment": "0 : 359 degrees where 0 points to your north"
		"heading" : 98 
	}
}
```

#### CAN module data example
```json
{
	"vehicleno" : "VEHICLE_NO1",
	"type" : "can",
	"can" : {
	        "_comment": "epoch milliseconds"
		"time" : 1612092829000,

		"_comment": "kmph"
		"speed" : 45,

		"_comment": "Engine RPM"
		"rpm" : 4580,

		"_comment": "Engine Coolant Temperature in degrees celsius"
		"ect" : 86,

		"_comment": "other parameter 4"
		"parameter4": "value4",

		"_comment": "other parameter 5"
		"parameter5": "value5"
	}
}
```

### Above is the sample structures of the CAN and GPS data, It will have other metrics that we are receiving from the vehicle/device.




### Note:
#### Intellicar will push data to client endpoint in either specific batche size or random batch size with specific time interval based on Intellicar and Client agreement.
#### Endpoint details and its credentials and any authorization to be shared by client team
#### All times are in millisec epoch
#### Any form of encoding on the json data can be accomodated as per Intellicar and client agreement.
