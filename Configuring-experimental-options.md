# Configuring experimental options

These may change or go away.

## The `[MQTTSubscribeDriver]/[MQTTSubscribeSection]` section

This configures the MQTT connection and any necessary WeeWX options.

### archive_interval

The WeeWX archive interval. Only used when the `archive_topic` is set and MQTTSubscribe is running in ‘hardware generation’ mode. The default is ‘300’.

### archive_topic

Payload in this topic is processed like an archive record.
This means that MQTTSubscribe is running in ‘hardware generation’ mode. The default is `None`. This is only used by the driver.

### console

In addition to any WeeWX logging setup, MQTTSubscribe will also log to the console. The default is `None`.

### logging_filename

In addition to any WeeWX logging setup, MQTTSubscribe will also log to the specified filename. The default is `None`.

### logging_level

Overrides the WeeWX ‘debug’ setting. Valid values are Python’s logging levels, `CRITICAL`, `ERROR`, `WARNING`, `INFO`, `DEBUG`, and `NOTSET`.
An additional value `TRACE` is also supported. This logs even more detail than `DEBUG`. The default value is `NOTSET`.
But in this case `NOTSET` means to use the WeeWX ‘debug’ setting.

### max_loop_interval

**Coming soon.**

When no loop packet has been generated in max_loop_interval, MQTTSubscribeDriver will generate an 'empty' packet.
This can be useful to ensure that archive processing regulary happens when the MQTT payload arrives very irregularly.
Only used by the driver.
The default is 0 (off).

## The `[[topics]]` section

### `[[[message]]]`

**Coming soon.**

This contains the information necessary to parse the MQTT message into a WeeWX name/value dictionary.
Out of the box MQTTSubscribe supports JSON formatted messages, name=value format, or a topic for each individual data element.
Replaces the `[[message_callback]]` section.

#### flatten_delimiter

Only used when type is `json`. When the json is nested, the delimiter between the hierarchies. The default is `_`.

#### keyword_delimiter

Only used when type is `keyword`. The delimiter between fieldname and value pairs. (field1=value1, field2=value2). The default is `=`.

#### keyword_separator

Only used when type is `keyword`. The separator between fieldname and value pairs. (field1=value1, field2=value2). The default is `,`.

#### type

Selects the parser to use. valid values are, `json`, `keyword`, or `individual`.

## The `[[weewx]]` section

Used to configure additional observations and units for WeeWX to use.
See, [http://weewx.com/docs/customizing.htm#Creating_a_new_unit_group](http://weewx.com/docs/customizing.htm#Creating_a_new_unit_group)
This assumes a good knowledge of customizing WeeWX.
An example can be found [here](Customizing-units-and-unit-groups.md).

### The `[[[observations]]]` section

#### observation-name

Used to designate the unit_group the observation belongs to.
For example, `observation-name = unit-group-name`

### The `[[[units]]]` section

#### For each `[[[[unit-name]]]]` section

##### format

The formatting for this unit.

##### group

The unit group this unit belongs to.

##### label

The label for this unit.

##### unit_system

The unit system this unit belongs to.

##### `[[[[[conversion]]]]]` section

###### to-unit-name

The formula to use to convert to this unit.
For example, `to-unit-name = function to convert from unit to to-unit`
