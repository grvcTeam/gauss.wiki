The tool used for MQTT experiments is called mosquitto, available via apt.

To send a message, use mosquitto_pub:
```
example line here
```
To receive a message, use mosquitto_sub:
```
example line here
```
In these examples, the server IP (`-h`) and port (`-p`), the target topic/s (`-t`), and the JSON file (`-f`) are provided. See also README at [test_mqtt package](https://github.com/grvcTeam/gauss/tree/dev/test_mqtt) and [mqtt_bridge package](http://wiki.ros.org/mqtt_bridge);
