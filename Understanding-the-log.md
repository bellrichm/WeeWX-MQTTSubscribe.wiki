# Understanding the log

## Configuration

The following configuration was used to create the log to be examined.

```

[MQTTSubscribeDriver]
    driver = user.MQTTSubscribe
    host = weather-data.local

    [[message_callback]]
        type = individual
    
    [[topics]]
        topic_tail_is_fieldname = True
        #[[[weather/archive]]]
        [[[Xweather/loop]]]
        [[[X3weather/individual-test/#]]]
            topic_tail_is_fieldname = True
        [[[X2weather/individual-test/#]]]
            ignore = True
            [[[[weather/individual-test/windSpeed]]]]
                ignore = False
                name = windSpeed
            [[[[weather/individual-test/windDir]]]]
                ignore = False
                name = windDir
            [[[[weather/individual-test/windGust]]]]
                ignore = False
                name = windGust
            [[[[weather/individual-test/windGustDir]]]]
                ignore = False
                name = windGustDir
            [[[[weather/individual-test/altimeter]]]]
                ignore = False
                name = altimeter 
            [[[[weather/individual-test/outHumidity]]]]
                ignore = False
                name = outHumidity
            [[[[weather/individual-test/barometer]]]]
                ignore = False
                name = barometer
            [[[[weather/individual-test/windchill]]]]
                ignore = False
                name = windchill
            [[[[weather/individual-test/dewpoint]]]]
                ignore = False
                name = dewpoint 
            [[[[weather/individual-test/rain]]]]
                ignore = False
                name = rain
            [[[[weather/individual-test/pressure]]]]
                ignore = False
                name = pressure
            [[[[weather/individual-test/appTemp]]]]
                ignore = False
                name = appTemp
            [[[[weather/individual-test/UV]]]]
                ignore = False
                name = UV
            [[[[weather/individual-test/outTemp]]]]
                ignore = False
                name = outTemp
            [[[[weather/individual-test/cloudbase]]]] 
                ignore = False
                name = cloudbase 

            [[[weather/individual-test/windSpeed]]]
            [[[weather/individual-test/windDir]]]
            [[[weather/individual-test/windGust]]]
            [[[weather/individual-test/windGustDir]]]
            [[[weather/individual-test/outHumidity]]]
            [[[weather/individual-test/barometer]]]
            [[[weather/individual-test/windchill]]]
            [[[weather/individual-test/dewpoint]]]
            [[[weather/individual-test/appTemp]]]
            [[[weather/individual-test/outTemp]]]
```

## Initialization

### Important information about the environment

```
2020-12-17 16:46:21 DEBUG (Driver) Using weewx version 4.1.1
2020-12-17 16:46:21 DEBUG (Driver) Using Python 3.8.2 (default, May  3 2020, 08:25:13) 
[GCC 7.5.0]
2020-12-17 16:46:21 DEBUG (Driver) Platform Linux-5.4.0-58-generic-x86_64-with-glibc2.27
2020-12-17 16:46:21 DEBUG (Driver) Locale is 'en_US.UTF-8'
2020-12-17 16:46:21 INFO (Driver) Version is 2.0.0-rc03
2020-12-17 16:46:21 INFO (Driver) Log level: 0
2020-12-17 16:46:21 INFO (Driver) Log debug setting: 1
2020-12-17 16:46:21 INFO (Driver) Log console: False
2020-12-17 16:46:21 INFO (Driver) Log file: weewx-log.txt
```

### The 'raw' configuration information

