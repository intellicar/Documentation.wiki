
## GetTokenForVehicleNo API (POST)

    
>  **Note that the above URL is for testing purposes only. The developer will be given a new URL and API_KEY for production deployment**

>  **https://apiplatform.intellicar.in/api/laftoken/v1/getlaftokenforvehicleno**

> **Param**

```
{
    "vehicleno":"KA03MF8135",
    "starttime":164458163800,
    "endtime": 1676117638000,
    "cmds":["gps","can","lock", "unlock"],
    "phone_publickey":"DB6745BB159E85EEC52D356C36035D1E0968928391AAACFFC72C092E47C05549"
}
```
  
  

> **Response**

  
```
{
	"status": "SUCCESS",
	"data": {
		"vehicleno": "KA03MF8135",
		"device_id": "3B0D2AE9F56B7A34",
		"device_name": "3B0D2AE9F56B7A34",
		"debug": false,
		"token": "01586E784A26000000707B6540860100000093DEF3EC7E010000070100020003000400050006000C0024ECC9DFA26DB136498D204E80F604AA3352E019D37F937050F0722824795C3ADB6745BB159E85EEC52D356C36035D1E0968928391AAACFFC72C092E47C0554938DE2E2F3714897C1A5C420478E5C606AF4169058870B9CE82EE294C99B27FFCFF1A6FB6FE48830130AC1DCB48C4C4F5292BF0284BAA584C23245A0281433D06",
               "lockcmd":"1,1E0968928391AAACFFC72C0",
               "unlockcmd":"4,006000C0024ECC9DFA26DB13649"
	},
	"err": null,
	"msg": "Got the token"
}
```

starttime and endtime are in epoch millisec