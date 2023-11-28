# Installing and Updating Version 2.X and Earlier

**Note:** It is rare that MQTTSubscribe should be configured to run as both a `service` and `driver`.
If you are augmenting an existing driver's data, run MQTTSubscribe as a `service`. Otherwise, run it as a `driver`.

Because there are multiple methods to install [WeeWX V5](https://weewx.com/docs/5.0/usersguide/installing/) and
[WeeWX V4](http://weewx.com/docs/4.10/usersguide.htm#installing), location of files can vary.
For [WeeWX V5 see](https://weewx.com/docs/5.0/usersguide/where/) and
for [WeeWX V4 see](http://weewx.com/docs/4.10/usersguide.htm#Where_to_find_things) for the definitive information.
The following symbolic names are used to define the various locations:

* *BIN_DIR*       - The directory containing the WeeWX executables.
* *$CONFIG_DIR*   - The directory where the configuration (typically, weewx.conf) is located.
* *$DOWNLOAD_DIR* - The directory containing the downloaded *MQTTSubscribe* extension.
* *EXTENSION_DIR* - The directory containing the WeeWX extension, MQTTSubscribe.

The notation vX.Y.Z designates the version of MQTTSubscribe being installed.

Prior to making any updates/changes, always make a backup.

## Prerequisites

* Python 3.7 or higher
* [Paho MQTT Python client](https://pypi.org/project/paho-mqtt/)

## Installing with WeeWX Version 5.x

## Installing with WeeWX Version 4.x

**Note:**, without workarounds WeeWX 4.x does not support python 4.12 and higher.
See this [discussion](https://groups.google.com/g/weewx-user/c/PLYefyx2Pnw) for additional information.

**Note:**, in 4.6.1 WeeWX fixed [737](https://github.com/weewx/weewx/issues/737).
This resulted in different test results and therefore technically MQTTSubscribe only supports WeeWX 4.6.1+.