```
2020-12-17 16:46:21 DEBUG (Driver) sanitized configuration removed ['password']
2020-12-17 16:46:21 DEBUG (Driver) MQTTSUBscriber sanitized_service_dict is {'logging_filename': 'weewx-log.txt', 'topics': {'collect_observations': 'False', 'topic_tail_is_fieldname': 'True', 'Xweather/loop': {}, 'X3weather/individual-test/#': {'topic_tail_is_fieldname': 'True'}, 'X2weather/individual-test/#': {'ignore': 'True', 'weather/individual-test/windSpeed': {'ignore': 'False', 'name': 'windSpeed'}, 'weather/individual-test/windDir': {'ignore': 'False', 'name': 'windDir'}, 'weather/individual-test/windGust': {'ignore': 'False', 'name': 'windGust'}, 'weather/individual-test/windGustDir': {'ignore': 'False', 'name': 'windGustDir'}, 'weather/individual-test/altimeter': {'ignore': 'False', 'name': 'altimeter'}, 'weather/individual-test/outHumidity': {'ignore': 'False', 'name': 'outHumidity'}, 'weather/individual-test/barometer': {'ignore': 'False', 'name': 'barometer'}, 'weather/individual-test/windchill': {'ignore': 'False', 'name': 'windchill'}, 'weather/individual-test/dewpoint': {'ignore': 'False', 'name': 'dewpoint'}, 'weather/individual-test/rain': {'ignore': 'False', 'name': 'rain'}, 'weather/individual-test/pressure': {'ignore': 'False', 'name': 'pressure'}, 'weather/individual-test/appTemp': {'ignore': 'False', 'name': 'appTemp'}, 'weather/individual-test/UV': {'ignore': 'False', 'name': 'UV'}, 'weather/individual-test/outTemp': {'ignore': 'False', 'name': 'outTemp'}, 'weather/individual-test/cloudbase': {'ignore': 'False', 'name': 'cloudbase'}}, 'weather/individual-test/windSpeed': {}, 'weather/individual-test/windDir': {}, 'weather/individual-test/windGust': {}, 'weather/individual-test/windGustDir': {}, 'weather/individual-test/outHumidity': {}, 'weather/individual-test/barometer': {}, 'weather/individual-test/windchill': {}, 'weather/individual-test/dewpoint': {}, 'weather/individual-test/appTemp': {}, 'weather/individual-test/outTemp': {}}, 'host': 'weather-data.local', 'port': '1883', 'keepalive': '60', 'console': 'False', 'message_callback': {'type': 'individual'}, 'contains_total': 'True', 'driver': 'user.MQTTSubscribe'}
```

### Important configuration information

