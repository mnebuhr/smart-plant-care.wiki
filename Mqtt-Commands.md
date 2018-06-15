# Topics

## Sending sensor data
Sends a single value for a given sensor.

### Topic
    /plant-o-meter/device/data
This topic is sent every time a sensor data value has been read. 

The payload has the following structure:

| Byte Nr       | Description   |
| ------------- | ------------- | 
| 0-5           | MAC address of the ESP |
| 6             | ID of the sensor type |
| 7             | High byte of the sensor value |
| 8             | Low byte of the sensor value |


    /plant-o-meter/device/connect
This topic is sent, when the board connects the mqtt Broker.
