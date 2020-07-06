To do - add the less common configuration options.

## The `[MQTTSubscribeDriver]/[MQTTSubscribeSection]` section
This configures the MQTT connection and any necessary WeeWX options.

log:
Set to ‘true’ to turn on MQTT logging. The default is ‘false’.

clientid:
The client id to use when connecting. When running as a service, the default is MQTTSubscribeService-xxxx. When running as a driver, the default is MQTTSubscribeDriver-xxxx. Where xxxx is a random number between 1000 and 9999.

enable:
Set to ‘false’ to disable the service’. This is only used by the service. The default is ‘true’.

binding:
Whether to bind to the ‘loop’ or the ‘archive’. This is only By the service. The default is ‘loop’.

wait_before_retry:
When the MQTT queue becomes empty, how long in seconds before checking it. This is only used by the driver. The default is 2.

## The `[[topics]]` section
This has the the MQTT topics that are to be subscribed to along with options used to control processing of the
        
qos:

use_topic_as_fieldname:

datetime_format:

offset_format:
       
use_server_datetime:
        
max_queue:

For each `[[[topic]]]`:

msg_id_field:
Specifies a field name In the MQTT message whose value is appended to every field name in the message. This enables same formatted messages to map to different WeeWX fields. The default is ‘None’. This option is only used with json payloads.

For each `[[[[Fieldname]]]`:
               
ignore_msg_id_field:
When True, the value in the field specified in msg_id_field is not appended to the fieldname in the mqtt message. The default is ‘false’.

units:
The units for this field. This is useful if this field's units differ from the topic's unit_system's units. For valid values see, http://www.weewx.com/docs/customizing.htm#units The default is not set.

expires_after:
Controls the ‘archive record cache’. The ‘archive record cache’ caches values that may not be published in every archive interval. This specifies in seconds how long the cache is valid. A value of 0 means the cache is always expired. This is useful if the missing field should have a value of ‘None’ instead of the previous value’. Setting ‘expires_after’ to ‘None’ means the cache never expires. The default is not set.