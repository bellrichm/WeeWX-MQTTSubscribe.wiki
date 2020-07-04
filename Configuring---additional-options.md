To do - add the less common configuration options.

## The `[MQTTSubscribeDriver]/[MQTTSubscribeSection]` section
This configures the MQTT connection and any necessary WeeWX options.

log:

clientid:

enable:

binding:

wait_before_retry:

archive_topic:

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