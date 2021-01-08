# Manual installation instructions

1. Download MQTTSubscribe

    ```
    wget -P $DOWNLOAD_ROOT https://github.com/bellrichm/WeeWX-MQTTSubscribe/archive/v.X.Y.Z.tar.gz
    ```

2. Unpack MQTTSubscribe

    ```
    tar xvfz v.X.Y.Z.tar.gz
    ```

3. Copy the file

    ```
    cp $DOWNLOAD_ROOT/v.X.Y.X/bin/user/MQTTSubscribe.py $BIN_ROOT/user
    ```

4. Configure
    * As a driver

        ```
        $BIN_ROOT/wee_config --reconfig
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

        See, [configuring MQTTSubscribe](https://github.com/bellrichm/WeeWX-MQTTSubscribe/wiki/Configuring)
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
