<details>
<summary>Why does support for WeeWX 4.x start at WeeWX 4.6.1 and not 4.6.0 (or even 4.0.0)?</summary>
At 4.6.1 WeeWX fixed [737](https://github.com/weewx/weewx/issues/737).
In prior versions if there was no data a 0 was returned. 
Now None is returned.

This resulted MQTTSubscribe having different test results for WeeWX 4.6.1 and later.
To keep things simple, the MQTTSubscribe tests were updated to work against 4.6.1 and later.
Since MQTTSubscribe is not tested against earlier versions, these are not supported.
But, if one is OK with the results WeeWX versions earlier than 4.6.1 returns, MQTTSubscribe *should* work. 

</details>

<details>
<summary>Why does support for WeeWX 5.x start at WeeWX 5.0.1?</summary>

https://groups.google.com/g/weewx-user/c/GR8Tmi8ud9g/m/ev6q2qOEAwAJ

</details>