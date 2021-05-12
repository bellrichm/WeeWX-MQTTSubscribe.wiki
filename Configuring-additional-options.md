# Configuring additional options

## The `[MQTTSubscribeDriver]/[MQTTSubscribeSection]` section

This configures the MQTT connection and any necessary WeeWX options.

### log

Set to `true` to turn on MQTT logging. The default is `false`.

### clientid

The client id to use when connecting.
When running as a service, the default is MQTTSubscribeService-xxxx.
When running as a driver, the default is MQTTSubscribeDriver-xxxx.
Where xxxx is a random number between 1000 and 9999.

### clean_session

The clean_session parameter that is passed into the creation of the MQTT client. The default is `true`.

### binding

Whether to bind to the `loop` or the `archive`.
This is only used by the service.
The default is `loop`.

### enable

Set to `false` to disable the service. This is only used by the service. The default is `true`.

### wait_before_retry

When the MQTT queue becomes empty, how long in seconds before checking it. This is only used by the driver. The default is `2`.

## The `[[tls]]` section

The TLS options that are passed to tls_set method of the MQTT client. For additional information see, https://eclipse.org/paho/clients/python/docs/strptime-format-codes

### ca_certs

Path to the Certificate Authority certificate files that are to be treated as trusted by this client.

### certfile

The PEM encoded client certificate and private keys. The default is `None`.

### keyfile

The private keys. The default is `None`.

### certs_required

The certificate requirements that the client imposes on the broker. Valid values are, `none`, `optional`, `required`. The default is `required`,

### tls_version

The version of the SSL/TLS protocol to be used. Valid values are,`sslv2`, `sslv23`, `sslv3`, `tls`, `tlsv1`, `tlsv11`, `tlsv12`. The default is `tlsv12`.

### ciphers

The encryption ciphers that are allowable for this connection. Specify `None` to use the defaults. The default is `None`.

## The `[[topics]]` section

This has the the MQTT topics that are to be subscribed to along with options used to control processing of the

### qos

The QOS level to subscribe to. The default is `0`.

### datetime_format

The formatting string for converting a timestamp to an epoch datetime.
For additional information see, https://docs.python.org/3/library/datetime.html#strftime-and-strptime-format-codes
The default is `None`.

### offset_format

The formatting string for converting the time offset when converting a timestamp to an epoch datetime.
Example values are, `-hhmm`, `+hhmm`, and `hh:mm`.
The default is `None`.

### use_server_datetime

When `true`, even if the payload has a dateTime field, ignore it and use the server’s datetime. The default is `false`.

### max_queue

The maximum queue size.
When the queue is larger than this value, the oldest element is removed.
In general the queue should not grow large, but it might if the time between the driver creating packets is large and the MQTT broker publishes frequently.
Or if subscribing to 'individual' payloads with wildcards.
This results in many topic in a single queue.
The default is sys.maxsize for python 3 and sys.maxint for python 2.

### use_topic_as_fieldname

This is purely a convenience option that can be used with payloads of type ‘individual’ to flatten the configuration.
Configuring a field in a ‘individual’ payload (the topic is the fieldname and the value is the message) would look something like this.

```
[[topics]]
  [[[weather/rain]]]
    [[[[weather/rain]]]]
      name = rain
      contains_total = true
```

Leveraging the use_topic_as_fieldname, we can now write it like this.

```
[[topics]]
  use_topic_as_fieldname = true
  [[[weather/rain]]]
    name = rain
    contains_total = true
```

Either method is valid. The default setting is ‘false’.

### `[[[Message]]]`

**Coming soon.**

This contains the information necessary to parse the MQTT message into a WeeWX name/value dictionary.
Out of the box MQTTSubscribe supports JSON formatted messages, name=value format, or a topic for each individual data element.
Replaces the `[[message_callback]]` section.

### type

Selects the parser to use. valid values are, `json`, `keyword`, or `individual`.

#### flatten_delimiter

Only used when type is `json`. When the json is nested, the delimiter between the hierarchies. The default is `_`.

#### keyword_delimiter

Only used when type is `keyword`. The delimiter between fieldname and value pairs. (field1=value1, field2=value2). The default is `=`.

#### keyword_separator

Only used when type is `keyword`. The separator between fieldname and value pairs. (field1=value1, field2=value2). The default is `,`.

### For each `[[[topic]]]`

#### subscribe

Controls if an actual subscription request is made to the broker for this topic.
The default is `True`.

#### collect_wind_across_loops

By default wind data is collected together across generation of loop packets.
Setting to false results in the data only being collected together within a loop packet.
The default is `True`.

#### msg_id_field

Specifies a field name In the MQTT message whose value is appended to every field name in the message.
This enables same formatted messages to map to different WeeWX fields.
The default is `None`.
This option is only used with json payloads.

So if the different messages looked like this,

```
{
  "time":"2020-06-19 11:28:10",
  "model":"Prologue-TH",
  "subtype":9,
  "id":73,
  "channel":1,
  "battery_ok":0,
  "temperature_C":25.300,
  "button":0,
  "humidity":68
}

{
  "time":"2020-06-19 11:28:17",
  "model":"Prologue-TH",
  "subtype":9,
  "id":42,
  "channel":3,
  "battery_ok":0,
  "temperature_C":26.900,
  "button":0,
  "humidity":63
}

{
  "time":"2020-06-19 11:28:44",
  "model":"Prologue-TH",
  "subtype":9,
  "id":207,
  "channel":2,
  "battery_ok":0,
  "temperature_C":29.700,
  "button":0,
  "humidity":57
}
```

Then the configuration would look like this:

```

[[Topics]]
  [[[topic name]]]
  msg_id_field = id
  [[[[temperature_C_73]]]]
    name = extraTemp1
  [[[[temperature_C_42]]]]
    name = extraTemp2
  [[[[temperature_C_207]]]]
    name = extraTemp3
  [[[[time_73]]]]
    name = time_stamp
  [[[[time_42]]]]
    name = time_stamp
  [[[[time_207]]]]
    name = time_stamp
```

### For each `[[[[Fieldname]]]`

#### ignore_msg_id_field

When `True`, the value in the field specified in msg_id_field is not appended to the fieldname in the mqtt message. The default is `false`.

#### units

The units for this field.
This is useful if this field's units differ from the topic's unit_system's units.
For valid values see, http://www.weewx.com/docs/customizing.htm#units
The default is not set.

#### conversion_error_to_none

Controls what to do when an error occurs converting the data to the desired type.
When set to `True`, if there is an exception converting the data type, the value is set to None.
When set to `False` if there is an exception converting the data type, an error is logged and the MQTT msg is skipped.
Valid values are `True` and `False`.
The default is `False`.

#### filter_out_message_when

When the field has any of the listed values, the MQTT message is not processed.
Any set of values separated by a comma is valid. For example: v1, v2, v3.
The default is empty.
Only used for json payloads.
Note, conversion_type will most likely have to be set.

#### expires_after

Controls the ‘archive record cache’.
The ‘archive record cache’ caches values that may not be published in every archive interval.
This specifies in seconds how long the cache is valid. A value of `0` means the cache is always expired.
This is useful if the missing field should have a value of `None` instead of the previous value’.
Setting `expires_after` to `None` means the cache never expires.
The default is not set