```
2020-12-17 16:46:21 DEBUG (Driver) TopicManager self.collect_wind_across_loops is True
2020-12-17 16:46:21 DEBUG (Driver) TopicManager self.collect_observations is False
2020-12-17 16:46:21 DEBUG (Driver) TopicManager self.subscribed_topics is {'Xweather/loop': {'type': 'normal', 'unit_system': 1, 'msg_id_field': None, 'qos': 0, 'topic_tail_is_fieldname': True, 'use_server_datetime': False, 'ignore_start_time': False, 'ignore_end_time': False, 'adjust_start_time': 0.0, 'adjust_end_time': 0.0, 'datetime_format': None, 'offset_format': None, 'ignore': False, 'max_queue': 9223372036854775807, 'queue': deque([]), 'ignore_msg_id_field': [], 'fields': {}}, 'X3weather/individual-test/#': {'type': 'normal', 'unit_system': 1, 'msg_id_field': None, 'qos': 0, 'topic_tail_is_fieldname': True, 'use_server_datetime': False, 'ignore_start_time': False, 'ignore_end_time': False, 'adjust_start_time': 0.0, 'adjust_end_time': 0.0, 'datetime_format': None, 'offset_format': None, 'ignore': False, 'max_queue': 9223372036854775807, 'queue': deque([]), 'ignore_msg_id_field': [], 'fields': {}}, 'X2weather/individual-test/#': {'type': 'normal', 'unit_system': 1, 'msg_id_field': None, 'qos': 0, 'topic_tail_is_fieldname': True, 'use_server_datetime': False, 'ignore_start_time': False, 'ignore_end_time': False, 'adjust_start_time': 0.0, 'adjust_end_time': 0.0, 'datetime_format': None, 'offset_format': None, 'ignore': True, 'max_queue': 9223372036854775807, 'queue': deque([]), 'ignore_msg_id_field': [], 'fields': {'weather/individual-test/windSpeed': {'name': 'windSpeed', 'ignore': False, 'contains_total': False, 'conversion_type': 'float'}, 'weather/individual-test/windDir': {'name': 'windDir', 'ignore': False, 'contains_total': False, 'conversion_type': 'float'}, 'weather/individual-test/windGust': {'name': 'windGust', 'ignore': False, 'contains_total': False, 'conversion_type': 'float'}, 'weather/individual-test/windGustDir': {'name': 'windGustDir', 'ignore': False, 'contains_total': False, 'conversion_type': 'float'}, 'weather/individual-test/altimeter': {'name': 'altimeter', 'ignore': False, 'contains_total': False, 'conversion_type': 'float'}, 'weather/individual-test/outHumidity': {'name': 'outHumidity', 'ignore': False, 'contains_total': False, 'conversion_type': 'float'}, 'weather/individual-test/barometer': {'name': 'barometer', 'ignore': False, 'contains_total': False, 'conversion_type': 'float'}, 'weather/individual-test/windchill': {'name': 'windchill', 'ignore': False, 'contains_total': False, 'conversion_type': 'float'}, 'weather/individual-test/dewpoint': {'name': 'dewpoint', 'ignore': False, 'contains_total': False, 'conversion_type': 'float'}, 'weather/individual-test/rain': {'name': 'rain', 'ignore': False, 'contains_total': False, 'conversion_type': 'float'}, 'weather/individual-test/pressure': {'name': 'pressure', 'ignore': False, 'contains_total': False, 'conversion_type': 'float'}, 'weather/individual-test/appTemp': {'name': 'appTemp', 'ignore': False, 'contains_total': False, 'conversion_type': 'float'}, 'weather/individual-test/UV': {'name': 'UV', 'ignore': False, 'contains_total': False, 'conversion_type': 'float'}, 'weather/individual-test/outTemp': {'name': 'outTemp', 'ignore': False, 'contains_total': False, 'conversion_type': 'float'}, 'weather/individual-test/cloudbase': {'name': 'cloudbase', 'ignore': False, 'contains_total': False, 'conversion_type': 'float'}}}, 'weather/individual-test/windSpeed': {'type': 'normal', 'unit_system': 1, 'msg_id_field': None, 'qos': 0, 'topic_tail_is_fieldname': True, 'use_server_datetime': False, 'ignore_start_time': False, 'ignore_end_time': False, 'adjust_start_time': 0.0, 'adjust_end_time': 0.0, 'datetime_format': None, 'offset_format': None, 'ignore': False, 'max_queue': 9223372036854775807, 'queue': deque([]), 'ignore_msg_id_field': [], 'fields': {}}, 'weather/individual-test/windDir': {'type': 'normal', 'unit_system': 1, 'msg_id_field': None, 'qos': 0, 'topic_tail_is_fieldname': True, 'use_server_datetime': False, 'ignore_start_time': False, 'ignore_end_time': False, 'adjust_start_time': 0.0, 'adjust_end_time': 0.0, 'datetime_format': None, 'offset_format': None, 'ignore': False, 'max_queue': 9223372036854775807, 'queue': deque([]), 'ignore_msg_id_field': [], 'fields': {}}, 'weather/individual-test/windGust': {'type': 'normal', 'unit_system': 1, 'msg_id_field': None, 'qos': 0, 'topic_tail_is_fieldname': True, 'use_server_datetime': False, 'ignore_start_time': False, 'ignore_end_time': False, 'adjust_start_time': 0.0, 'adjust_end_time': 0.0, 'datetime_format': None, 'offset_format': None, 'ignore': False, 'max_queue': 9223372036854775807, 'queue': deque([]), 'ignore_msg_id_field': [], 'fields': {}}, 'weather/individual-test/windGustDir': {'type': 'normal', 'unit_system': 1, 'msg_id_field': None, 'qos': 0, 'topic_tail_is_fieldname': True, 'use_server_datetime': False, 'ignore_start_time': False, 'ignore_end_time': False, 'adjust_start_time': 0.0, 'adjust_end_time': 0.0, 'datetime_format': None, 'offset_format': None, 'ignore': False, 'max_queue': 9223372036854775807, 'queue': deque([]), 'ignore_msg_id_field': [], 'fields': {}}, 'weather/individual-test/outHumidity': {'type': 'normal', 'unit_system': 1, 'msg_id_field': None, 'qos': 0, 'topic_tail_is_fieldname': True, 'use_server_datetime': False, 'ignore_start_time': False, 'ignore_end_time': False, 'adjust_start_time': 0.0, 'adjust_end_time': 0.0, 'datetime_format': None, 'offset_format': None, 'ignore': False, 'max_queue': 9223372036854775807, 'queue': deque([]), 'ignore_msg_id_field': [], 'fields': {}}, 'weather/individual-test/barometer': {'type': 'normal', 'unit_system': 1, 'msg_id_field': None, 'qos': 0, 'topic_tail_is_fieldname': True, 'use_server_datetime': False, 'ignore_start_time': False, 'ignore_end_time': False, 'adjust_start_time': 0.0, 'adjust_end_time': 0.0, 'datetime_format': None, 'offset_format': None, 'ignore': False, 'max_queue': 9223372036854775807, 'queue': deque([]), 'ignore_msg_id_field': [], 'fields': {}}, 'weather/individual-test/windchill': {'type': 'normal', 'unit_system': 1, 'msg_id_field': None, 'qos': 0, 'topic_tail_is_fieldname': True, 'use_server_datetime': False, 'ignore_start_time': False, 'ignore_end_time': False, 'adjust_start_time': 0.0, 'adjust_end_time': 0.0, 'datetime_format': None, 'offset_format': None, 'ignore': False, 'max_queue': 9223372036854775807, 'queue': deque([]), 'ignore_msg_id_field': [], 'fields': {}}, 'weather/individual-test/dewpoint': {'type': 'normal', 'unit_system': 1, 'msg_id_field': None, 'qos': 0, 'topic_tail_is_fieldname': True, 'use_server_datetime': False, 'ignore_start_time': False, 'ignore_end_time': False, 'adjust_start_time': 0.0, 'adjust_end_time': 0.0, 'datetime_format': None, 'offset_format': None, 'ignore': False, 'max_queue': 9223372036854775807, 'queue': deque([]), 'ignore_msg_id_field': [], 'fields': {}}, 'weather/individual-test/appTemp': {'type': 'normal', 'unit_system': 1, 'msg_id_field': None, 'qos': 0, 'topic_tail_is_fieldname': True, 'use_server_datetime': False, 'ignore_start_time': False, 'ignore_end_time': False, 'adjust_start_time': 0.0, 'adjust_end_time': 0.0, 'datetime_format': None, 'offset_format': None, 'ignore': False, 'max_queue': 9223372036854775807, 'queue': deque([]), 'ignore_msg_id_field': [], 'fields': {}}, 'weather/individual-test/outTemp': {'type': 'normal', 'unit_system': 1, 'msg_id_field': None, 'qos': 0, 'topic_tail_is_fieldname': True, 'use_server_datetime': False, 'ignore_start_time': False, 'ignore_end_time': False, 'adjust_start_time': 0.0, 'adjust_end_time': 0.0, 'datetime_format': None, 'offset_format': None, 'ignore': False, 'max_queue': 9223372036854775807, 'queue': deque([]), 'ignore_msg_id_field': [], 'fields': {}}, '1608241581.458467-windGust-windGustDir-windDir-windSpeed': {'type': 'collector', 'unit_system': 1, 'qos': 0, 'topic_tail_is_fieldname': True, 'use_server_datetime': False, 'ignore_start_time': False, 'ignore_end_time': False, 'adjust_start_time': 0.0, 'adjust_end_time': 0.0, 'datetime_format': None, 'offset_format': None, 'max_queue': 9223372036854775807, 'queue': deque([])}}
2020-12-17 16:46:21 DEBUG (Driver) TopicManager self.cached_fields is {}
2020-12-17 16:46:21 INFO (Driver) message_callback_provider_name is user.MQTTSubscribe.MessageCallbackProvider
```

