# New Push Request

### From PM

1. Client name 
2. Parent group name 
3. API user 
4. Group name
5. List of device types
6. Total no of devices

### From Client

 1. Push URL
 2. Authentication process 
 3. Token validity
 4. Push mechanism: Realtime/Batch
 5. Complete Data format
 6. Payment status 

# Existing PUSH Update

1. Client name
2. Parent group name
3. Api user
4. Group name
5. The list of device types requires changes


1. Push URL
2. Authentication process + Token validity
3. Push mechanism: Realtime/Batch
4. Complete Data format 
5. Payment status

# Standard format
### costing 20₹/vehicle/month (30 sec CAN and GPS)
### initial setup cost 5000. (Dev setup cost)

# Sample bulk push structure
Note: CAN data will be dynamic. We will send all parameters we receive and exclude any parameters we don't receive. Multiple vehicles may be present in single push.
```
{
    "bulkData": [
        {
            "vehicleNo": "GJ01TH4028",
            "type": "gps",
            "data": {
                "lng": 72.563858,
                "ignstatus": 0,
                "time": 1696120392000,
                "alti": 0,
                "lat": 23.117,
                "speed": 1
            }
        },
        {
            "vehicleNo": "GJ01TH4028",
            "type": "can",
            "data": {
                "cell_voltage_01": "4.135",
                "cell_voltage_02": "4.139",
                "current": "17",
                "soc": "99",
                "soh": "98",
                "cell_voltage_03": "4.136",
                "cell_voltage_04": "4.136",
                "cell_voltage_05": "4.136",
                "cell_voltage_06": "4.136",
                "cell_voltage_07": "4.139",
                "cell_voltage_08": "4.138",
                "cell_voltage_09": "4.139",
                "cell_voltage_10": "4.139",
                "cell_voltage_11": "4.138",
                "cell_voltage_12": "4.141",
                "cell_voltage_13": "4.143",
                "cell_voltage_14": "4.13",
                "no_of_cells": "14",
                "allow_charging": "1",
                "allow_discharging": "1",
                "cell_balancing_status": "0",
                "cell_connection_fault": "0",
                "cell_difference_fault": "0",
                "cell_over_voltage_fault": "0",
                "cell_under_voltage_fault": "0",
                "charge_cycle": "387",
                "load_status": "4",
                "occ_fault": "0",
                "over_current_continuous_discharging_fault": "0",
                "over_current_discharging_fault": "0",
                "over_temperature_brd_fault": "0",
                "over_temperature_fault": "0",
                "pack_voltage_voltage_fault": "0",
                "prd_fault": "0",
                "short_circuit_fault": "0",
                "under_temperature_brd_fault": "0",
                "under_temperature_fault": "0",
                "cell_temperature_01": "41",
                "cell_temperature_02": "40",
                "cell_temperature_03": "40",
                "no_of_temperature_sensors": "3"
            }
        }
    ]
}
```