



Here are the options removed and the replacements.
| Option prior to 2.0.0 | Option in 2.0.0 |
| --------------------- | --------------- |
|`[MQTTSubscribeDriver]` or `[MQTTSubscribeService]`<br>&nbsp;&nbsp;`topic = topic-name`|`[[topics]]`<br>&nbsp;&nbsp;`[[[topic-name]]]`|
|||
|`[MQTTSubscribeDriver]` or `[MQTTSubscribeService]`<br>&nbsp;&nbsp;`overlap = `|`[[topics]]`<br>&nbsp;&nbsp;`adjust_start_time =` and/or `adjust_end_time =`|
|||
|`[MQTTSubscribeDriver]` or `[MQTTSubscribeService]`<br>&nbsp;&nbsp;`[[archive_field_cache]]`|`[[topics]]`<br>&nbsp;&nbsp;`[[[topic name]]]`<br>&nbsp;&nbsp;&nbsp;&nbsp;`[[[[field name]]]]`<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`expires_after = `|
|||
|`[MQTTSubscribeDriver]` or`[MQTTSubscribeService]`<br>&nbsp;&nbsp;`[[message_callback]]`<br>&nbsp;&nbsp;&nbsp;&nbsp;`full_topic_fieldname =`|`[[topics]]`<br>&nbsp;&nbsp;`[[[topic name]]]`<br>&nbsp;&nbsp;&nbsp;&nbsp;`[[[[field name]]]]`|
|||
|`[MQTTSubscribeDriver]` or `[MQTTSubscribeService]`<br>&nbsp;&nbsp;`[[message_callback]]`<br>&nbsp;&nbsp;&nbsp;&nbsp;`contains_total=`|`[[topics]]`<br>&nbsp;&nbsp;`[[[topic name]]]`<br>&nbsp;&nbsp;&nbsp;&nbsp;`[[[[field name]]]]`<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`contains_total = `|
|||
|`[MQTTSubscribeDriver]` or `[MQTTSubscribeService]`<br>&nbsp;&nbsp;`[[message_callback]]`<br>&nbsp;&nbsp;&nbsp;&nbsp;`[[[label_map]]]`|`[[topics]]`<br>&nbsp;&nbsp;`[[[topic name]]]`<br>&nbsp;&nbsp;&nbsp;&nbsp;`[[[[field name]]]]`<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`name = `|
|||
|`[MQTTSubscribeDriver]` or `[MQTTSubscribeService]`<br>&nbsp;&nbsp;`[[message_callback]]`<br>&nbsp;&nbsp;&nbsp;&nbsp;`[[[fields]]]`|`[[topics]]`<br>&nbsp;&nbsp;`[[[topic name]]]`<br>&nbsp;&nbsp;&nbsp;&nbsp;`[[[[field name]]]]`|
|||