### MQTT parameters

```
2020-12-17 16:46:21 INFO (Driver) clientid is MQTTSubscribe-3777
2020-12-17 16:46:21 INFO (Driver) client_session is True
2020-12-17 16:46:21 INFO (Driver) host is weather-data.local
2020-12-17 16:46:21 INFO (Driver) port is 1883
2020-12-17 16:46:21 INFO (Driver) keepalive is 60
2020-12-17 16:46:21 INFO (Driver) username is None
2020-12-17 16:46:21 INFO (Driver) password is set
```

## Startup

### Connection results

```
2020-12-17 16:46:21 INFO (Driver) Connected with result code 0
2020-12-17 16:46:21 INFO (Driver) Connected flags {'session present': 0}
```

### Subscription results

```
2020-12-17 16:46:21 INFO (Driver) Subscribing to Xweather/loop has a mid 1 and rc 0
2020-12-17 16:46:21 INFO (Driver) Subscribing to X3weather/individual-test/# has a mid 2 and rc 0
2020-12-17 16:46:21 INFO (Driver) Subscribing to X2weather/individual-test/# has a mid 3 and rc 0
2020-12-17 16:46:21 INFO (Driver) Subscribing to weather/individual-test/windSpeed has a mid 4 and rc 0
2020-12-17 16:46:21 INFO (Driver) Subscribing to weather/individual-test/windDir has a mid 5 and rc 0
2020-12-17 16:46:21 INFO (Driver) Subscribing to weather/individual-test/windGust has a mid 6 and rc 0
2020-12-17 16:46:21 INFO (Driver) Subscribing to weather/individual-test/windGustDir has a mid 7 and rc 0
2020-12-17 16:46:21 INFO (Driver) Subscribing to weather/individual-test/outHumidity has a mid 8 and rc 0
2020-12-17 16:46:21 INFO (Driver) Subscribing to weather/individual-test/barometer has a mid 9 and rc 0
2020-12-17 16:46:21 INFO (Driver) Subscribing to weather/individual-test/windchill has a mid 10 and rc 0
2020-12-17 16:46:21 INFO (Driver) Subscribing to weather/individual-test/dewpoint has a mid 11 and rc 0
2020-12-17 16:46:21 INFO (Driver) Subscribing to weather/individual-test/appTemp has a mid 12 and rc 0
2020-12-17 16:46:21 INFO (Driver) Subscribing to weather/individual-test/outTemp has a mid 13 and rc 0
2020-12-17 16:46:21 INFO (Driver) Subscribing to 1608241581.458467-windGust-windGustDir-windDir-windSpeed has a mid 14 and rc 0
```

