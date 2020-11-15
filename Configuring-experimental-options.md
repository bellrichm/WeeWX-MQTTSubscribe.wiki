These may go away.
## The `[MQTTSubscribeDriver]/[MQTTSubscribeSection]` section
This configures the MQTT connection and any necessary WeeWX options.

#### logging_filename:
In addition to any WeeWX logging setup, MQTTSubscribe will also log to the specified filename. The default is `None`.

#### console:
In addition to any WeeWX logging setup, MQTTSubscribe will also log to the console. The default is `None`.

#### logging_level:
Overrides the WeeWX ‘debug’ setting. Valid values are Python’s logging levels, `CRITICAL`, `ERROR`, `WARNING`, `INFO`, `DEBUG`, and `NOTSET`. An additional value `TRACE` is also supported. This logs even more detail than `DEBUG`. The default value is `NOTSET`. But in this case `NOTSET` means to use the WeeWX ‘debug’ setting.

#### archive_topic:
Payload in this topic is processed like an archive record. This means that MQTTSubscribe is running in ‘hardware generation’ mode. The default is `None`. This is only used by the driver.


#### archive_interval:
The WeeWX archive interval. Only used when the `archive_topic` is set and MQTTSubscribe is running in ‘hardware generation’ mode. The default is ‘300’.
