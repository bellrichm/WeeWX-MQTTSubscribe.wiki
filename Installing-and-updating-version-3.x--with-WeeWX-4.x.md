# Installing version 3.x withh WeeWX version 4.x

**Note:**, without workarounds WeeWX 4.x does not support python 4.12 and higher.
See this [discussion](https://groups.google.com/g/weewx-user/c/PLYefyx2Pnw) for additional information.

**Note:**, in 4.6.1 WeeWX fixed [737](https://github.com/weewx/weewx/issues/737).
This resulted in different test results and therefore technically MQTTSubscribe only supports WeeWX 4.6.1+.

## Prerequisites

* Python 3.7 or higher
* [Paho MQTT Python client](https://pypi.org/project/paho-mqtt/)

## WeeWX Version 4.x Package Install

### Install MQTTSubscribe

1. Set the file locations

    Adjust these as necessary.

    ```
    BIN_DIR=/usr/share/weewx
    CONFIG_FILE=/etc/weewx/weewx.conf
    DOWNLOAD_DIR =/tmp
    USER_DIR=/usr/share/weewx/user
    USERBIN_DIR=/usr/share/weewx
    ```

2. Download MQTTSubscribe

    ```bash
    wget -P $DOWNLOAD_DIR https://github.com/bellrichm/WeeWX-MQTTSubscribe/archive/vX.Y.Z.tar.gz
    ```

    All of the releases can be found [here](https://github.com/bellrichm/WeeWX-MQTTSubscribe/releases) and this is the [latest](https://github.com/bellrichm/WeeWX-MQTTSubscribe/releases/latest).

3. Install MQTTSubscribe

        ```
        $BIN_DIR/wee_extension --install=$DOWNLOAD_DIR/vX.Y.Z.tar.gz
        ```

### Configure MQTTSubscribe

Note, MQTTSubscribeDriver can also be configured and weewx.conf updated interactively via
[wee_config](http://www.weewx.com/docs/4.10/utilities.htm#wee_config_utility). This method has the following disadvantages:

* The options that can be configured are limited.
* The configuration options can not be validated and tested before restarting WeeWX.

1. Create an example `mqttsubscribe.template.conf`

    ```
    python3 $USER_DIR/MQTTSubscribe.py configure --create-example mqttsubscribe.template.conf
    ```

2. Edit the `mqttsubscribe.template.conf` file

    For example,

    ```
    nano mqttsubscribe.template.conf
    ```

3. Validate and test the `mqttsubscribe.template.conf` file

    If running as a driver,

    ```
    python3 $USER_DIR/MQTTSubscribe.py configure driver --validate mqttsubscribe.template.conf
    ```

    ```
    PYTHONPATH=$BIN_DIR python3 $USER_DIR/MQTTSubscribe.py simulate driver --conf mqttsubscribe.template.conf
    ```

    If running as a service,

    ```
    python3 $USER_DIR/MQTTSubscribe.py configure service --validate mqttsubscribe.template.conf
    ```

    ```
    PYTHONPATH=$BIN_DIR python3 $USER_DIR/MQTTSubscribe.py simulate service --conf mqttsubscribe.template.conf
    ```

  Additional information on running MQTTSubscribe in configuration mode can be found at this [wiki page](https://github.com/bellrichm/WeeWX-MQTTSubscribe/wiki/MQTTSubscribe-Configurator-Mode).
  
  Additional information on running MQTTSubscribe in simulation mode can be found at this [wiki page](https://github.com/bellrichm/WeeWX-MQTTSubscribe/wiki/MQTTSubscribe-Simulator-mode).

### Set driver to MQTTSubcribe

If running as a driver,

```
wee_config reconfigure --driver=user.MQTTSubscribe --no-prompt
```

### Update WeeWX with MQTTSubscribe's configuration

1. Update weewx.conf

    If running as a driver,

    ```
    python3 $USER_DIR/MQTTSubscribe.py configure driver --replace-with mqttsubscribe.template.conf --conf $CONFIG_FILE
    ```

    If running as a service,

    ```
    python3 $USER_DIR/MQTTSubscribe.py configure service --replace-with mqttsubscribe.template.conf --conf $CONFIG_FILE

    ```

## WeeWX Version 4.x setup.py Install

### Install MQTTSubscribe

1. Set the file locations

    Adjust these as necessary.

    ```
    BIN_DIR=/home/weewx/bin
    CONFIG_FILE=/home/weewx/weewx.conf
    DOWNLOAD_DIR = /tmp
    USER_DIR=/home/weewx/bin/user
    USERBIN_DIR=/home/weewx/bin
    ```

2. Download MQTTSubscribe

    ```bash
    wget -P $DOWNLOAD_DIR https://github.com/bellrichm/WeeWX-MQTTSubscribe/archive/vX.Y.Z.tar.gz
    ```

    All of the releases can be found [here](https://github.com/bellrichm/WeeWX-MQTTSubscribe/releases) and this is the [latest](https://github.com/bellrichm/WeeWX-MQTTSubscribe/releases/latest).

3. Install MQTTSubscribe

        ```
        $BIN_DIR/wee_extension --install=$DOWNLOAD_DIR/vX.Y.Z.tar.gz
        ```

### Configure MQTTSubscribe

Note, MQTTSubscribeDriver can also be configured and weewx.conf updated interactively via
[wee_config](http://www.weewx.com/docs/4.10/utilities.htm#wee_config_utility). This method has the following disadvantages:

* The options that can be configured are limited.
* The configuration options can not be validated and tested before restarting WeeWX.

1. Create an example `mqttsubscribe.template.conf`

    ```
    python3 $USER_DIR/MQTTSubscribe.py configure --create-example mqttsubscribe.template.conf
    ```

2. Edit the `mqttsubscribe.template.conf` file

    For example,

    ```
    nano mqttsubscribe.template.conf
    ```

3. Validate and test the `mqttsubscribe.template.conf` file

    If running as a driver,

    ```
    python3 $USER_DIR/MQTTSubscribe.py configure driver --validate mqttsubscribe.template.conf
    ```

    ```
    PYTHONPATH=$BIN_DIR python3 $USER_DIR/MQTTSubscribe.py simulate driver --conf mqttsubscribe.template.conf
    ```

    If running as a service,

    ```
    python3 $USER_DIR/MQTTSubscribe.py configure service --validate mqttsubscribe.template.conf
    ```

    ```
    PYTHONPATH=$BIN_DIR python3 $USER_DIR/MQTTSubscribe.py simulate service --conf mqttsubscribe.template.conf
    ```

  Additional information on running MQTTSubscribe in configuration mode can be found at this [wiki page](https://github.com/bellrichm/WeeWX-MQTTSubscribe/wiki/MQTTSubscribe-Configurator-Mode).
  
  Additional information on running MQTTSubscribe in simulation mode can be found at this [wiki page](https://github.com/bellrichm/WeeWX-MQTTSubscribe/wiki/MQTTSubscribe-Simulator-mode).

### Set driver to MQTTSubcribe

If running as a driver,

```
wee_config reconfigure --driver=user.MQTTSubscribe --no-prompt
```

### Update WeeWX with MQTTSubscribe's configuration

1. Update weewx.conf

    If running as a driver,

    ```
    python3 $USER_DIR/MQTTSubscribe.py configure driver --replace-with mqttsubscribe.template.conf --conf $CONFIG_FILE
    ```

    If running as a service,

    ```
    python3 $USER_DIR/MQTTSubscribe.py configure service --replace-with mqttsubscribe.template.conf --conf $CONFIG_FILE

    ```