### Information from the on_subscribe callback

```
2020-12-17 16:46:21 INFO (Driver) Subscribed to mid: 1 is size 1 has a QOS of 0
2020-12-17 16:46:21 INFO (Driver) Subscribed to mid: 2 is size 1 has a QOS of 0
2020-12-17 16:46:21 INFO (Driver) Subscribed to mid: 3 is size 1 has a QOS of 0
2020-12-17 16:46:21 INFO (Driver) Subscribed to mid: 4 is size 1 has a QOS of 0
2020-12-17 16:46:21 INFO (Driver) Subscribed to mid: 5 is size 1 has a QOS of 0
2020-12-17 16:46:21 INFO (Driver) Subscribed to mid: 6 is size 1 has a QOS of 0
2020-12-17 16:46:21 INFO (Driver) Subscribed to mid: 7 is size 1 has a QOS of 0
2020-12-17 16:46:21 INFO (Driver) Subscribed to mid: 8 is size 1 has a QOS of 0
2020-12-17 16:46:21 INFO (Driver) Subscribed to mid: 9 is size 1 has a QOS of 0
2020-12-17 16:46:21 INFO (Driver) Subscribed to mid: 10 is size 1 has a QOS of 0
2020-12-17 16:46:21 INFO (Driver) Subscribed to mid: 11 is size 1 has a QOS of 0
2020-12-17 16:46:21 INFO (Driver) Subscribed to mid: 12 is size 1 has a QOS of 0
2020-12-17 16:46:21 INFO (Driver) Subscribed to mid: 13 is size 1 has a QOS of 0
2020-12-17 16:46:21 INFO (Driver) Subscribed to mid: 14 is size 1 has a QOS of 0
```

