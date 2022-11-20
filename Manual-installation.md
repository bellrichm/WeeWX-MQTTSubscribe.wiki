# Manual Installation

## Installation notes

**Note:** It is rare that MQTTSubscribe should be configured to run as both a `service` and `driver`.
If you are augmenting an existing driver's data, run MQTTSubscribe as a `service`. Otherwise, run it as a `driver`.

Because there are [multiple methods to install WeeWX](http://weewx.com/docs/usersguide.htm#installation_methods), location of files can vary.
See [where to find things](http://weewx.com/docs/usersguide.htm#Where_to_find_things)
in the WeeWX [User's Guide](http://weewx.com/docs/usersguide.htm") for the definitive information.
The following symbolic names are used to define the various locations:

* *$DOWNLOAD_ROOT* - The directory containing the downloaded *MQTTSubscribe* extension.
* *$BIN_ROOT* - The directory where WeeWX executables are located.
* *$CONFIG_ROOT* - The directory where the configuration (typically, weewx.conf) is located.

The notation vX.Y.Z designates the version being installed.
X.Y.Z is the release.

Prior to making any updates/changes, always make a backup.

Prior to making any updates/changes, always make a backup.

## Preqrequisites

|WeeWX version   |Python version                               |
|----------------|---------------------------------------------|
|3.7.1 or greater|Python 2.7.x                                 |
|4.0.0 or greater|Python 2.7.x <br>or<br> Python 3.5 or greater|

See the [current MQTTSubscribe build/test matrix](https://ci.appveyor.com/project/bellrichm/weewx-mqttsubscribe)
for the current WeeWX and python versions being tested.

Install the Paho MQTT python client.

* For Debian based distributions (Ubuntu, Raspberry Pi OS, etc)

    For python 3: `sudo apt-get install python3-paho-mqtt`

    For python 2: `sudo apt-get install python-paho-mqtt`

* For other distributions or if the package install does not work

    For python 3: `pip3 install paho-mqtt`

    For python 2: `pip install paho-mqtt`

## Instructions

1. Download MQTTSubscribe

    ```
    wget -P $DOWNLOAD_ROOT https://github.com/bellrichm/WeeWX-MQTTSubscribe/archive/vX.Y.Z.tar.gz
    ```

    All of the releases can be found [here](https://github.com/bellrichm/WeeWX-MQTTSubscribe/releases) and this is the [latest](https://github.com/bellrichm/WeeWX-MQTTSubscribe/releases/latest).

2. Unpack MQTTSubscribe

    ```
    tar xvfz vX.Y.Z.tar.gz
    ```

3. Copy the file

    ```
    cp $DOWNLOAD_ROOT/vX.Y.X/bin/user/MQTTSubscribe.py $BIN_ROOT/user
    ```

4. Configure
    * As a driver

        ```
        wee_config --reconfig
        ```

    * As a service
        Configure as required and add the service to WeeWX.

        ```
        [MQTTSubscribeService]
            host = localhost
            payload_type = json
            [[topics]]
                [[[topic1]]]
                [[[topic2]]]
        [Engine]
            [[Services]]
                data_services = user.MQTTSubscribe.MQTTSubscribeService
         ```

    In either case, **edit the [MQTTSubscribeDriver] or [MQTTSubscribeService] stanza as required**.
    At the very least the [\[topics\]] stanza must be configured to the topics to subscribe to.
    Other settings such as host and port may need to be changed.
    See, [configuring MQTTSubscribe](https://github.com/bellrichm/WeeWX-MQTTSubscribe/wiki/Configuring).

    **Note:** For some WeeWX install types, the wee_config command will neeed its path prepended to it.

5. Restart WeeWX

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
