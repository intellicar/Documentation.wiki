# Implementation

## 1. Start 

```
SDK.start(timeout:<TIME_OUT>)
```

This will start scanning for the tag till timeout, Once the tag is found data is sent to callback and stops the scan, and on timeout again start is called


## 2. Callback 

```
SDK.callback{ json ->
    println(json)
}
```

This will give you tag data if found


## 3. Stop

```
SDK.stop()
```

This will stop the scanning process 