## Processing

### Second thread

The line with the prefix `MessageCallbackProvider data-> incoming` is the 'raw' topic, qos, reatain value, and message received from MQTT.
The line with the prefix `TopicManager data-> incoming` is the data as it is being placed on a queue to be processed in the main thread.
If necessary, the field has been renamed, converted to the appropriate units, etc.

```
2020-12-17 16:46:22 DEBUG (Driver) MessageCallbackProvider data-> incoming topic: weather/individual-test/outHumidity, QOS: 0, retain: 0, payload: b'86.0'
2020-12-17 16:46:22 DEBUG (Driver) TopicManager data-> incoming weather/individual-test/outHumidity: outHumidity: 86.0
2020-12-17 16:46:22 DEBUG (Driver) MessageCallbackProvider data-> incoming topic: weather/individual-test/barometer, QOS: 0, retain: 0, payload: b'29.635'
2020-12-17 16:46:22 DEBUG (Driver) TopicManager data-> incoming weather/individual-test/barometer: barometer: 29.635
2020-12-17 16:46:22 DEBUG (Driver) MessageCallbackProvider data-> incoming topic: weather/individual-test/windchill, QOS: 0, retain: 0, payload: b'15.4'
2020-12-17 16:46:22 DEBUG (Driver) TopicManager data-> incoming weather/individual-test/windchill: windchill: 15.4
2020-12-17 16:46:22 DEBUG (Driver) MessageCallbackProvider data-> incoming topic: weather/individual-test/dewpoint, QOS: 0, retain: 0, payload: b'11.9764572925'
2020-12-17 16:46:22 DEBUG (Driver) TopicManager data-> incoming weather/individual-test/dewpoint: dewpoint: 11.9764572925
2020-12-17 16:46:22 DEBUG (Driver) MessageCallbackProvider data-> incoming topic: weather/individual-test/appTemp, QOS: 0, retain: 0, payload: b'9.75321522378'
2020-12-17 16:46:22 DEBUG (Driver) TopicManager data-> incoming weather/individual-test/appTemp: appTemp: 9.75321522378
2020-12-17 16:46:22 DEBUG (Driver) MessageCallbackProvider data-> incoming topic: weather/individual-test/windDir, QOS: 0, retain: 0, payload: b'None'
2020-12-17 16:46:22 DEBUG (Driver) TopicManager data-> incoming weather/individual-test/windDir: windDir: None
2020-12-17 16:46:22 DEBUG (Driver) MessageCallbackProvider data-> incoming topic: weather/individual-test/outTemp, QOS: 0, retain: 0, payload: b'15.4'
2020-12-17 16:46:22 DEBUG (Driver) TopicManager data-> incoming weather/individual-test/outTemp: outTemp: 15.4
2020-12-17 16:46:22 DEBUG (Driver) MessageCallbackProvider data-> incoming topic: weather/individual-test/windSpeed, QOS: 0, retain: 0, payload: b'0.0'
2020-12-17 16:46:22 DEBUG (Driver) TopicManager data-> incoming weather/individual-test/windSpeed: windSpeed: 0.0
2020-12-17 16:46:22 DEBUG (Driver) MessageCallbackProvider data-> incoming topic: weather/individual-test/windGust, QOS: 0, retain: 0, payload: b'0.0'
2020-12-17 16:46:22 DEBUG (Driver) TopicManager data-> incoming weather/individual-test/windGust: windGust: 0.0
2020-12-17 16:46:22 DEBUG (Driver) MessageCallbackProvider data-> incoming topic: weather/individual-test/windGustDir, QOS: 0, retain: 0, payload: b'None'
2020-12-17 16:46:22 DEBUG (Driver) TopicManager data-> incoming weather/individual-test/windGustDir: windGustDir: None
```

