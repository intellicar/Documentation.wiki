# Implementation

## 1. Start 
The start() method allows you to start scanning for a tag with a specified timeout. Once the tag is found, data is sent to the callback and the scan stops. If the timeout is reached before the tag is found, the start() method is called again.
```
FlashTag.start(timeout:<TIME_OUT>)
```
Parameters
timeout - the timeout value in seconds (Integer)

(if the timeout is set to 0 it will only scan once and stops)


## 2. Callback 

The callback method allows you to define a callback function that will be called when the tag is found. The tag data will be passed to the callback function in JSON format.

```
FlashTAG.callbackHandler = { json ->
    println(json)
}
```
Parameters
json - the tag data in JSON format (String)


## 3. Stop
The stop() method allows you to stop the scanning process.
```
FlashTAG.stop()
```

This will stop the scanning process 


