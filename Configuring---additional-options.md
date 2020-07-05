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

The first topic to subscribe to.
[[[first/topic]]]
         
msg_id_field:

The incoming field name from MQTT.
[[[[Fieldname]]]
               
ignore_msg_id_field:

units:

expires_after: