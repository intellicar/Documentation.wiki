# New Push Request

[PUSH Request Form](https://docs.google.com/forms/d/1Fg57wBMR6j95Ro760ydMG7rbFQYcj6jzMC3rSW5VaW4/edit#responses)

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



# Sample bulk push structure
Note: CAN data will be dynamic. We will send all parameters we receive and exclude any parameters we don't receive. Multiple vehicles may be present in a single push.
```
{
    "bulkData": [
        {
            "vehicle_number": "KA031243",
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
            "vehicle_number": "KA019988",
            "type": "can",
            "data": {
                "time": 1696120395000,
                "allow_charging": 1,
                "allow_discharging": 1,
                "battery_voltage": 52.94,
                "current": 7.28,
                "load_status": 3,
                "soc": 67,
                "soh": 100,
                "alert": 0,
                "alert_board_over_temp": 0,
                "alert_board_under_temp": 0,
                "alert_cell_conn_broken": 0,
                "alert_cell_diff_fault_battery_is_disbalanced": 0,
                "alert_cell_over_voltage_charged": 0,
                "alert_cell_under_voltage_discharged": 0,
                "alert_over_current_charging": 0,
                "alert_over_current_cont_charging": 0,
                "alert_over_current_discharging": 0,
                "alert_over_temp": 0,
                "alert_pack_ov_fault_total_pack_voltage_is_higher_than_set_threshold": 0,
                "alert_prl_fault_fault_in_battery_connected_in_parallel": 0,
                "alert_short_circuit": 0,
                "alert_thermal_runaway": 0,
                "alert_under_temp": 0,
                "power": 3440,
                "battery_capacity": 100,
                "charge_cycle": 16,
                "chemistry": 2,
                "cell_temperature_01": 38,
                "cell_temperature_02": 38,
                "cell_temperature_03": 38,
                "cell_temperature_04": 38,
                "cell_temperature_05": -80,
                "cell_temperature_06": -80,
                "no_of_temperature_sensors": 4,
                "cell_voltage_01": 3.088,
                "cell_voltage_02": 3.308,
                "cell_voltage_03": 3.308,
                "no_of_cells": 16,
                "cell_voltage_04": 3.308,
                "cell_voltage_05": 3.309,
                "cell_voltage_06": 3.309,
                "cell_voltage_07": 3.31,
                "cell_voltage_08": 3.308,
                "cell_voltage_09": 3.309,
                "cell_voltage_10": 3.309,
                "cell_voltage_11": 3.308,
                "cell_voltage_12": 3.309,
                "cell_voltage_13": 3.31,
                "cell_voltage_14": 3.31,
                "cell_voltage_15": 3.311,
                "cell_voltage_16": 3.311,
                "bms_id": 882384460,
                "bat_id_1": 20,
                "bat_id_2": 0,
                "bat_id_3": 0,
                "bat_id_4": 0,
                "bat_id_5": 0,
                "bat_id_6": 0,
                "bat_id_7": 0,
                "bat_id_8": 0,
                "bat_id_10": 0,
                "bat_id_11": 0,
                "bat_id_12": 0,
                "bat_id_13": 0,
                "bat_id_14": 0,
                "bat_id_15": 0,
                "bat_id_16": 0,
                "bat_id_9": 0
            }
        }
    ]
}
```

```
###Realtime GPS
{
            "vehicle_number": "KA031243",
            "type": "gps",
            "data": {
                "lng": 72.563858,
                "ignstatus": 0,
                "time": 1696120392000,
                "alti": 0,
                "lat": 23.117,
                "speed": 1
            }
        }```
####Realtime CAN
       ``` {
            "vehicle_number": "KA019988",
            "type": "can",
            "data": {
                "time": 1696120395000,
                "allow_charging": 1,
                "allow_discharging": 1,
                "battery_voltage": 52.94,
                "current": 7.28,
                "load_status": 3,
                "soc": 67,
                "soh": 100,
                "alert": 0,
                "alert_board_over_temp": 0,
                "alert_board_under_temp": 0,
                "alert_cell_conn_broken": 0,
                "alert_cell_diff_fault_battery_is_disbalanced": 0,
                "alert_cell_over_voltage_charged": 0,
                "alert_cell_under_voltage_discharged": 0,
                "alert_over_current_charging": 0,
                "alert_over_current_cont_charging": 0,
                "alert_over_current_discharging": 0,
                "alert_over_temp": 0,
                "alert_pack_ov_fault_total_pack_voltage_is_higher_than_set_threshold": 0,
                "alert_prl_fault_fault_in_battery_connected_in_parallel": 0,
                "alert_short_circuit": 0,
                "alert_thermal_runaway": 0,
                "alert_under_temp": 0,
                "power": 3440,
                "battery_capacity": 100,
                "charge_cycle": 16,
                "chemistry": 2,
                "cell_temperature_01": 38,
                "cell_temperature_02": 38,
                "cell_temperature_03": 38,
                "cell_temperature_04": 38,
                "cell_temperature_05": -80,
                "cell_temperature_06": -80,
                "no_of_temperature_sensors": 4,
                "cell_voltage_01": 3.088,
                "cell_voltage_02": 3.308,
                "cell_voltage_03": 3.308,
                "no_of_cells": 16,
                "cell_voltage_04": 3.308,
                "cell_voltage_05": 3.309,
                "cell_voltage_06": 3.309,
                "cell_voltage_07": 3.31,
                "cell_voltage_08": 3.308,
                "cell_voltage_09": 3.309,
                "cell_voltage_10": 3.309,
                "cell_voltage_11": 3.308,
                "cell_voltage_12": 3.309,
                "cell_voltage_13": 3.31,
                "cell_voltage_14": 3.31,
                "cell_voltage_15": 3.311,
                "cell_voltage_16": 3.311,
                "bms_id": 882384460,
                "bat_id_1": 20,
                "bat_id_2": 0,
                "bat_id_3": 0,
                "bat_id_4": 0,
                "bat_id_5": 0,
                "bat_id_6": 0,
                "bat_id_7": 0,
                "bat_id_8": 0,
                "bat_id_10": 0,
                "bat_id_11": 0,
                "bat_id_12": 0,
                "bat_id_13": 0,
                "bat_id_14": 0,
                "bat_id_15": 0,
                "bat_id_16": 0,
                "bat_id_9": 0
            }
        }
    ```