### Primary thread

The line with the prefix `TopicManager data->` is the data as its pulled of the queue to be processed.
The line with the prefix `data-> final loop packet is` is the loop packet that is returned to WeeWX to be processed.

```
2020-12-17 16:46:23 DEBUG (Driver) TopicManager data-> outgoing weather/individual-test/outHumidity: dateTime: 1608241582.770211, outHumidity: 86.0, usUnits: 1
2020-12-17 16:46:23 DEBUG (Driver) data-> final loop packet is weather/individual-test/outHumidity 2020-12-17 16:46:22 EST (1608241582): dateTime: 1608241582.770211, outHumidity: 86.0, usUnits: 1
2020-12-17 16:46:23 DEBUG (Driver) TopicManager data-> outgoing weather/individual-test/barometer: barometer: 29.635, dateTime: 1608241582.8102713, usUnits: 1
2020-12-17 16:46:23 DEBUG (Driver) data-> final loop packet is weather/individual-test/barometer 2020-12-17 16:46:22 EST (1608241582): barometer: 29.635, dateTime: 1608241582.8102713, usUnits: 1
2020-12-17 16:46:23 DEBUG (Driver) TopicManager data-> outgoing weather/individual-test/windchill: dateTime: 1608241582.8151572, usUnits: 1, windchill: 15.4
2020-12-17 16:46:23 DEBUG (Driver) data-> final loop packet is weather/individual-test/windchill 2020-12-17 16:46:22 EST (1608241582): dateTime: 1608241582.8151572, usUnits: 1, windchill: 15.4
2020-12-17 16:46:23 DEBUG (Driver) TopicManager data-> outgoing weather/individual-test/dewpoint: dateTime: 1608241582.8177156, dewpoint: 11.9764572925, usUnits: 1
2020-12-17 16:46:23 DEBUG (Driver) data-> final loop packet is weather/individual-test/dewpoint 2020-12-17 16:46:22 EST (1608241582): dateTime: 1608241582.8177156, dewpoint: 11.9764572925, usUnits: 1
2020-12-17 16:46:23 DEBUG (Driver) TopicManager data-> outgoing weather/individual-test/appTemp: appTemp: 9.75321522378, dateTime: 1608241582.837473, usUnits: 1
2020-12-17 16:46:23 DEBUG (Driver) data-> final loop packet is weather/individual-test/appTemp 2020-12-17 16:46:22 EST (1608241582): appTemp: 9.75321522378, dateTime: 1608241582.837473, usUnits: 1
2020-12-17 16:46:23 DEBUG (Driver) TopicManager data-> outgoing weather/individual-test/outTemp: dateTime: 1608241582.8381944, outTemp: 15.4, usUnits: 1
2020-12-17 16:46:23 DEBUG (Driver) data-> final loop packet is weather/individual-test/outTemp 2020-12-17 16:46:22 EST (1608241582): dateTime: 1608241582.8381944, outTemp: 15.4, usUnits: 1
```
