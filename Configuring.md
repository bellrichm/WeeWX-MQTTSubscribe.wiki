# Introduction to configuring MQTTSubscribe

There are three major pieces to the MQTTSubscribe configuration. 


## The `[MQTTSubscribeDriver]/[MQTTSubscribeSection]` section
This configures the MQTT connection and any necessary WeeWX options.

#### host:
The MQTT server. The default is `localhost`.

#### port:
The port to connect to. The default  is `1883`.

#### keepalive:
Maximum period in seconds allowed between communications with the broker. The default is `60`.

#### username:
username for broker authentication. The default is `None`.

#### password:
password for broker authentication. The default is `None`.

## The `[[topics]]` section
This has the the MQTT topics that are to be subscribed to along with options used to control processing of the messages. Most of the options control if the message should be ignored due to its timestamp. See the [Date Time Processing](Date-Time-processing.md) page for a detailed explanation of these.

#### unit_system:
used to set the unit system for messages that do not specify units. The default is `US`.

### The `[[[topic-name]]]` sections
Each topic to subscribe to has its own section that is the name of the topic to subscribe to.

### The `[[[[field-name]]]]` sections
Under each `[[[topic-name]]]` any fields that need configuring are designated via a `[[[[field-name]]]]` section. This information maybe in a `sensor-map`, `label-map`, etc. in other drivers or services. 

Some common configuration options for a field are:

#### name:
The WeeWX name.

#### ignore:
Set to `true` if the field should be ignored. The default is `false`.

#### conversion_type:
The conversion type (bool, float, or int) necessary for WeeWX compatibility.  The default is `float`.

#### contains_total:
Set to `true` if the incoming data is cumulative value (for example, rain total) and the WeeWX field expects an increment value.. The default is `false`.

## The `[[message_callback]]` section
This contains the information necessary to parse the MQTT message into a WeeWX name/value dictionary. Out of the box MQTTSubscribe supports JSON formatted messages, name=value format, or a topic for each individual data element. 
#### type:
Selects the parser to use. valid values are, `json`, `keyword`, or `individual`.

#### flatten_delimiter:
Only used when type is `json`. When the json is nested, the delimiter between the hierarchies. The default is `_`.
        
#### keyword_delimiter:
Only used when type is `keyword`. The delimiter between fieldname and value pairs. (field1=value1, field2=value2). The default is `=`.

#### keyword_separator:
Only used when type is `keyword`. The separator between fieldname and value pairs. (field1=value1, field2=value2). The default is `,`.

## Putting it all together
If the following is published to a topic of `first/topic`.
```
{
  "id": 1,
  "temp1": “26.7“
}
```

And the following to a topic of `second/topic`
```
{
  "outTemp": 80
  }
  ```
  
Then the configuration would look something like this.

```
[MQTTSubscribeService] or [MQTTSubscribeDriver]
    # The MQTT server.
    # Default is: localhost
    host = localhost

    # The port to connect to.
    # Default is: 1883
    port = 1883

    # Maximum period in seconds allowed between communications with the broker.
    # Default is: 60
    keepalive = 60

    # username for broker authentication.
    # Default is: None
    username = None

    # password for broker authentication.
    # Default is: None
    password = None

    # Configuration for the message callback.
    [[message_callback]]
        # The format of the MQTT payload.
        # Currently support: individual, json, keyword
        # Must be specified.
        type = json

    [[topics]
        # Units for MQTT payloads without unit value.
        # Valid values: US, METRIC, METRICWX
        # For more information see, http://weewx.com/docs/customizing.htm#units
        # Default is US
        unit_system = US

        # The first topic to subscribe to. 
        [[[first/topic - replace with the MQTT topic]]]
            # The incoming field name from MQTT.
            [[[[temp1]]]
                # The WeeWX name.
                # Default is the name from MQTT.
                name = extraTemp1

                # True if the incoming data should not be processed into WeeWX.
                # Valid values: True, False
                # Default is False
                ignore = False

                # True if the incoming data is cumulative.
                # Valid values: True, False
                # Default is False
                contains_total = False

                # The conversion type necessary for WeeWX compatibility
                # Valid values: bool, float, int, none
                # Default is float
                conversion_type = float

                # The units of the incoming data.
                # Useful if this field's units differ from the topic's unit_system's units.
                # Valid values: see, http://www.weewx.com/docs/customizing.htm#units
                # Default is not set
                units = degree_C
                
        
            [[[[id]]]
                # True if the incoming data should not be processed into WeeWX.
                # Valid values: True, False
                # Default is False
                ignore = True

        # The second topic to subscribe to
        [[[second/topic - replace with the MQTT topic]]]
```