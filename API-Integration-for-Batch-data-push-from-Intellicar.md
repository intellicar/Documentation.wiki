## The data will be pushed in JSON format to Client Endpoint. Below is the format of the request body.

> __Note__ For more information add a **|** then info
 1. Intellicar will push data to the client endpoint in either a specific batch size or a random batch size with a particular interval of time based on 
 2. Intellicar and Client agreement.
 3. Endpoint details and their credentials and any authorization to be shared by the client team
 4. All times are in millisecond epoch
 5. Any form of encoding on the JSON data can be accommodated as per Intellicar and client agreement.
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





