## The data will be pushed in JSON format to the client Endpoint. Below is the format of the request body

> __Note__ 
1. Intellicar will push data to the client endpoint in real time (as and when we receive data from vehicle).
2. Endpoint details and its credentials and any authorization to be shared by client team
3. All times are in millisec epoch
4. Any form of encoding on the json data can be accomodated as per Intellicar and client agreement.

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





