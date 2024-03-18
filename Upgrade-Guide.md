# Upgrade Guide

When a version upgrade requires specific steps, it will be documented below.

## Upgrading to v3+ from v2

The release can be found [here](https://github.com/bellrichm/WeeWX-MQTTSubscribe/releases/tag/v3.0.0)

### Breaking Changes

Python 3.7 or higher is now required. Active support ended June 2020 and security updates stopped in June 2023.

WeeWX 4 or higher is required. Support for Python 3 was introduced in WeeWX 4 in April 2020.

MQTTSubscribe now validates the MQTTSubscribe configuration on startup and the default behavior is to stop on any errors. 
Ideally this would have been in release 1.
If false errors are reported, or if for some reason one to run MQTTSubscribe anyway, setting [stop_on_validation_errors=false](https://github.com/bellrichm/WeeWX-MQTTSubscribe/wiki/Common-Options#stop_on_validation_errors--true) will only log the errors.

### Upgrade Steps

While one could use [weectl](http://www.weewx.com/docs/5.0/utilities/weectl-extension/) (or even just copy the new MQTTSubscribe.py), it is recommended that these [steps](https://github.com/bellrichm/WeeWX-MQTTSubscribe?tab=readme-ov-file#updating-mqttsubscribe) be followed.
Following the steps include running MQTTSubscribe in [configuration mode](https://github.com/bellrichm/WeeWX-MQTTSubscribe/wiki/Configurator-Mode) to [validate](https://github.com/bellrichm/WeeWX-MQTTSubscribe/wiki/Configurator-Mode#--validate) the configuration prior to restarting WeeWX.
If any errors are found, they can be corrected or [stop_on_validation_errors](https://github.com/bellrichm/WeeWX-MQTTSubscribe/wiki/Common-Options#stop_on_validation_errors--true) can be set to `false`.


