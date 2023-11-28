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

### WeeWX Version 5.x Package Install

1. Set download directory.

    ```
    DOWNLOAD_DIR=/tmp
    ```

2. Download MQTTSubscribe

    ```bash
    wget -P $DOWNLOAD_DIR https://github.com/bellrichm/WeeWX-MQTTSubscribe/archive/vX.Y.Z.tar.gz
    ```

    All of the releases can be found [here](https://github.com/bellrichm/WeeWX-MQTTSubscribe/releases) and this is the [latest](https://github.com/bellrichm/WeeWX-MQTTSubscribe/releases/latest).

3. Install and Configure MQTTSubscribe
    * As a driver

        ```
        weectl extension install $DOWNLOAD_DIR/vX.Y.Z.tar.gz
        weectl station reconfig
        ```

        **Note:** By default when installing, the service is installed and configured, but not enabled.
        To not install and configure the service (only install the file(s)),
        set the environment variable MQTTSubscribe_install_type to DRIVER. For example,

        ```
        MQTTSubscribe_install_type=DRIVER weectl extension install $DOWNLOAD_DIR/vX.Y.Z.tar.gz
        ```

        And then configure the driver.

        ```
        weectl station reconfig
        ```

    * As a service

        ```
        weectl extension install $DOWNLOAD_DIR/vX.Y.Z.tar.gz
        ```

        **Note:** By default when installing, the service is installed and configured, but not enabled.
        To enable, set the environment variable MQTTSubscribe_install_type to SERVICE. For example,

        ```
        MQTTSubscribe_install_type=SERVICE weectl extension install $DOWNLOAD_DIR/vX.Y.Z.tar.gz
        ```

        In either case, **edit the [MQTTSubscribeDriver] or [MQTTSubscribeService] stanza as required**.
        At the very least the [\[topics\]] stanza must be configured to the topics to subscribe to.
        Other settings such as host and port may need to be changed.
        See, [configuring MQTTSubscribe](https://github.com/bellrichm/WeeWX-MQTTSubscribe/wiki/Configuring).

4. Restart WeeWX

    ```
    sudo /etc/init.d/weewx restart
    ```

    or

    ```
    sudo systemctl restart weewx
    ```

### WeeWX Version 5.x pip Install

1. Set download directory and WeeWX bin directory.

    ```
    DOWNLOAD_DIR=/tmp
    ```

2. Download MQTTSubscribe

    ```bash
    wget -P $DOWNLOAD_DIR https://github.com/bellrichm/WeeWX-MQTTSubscribe/archive/vX.Y.Z.tar.gz
    ```

    All of the releases can be found [here](https://github.com/bellrichm/WeeWX-MQTTSubscribe/releases) and this is the [latest](https://github.com/bellrichm/WeeWX-MQTTSubscribe/releases/latest).

3. Activate the WeeWX virtual environment

    ```
    source ~/weewx-venv/bin/activate
    ```

4. Install and Configure MQTTSubscribe
    * As a driver

        ```
        weectl extension install $DOWNLOAD_DIR/vX.Y.Z.tar.gz
        weectl station reconfig
        ```

        **Note:** By default when installing, the service is installed and configured, but not enabled.
        To not install and configure the service (only install the file(s)),
        set the environment variable MQTTSubscribe_install_type to DRIVER. For example,

        ```
        MQTTSubscribe_install_type=DRIVER weectl extension install $DOWNLOAD_DIR/vX.Y.Z.tar.gz
        ```

        And then configure the driver.

        ```
        weectl station reconfig
        ```

    * As a service

        ```
        weectl extension install $DOWNLOAD_DIR/vX.Y.Z.tar.gz
        ```

        **Note:** By default when installing, the service is installed and configured, but not enabled.
        To enable, set the environment variable MQTTSubscribe_install_type to SERVICE. For example,

        ```
        MQTTSubscribe_install_type=SERVICE weectl extension install $DOWNLOAD_DIR/vX.Y.Z.tar.gz
        ```

        In either case, **edit the [MQTTSubscribeDriver] or [MQTTSubscribeService] stanza as required**.
        At the very least the [\[topics\]] stanza must be configured to the topics to subscribe to.
        Other settings such as host and port may need to be changed.
        See, [configuring MQTTSubscribe](https://github.com/bellrichm/WeeWX-MQTTSubscribe/wiki/Configuring).

5. Restart WeeWX

    ```
    sudo /etc/init.d/weewx restart
    ```

    or

    ```
    sudo systemctl restart weewx
    ```

## Installing with WeeWX Version 4.x

**Note:**, without workarounds WeeWX 4.x does not support python 4.12 and higher.
See this [discussion](https://groups.google.com/g/weewx-user/c/PLYefyx2Pnw) for additional information.

**Note:**, in 4.6.1 WeeWX fixed [737](https://github.com/weewx/weewx/issues/737).
This resulted in different test results and therefore technically MQTTSubscribe only supports WeeWX 4.6.1+.

### WeeWX Version 4.x Package Install

1. Set download directory.

    ```
    DOWNLOAD_DIR=/tmp
    ```

2. Download MQTTSubscribe

    ```bash
    wget -P $DOWNLOAD_DIR https://github.com/bellrichm/WeeWX-MQTTSubscribe/archive/vX.Y.Z.tar.gz
    ```

    All of the releases can be found [here](https://github.com/bellrichm/WeeWX-MQTTSubscribe/releases) and this is the [latest](https://github.com/bellrichm/WeeWX-MQTTSubscribe/releases/latest).

3. Install and Configure MQTTSubscribe
    * As a driver

        ```
        sudo wee_extension --install=$DOWNLOAD_DIR/vX.Y.Z.tar.gz
        sudo wee_config --reconfig
        ```

        **Note:** By default when installing, the service is installed and configured, but not enabled.
        To not install and configure the service (only install the file(s)),
        set the environment variable MQTTSubscribe_install_type to DRIVER. For example,

        ```
        MQTTSubscribe_install_type=DRIVER wee_extension --install=$DOWNLOAD_DIR/vX.Y.Z.tar.gz
        ```

        And then configure the driver.

        ```
        wee_config --reconfig
        ```

    * As a service

        ```
        wee_extension --install=$DOWNLOAD_DIR/vX.Y.Z.tar.gz
        ```

        **Note:** By default when installing, the service is installed and configured, but not enabled.
        To enable, set the environment variable MQTTSubscribe_install_type to SERVICE. For example,

        ```
        MQTTSubscribe_install_type=SERVICE wee_extension --install=$DOWNLOAD_DIR/vX.Y.Z.tar.gz
        ```

        In either case, **edit the [MQTTSubscribeDriver] or [MQTTSubscribeService] stanza as required**.
        At the very least the [\[topics\]] stanza must be configured to the topics to subscribe to.
        Other settings such as host and port may need to be changed.
        See, [configuring MQTTSubscribe](https://github.com/bellrichm/WeeWX-MQTTSubscribe/wiki/Configuring).

4. Restart WeeWX

    ```
    sudo /etc/init.d/weewx restart
    ```

    or

    ```
    sudo sudo service restart weewx
    ```

    or

    ```
    sudo systemctl restart weewx
    ```

### WeeWX Version 4.x setup.py Install

1. Set download directory and WeeWX bin directory.

    ```
    DOWNLOAD_DIR=/tmp
    BIN_DIR=/home/weewx/bin
    ```

2. Download MQTTSubscribe

    ```bash
    wget -P $DOWNLOAD_DIR https://github.com/bellrichm/WeeWX-MQTTSubscribe/archive/vX.Y.Z.tar.gz
    ```

    All of the releases can be found [here](https://github.com/bellrichm/WeeWX-MQTTSubscribe/releases) and this is the [latest](https://github.com/bellrichm/WeeWX-MQTTSubscribe/releases/latest).

3. Install and Configure MQTTSubscribe
    * As a driver

        ```
        $BIN_DIR/wee_extension --install=$DOWNLOAD_DIR/vX.Y.Z.tar.gz
        $BIN_DIR/wee_config --reconfig
        ```

        **Note:** By default when installing, the service is installed and configured, but not enabled.
        To not install and configure the service (only install the file(s)),
        set the environment variable MQTTSubscribe_install_type to DRIVER. For example,

        ```
        MQTTSubscribe_install_type=DRIVER $BIN_DIR/wee_extension --install=$DOWNLOAD_DIR/vX.Y.Z.tar.gz
        ```

        And then configure the driver.

        ```
        $BIN_DIR/wee_config --reconfig
        ```

    * As a service

        ```
        $BIN_DIR/wee_extension --install=$DOWNLOAD_DIR/vX.Y.Z.tar.gz
        ```

        **Note:** By default when installing, the service is installed and configured, but not enabled.
        To enable, set the environment variable MQTTSubscribe_install_type to SERVICE. For example,

        ```
        MQTTSubscribe_install_type=SERVICE $BIN_DIR/wee_extension --install=$DOWNLOAD_DIR/vX.Y.Z.tar.gz
        ```

        In either case, **edit the [MQTTSubscribeDriver] or [MQTTSubscribeService] stanza as required**.
        At the very least the [\[topics\]] stanza must be configured to the topics to subscribe to.
        Other settings such as host and port may need to be changed.
        See, [configuring MQTTSubscribe](https://github.com/bellrichm/WeeWX-MQTTSubscribe/wiki/Configuring).

4. Restart WeeWX

    ```
    sudo /etc/init.d/weewx restart
    ```

    or

    ```
    sudo sudo service restart weewx
    ```

    or

    ```
    sudo systemctl restart weewx
    ```
