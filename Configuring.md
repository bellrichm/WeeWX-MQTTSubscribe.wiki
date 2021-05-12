# Introduction to configuring MQTTSubscribe

There are three major pieces to the MQTTSubscribe configuration.

## The `[MQTTSubscribeDriver]/[MQTTSubscribeSection]` section

This configures the MQTT connection and any necessary WeeWX options.

### host

The MQTT server. The default is `localhost`.

### port

The port to connect to. The default  is `1883`.

### keepalive

Maximum period in seconds allowed between communications with the broker. The default is `60`.

#### username

username for broker authentication. The default is `None`.

#### password

password for broker authentication. The default is `None`.

## The `[[topics]]` section

This has the the MQTT topics that are to be subscribed to along with options used to control processing of the messages.
Most of the options control if the message should be ignored due to its timestamp.
See the [Date Time Processing](Date-Time-processing.md) page for a detailed explanation of these.

### unit_system

used to set the unit system for messages that do not specify units. The default is `US`.

### `[[[Message]]]`

**Coming soon.**

This contains the information necessary to parse the MQTT message into a WeeWX name/value dictionary.
Out of the box MQTTSubscribe supports JSON formatted messages, name=value format, or a topic for each individual data element.
Replaces the `[[message_callback]]` section.

#### type

Selects the parser to use. valid values are, `json`, `keyword`, or `individual`.

#### flatten_delimiter

Only used when type is `json`. When the json is nested, the delimiter between the hierarchies. The default is `_`.

#### keyword_delimiter

Only used when type is `keyword`. The delimiter between fieldname and value pairs. (field1=value1, field2=value2). The default is `=`.

#### keyword_separator

Only used when type is `keyword`. The separator between fieldname and value pairs. (field1=value1, field2=value2). The default is `,`.

### The `[[[topic-name]]]` sections

Each topic to subscribe to has its own section that is the name of the topic to subscribe to.

### The `[[[[field-name]]]]` sections

Under each `[[[topic-name]]]` any fields that need configuring are designated via a `[[[[field-name]]]]` section.
This information maybe in a `sensor-map`, `label-map`, etc. in other drivers or services.

Some common configuration options for a field are:

#### name

The WeeWX name.

#### ignore

Set to `true` if the field should be ignored. The default is `false`.

#### conversion_type

The conversion type (bool, float, or int) necessary for WeeWX compatibility.  The default is `float`.

#### contains_total

Set to `true` if the incoming data is cumulative value (for example, rain total) and the WeeWX field expects an increment value.. The default is `false`.

## The `[[message_callback]]` section

This contains the information necessary to parse the MQTT message into a WeeWX name/value dictionary.
Out of the box MQTTSubscribe supports JSON formatted messages, name=value format, or a topic for each individual data element.

**Coming soon:** Deprecated, use `[[[Message]]]` under the `[[topics]]` section.

### type

Selects the parser to use. valid values are, `json`, `keyword`, or `individual`.

#### flatten_delimiter

Only used when type is `json`. When the json is nested, the delimiter between the hierarchies. The default is `_`.

#### keyword_delimiter

Only used when type is `keyword`. The delimiter between fieldname and value pairs. (field1=value1, field2=value2). The default is `=`.

#### keyword_separator

Only used when type is `keyword`. The separator between fieldname and value pairs. (field1=value1, field2=value2). The default is `,`.

## Additional information

- Information on configuring the less common options can be found [here](https://github.com/bellrichm/WeeWX-MQTTSubscribe/wiki/Configuring-additional-options).
- Complete examples for [json](https://github.com/bellrichm/WeeWX-MQTTSubscribe/wiki/json-example),
[keyword](https://github.com/bellrichm/WeeWX-MQTTSubscribe/wiki/keyword-example),
and [individual](https://github.com/bellrichm/WeeWX-MQTTSubscribe/wiki/individual-example) payloads.
- An in depth explaination of date/time 'filtering' is [here](https://github.com/bellrichm/WeeWX-MQTTSubscribe/wiki/Date-Time-processing).
