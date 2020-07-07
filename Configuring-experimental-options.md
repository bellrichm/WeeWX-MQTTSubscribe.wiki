These may go away.
## The `[MQTTSubscribeDriver]/[MQTTSubscribeSection]` section
This configures the MQTT connection and any necessary WeeWX options.

logging_filename:
In addition to any WeeWX logging setup, MQTTSubscribe will also log to the specified filename. The default is ‘None’.

console:
In addition to any WeeWX logging setup, MQTTSubscribe will also log to the console. The default is ‘None’.

logging_level:
Only valid with WeeWX v4.x

archive_topic:
Payload in this topic is processed like an archive record. This means that MQTTSubscribe is running in ‘hardware generation’ mode. The default is ‘None’. This is only used by the driver.
