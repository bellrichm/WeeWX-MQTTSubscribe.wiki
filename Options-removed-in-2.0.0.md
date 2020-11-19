



Here are the options removed and the replacements.
| Option prior to 2.0.0 | Option in 2.0.0 |
| --------------------- | --------------- |
|`[MQTTSubscribeDriver]` or `[MQTTSubscribeService]`<br>&nbsp;&nbsp;`topic = topic-name`|`[[topics]]`<br>&nbsp;&nbsp;`[[[topic-name]]]`<br>For additional information [see](https://github.com/bellrichm/WeeWX-MQTTSubscribe/wiki/Configuring#the-topic-name-sections).|
|||
|`[MQTTSubscribeDriver]` or `[MQTTSubscribeService]`<br>&nbsp;&nbsp;`overlap = `|`[[topics]]`<br>&nbsp;&nbsp;`adjust_start_time = ` and/or `adjust_end_time = `<br>For additional information [see](https://github.com/bellrichm/WeeWX-MQTTSubscribe/wiki/Date-Time-processing).|
|||
|`[MQTTSubscribeDriver]` or `[MQTTSubscribeService]`<br>&nbsp;&nbsp;`[[archive_field_cache]]`<br>&nbsp;&nbsp;`[[[fields]]]`<br>&nbsp;&nbsp;&nbsp;&nbsp;`[[[[field-name]]]]`<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`expires_after = `|`[[topics]]`<br>&nbsp;&nbsp;`[[[topic-name]]]`<br>&nbsp;&nbsp;&nbsp;&nbsp;`[[[[field-name]]]]`<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`expires_after = `<br>For additional information [see](https://github.com/bellrichm/WeeWX-MQTTSubscribe/wiki/Configuring---additional-options#expires_after).|
|||
|`[MQTTSubscribeDriver]` or`[MQTTSubscribeService]`<br>&nbsp;&nbsp;`[[message_callback]]`<br>&nbsp;&nbsp;&nbsp;&nbsp;`full_topic_fieldname =`|`[[topics]]`<br>&nbsp;&nbsp;`[[[topic-name]]]`<br>&nbsp;&nbsp;&nbsp;&nbsp;`[[[[field-name]]]]`|
|||
|`[MQTTSubscribeDriver]` or `[MQTTSubscribeService]`<br>&nbsp;&nbsp;`[[message_callback]]`<br>&nbsp;&nbsp;&nbsp;&nbsp;`contains_total = field-name`|`[[topics]]`<br>&nbsp;&nbsp;`[[[topic-name]]]`<br>&nbsp;&nbsp;&nbsp;&nbsp;`[[[[field-name]]]]`<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`contains_total = True`<br>For additional information [see](https://github.com/bellrichm/WeeWX-MQTTSubscribe/wiki/Configuring#contains_total).|
|||
|`[MQTTSubscribeDriver]` or `[MQTTSubscribeService]`<br>&nbsp;&nbsp;`[[message_callback]]`<br>&nbsp;&nbsp;&nbsp;&nbsp;`[[[label_map]]]`<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`field-name = WeeWX-name`|`[[topics]]`<br>&nbsp;&nbsp;`[[[topic-name]]]`<br>&nbsp;&nbsp;&nbsp;&nbsp;`[[[[field-name]]]]`<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`name = WeeWX-name`<br>For additional information [see](https://github.com/bellrichm/WeeWX-MQTTSubscribe/wiki/Configuring#name).|
|||
|`[MQTTSubscribeDriver]` or `[MQTTSubscribeService]`<br>&nbsp;&nbsp;`[[message_callback]]`<br>&nbsp;&nbsp;&nbsp;&nbsp;`[[[fields]]]`<br>&nbsp;&nbsp;&nbsp;&nbsp;`[[[[field-name]]]]`|`[[topics]]`<br>&nbsp;&nbsp;`[[[topic-name]]]`<br>&nbsp;&nbsp;&nbsp;&nbsp;`[[[[field-name]]]]`<br>For additional information [see](https://github.com/bellrichm/WeeWX-MQTTSubscribe/wiki/Configuring#the-field-name-sections). |
|||