<!-- markdownlint-disable MD024 -->

# Simulating running WeeWX

Note, this function was intoduced in MQTTSubscribe version 3.0.

This runs MQTTSubscribe in an environment that is very close to running MQTTSubscribe with WeeWX.
This serves the following purposes.

1. The MQTTSubscribe configuration can be tested prior to updating the configuration (weewx.conf) being used by WeeWX.
2. The MQTTSubscribe configuration can be debugged without having to update the configuration (weewx.conf) being used by WeeWX.

If WeeWX was installed using pip, the following is how MQTTSubscribe would be run in simulation mode.

1. Activate the environment

    ```
    source ~/weewx-venv/bin/activate
    ```

2. Set the file locations

    Adjust these as necessary.

    ```
    BIN_DIR=~/weewx-data/bin
    CONFIG_FILE=~/weewx-data/weewx.conf
    USER_DIR=~/weewx-data/bin/user
    USERBIN_DIR=~/weewx-data/bin
    ```

3. Invoke MQTTSubscribe

    a. As a driver

        ```
        PYTHONPATH=$BIN_DIR python3 $USER_DIR/MQTTSubscribe.py simulate driver --help
        ```
    b. As a service

        ```
        PYTHONPATH=$BIN_DIR python3 $USER_DIR/MQTTSubscribe.py simulate driver --help
        ```

If WeeWX was installed using the package method, the following is how MQTTSubscribe would be run in simulation mode.

1. Set the file locations

    Adjust these as necessary.

    ```
    BIN_DIR=/usr/share/weewx
    CONFIG_FILE=/etc/weewx/weewx.conf
    USER_DIR=/etc/weewx/bin/user
    USERBIN_DIR=/etc/weewx/bin
    ```

2. Invoke MQTTSubscribe

    a. As a driver

        ```
        PYTHONPATH=$BIN_DIR python3 $USER_DIR/MQTTSubscribe.py configure driver --help
        ```

        ```
        PYTHONPATH=$BIN_DIR:$USERBIN_DIR python3 $USER_DIR/MQTTSubscribe.py simulate driver --conf mqttsubscribe.template.conf
        ```

    b. As a service

        ```
        PYTHONPATH=$BIN_DIR python3 $USER_DIR/MQTTSubscribe.py configure service --help
        ```

## Driver Simulation

This simulates running MQTTSubscribe as a WeeWX driver.

### Common options

The following options are valid with either `--binding=loop` or `--binding=archive`.

#### --binding

Type of binding. Valid values are `loop` or `archive`.
The default value is `loop`.

#### --conf

The MQTTSubscribe configuration to use. This file must contain a `MQTTSubscribeDriver` section.
All other sections are not necessary and are ignored.
This is a required option.

#### -records

The number of loop packets to emit.
The default value is `10`.

#### --verbose

By default when running in simulation mode, the default logging level is INFO (debug=0) in the WeeWX configuration).
Adding the option, `--verbose`, increases the logging level to DEBUG (debug=1) in the WeeWX configuration).

#### --console

In addition to logging to the sytem log location, log messages are written to the console.

#### --log-file

In addition to logging to the system log location, log messages are written to the specified file.

### Binding to loop packets

When the binding is `loop` the MQTTSubscribe simulator continuously calls MQTTSubscribeDriver's genLoopPackets.
The generated packet is then displayed in the console and written to the log.
The number of records to generate is controlled by the `--records` option.

### Binding to archive records

**Note, this is an experimental option and may be removed in the future.**

When the binding is `archive` the MQTTSubscribe simulator calls MQTTSubscribeDriver's genArchiveRecords method.
The generated record is then displayed in the console and written to the log.
The frequency of the call to genArchiveRecords is controlled by the `--archive-interval` and `--archive-delay` options.
The number of records to generate is controlled by the `--records` option.

#### Options specific to `--binding=archive`

##### `--archive-interval

The interval on which the genArchiveRecrods method will be called.
For more information [see](https://weewx.com/docs/5.0/reference/weewx-options/stdarchive/?h=archive_in#archive_interval) in the WeeWX customization guide.
The default value is `300`,  WeeWX's default value.

##### `--archive-delay`

How long to wait after the `archive interval` has been reached.
For more information [see](https://weewx.com/docs/5.0/reference/weewx-options/stdarchive/?h=archive_in#archive_delay) in the WeeWX customization guide.
The default value is `15`, WeeWX's default value.

## Service Simulation

This simulates running MQTTSubscribe as WeeWX service.

### Common options

The following options are valid with either `--binding=loop` or `--binding=archive`.

#### --binding

Type of binding. Valid values are `loop` or `archive`.
The default value is `loop`.

#### --conf

The MQTTSubscribe configuration to use. This file must contain a `MQTTSubscribeDriver` section.
All other sections are not necessary and are ignored.
This is a required option.

#### --units

This is the unit value in the record or packet that MQTTSubcribe is augmenting with data from MQTT.
Valid values are `US`, `METRIC`, or `METRICWX`.

#### --frequency

The frequency that a new record or packet is received by MQTTSubscribeService.
The default value is `10`.

#### -records

The number of loop packets to emit.
The default value is `10`.

#### --verbose

By default when running in simulation mode, the default logging level is INFO (debug=0) in the WeeWX configuration).
Adding the option, `--verbose`, increases the logging level to DEBUG (debug=1) in the WeeWX configuration).

#### --console

In addition to logging to the sytem log location, log messages are written to the console.

#### --log-file

In addition to logging to the system log location, log messages are written to the specified file.

### Binding to loop packets

When the binding is `loop` the MQTTSubscribe simulator dispatches a new `NEW_LOOP_PACKET` event.
This event contains a packet that has only the fields required by WeeWX, `dateTime` and `usUnits`.
The rate that this event is dispatched is controlled by the `--frequency` option.
MQTTSubscribeService receives the event and augments the packet with any MQTT data it has received.
The augmented packet is displayed in the console and written to the log.
The number of packet to augment is controlled by the `--records` option.

### Binding to archive records

When the binding is `archive` the MQTTSubscribe simulator dispatches a new `NEW_ARCHIVE_RECORD` event.
This event contains a record that has only the fields required by WeeWX, `dateTime` and `usUnits`.
The rate that this event is dispatched is controlled by the `--frequency` option.
MQTTSubscribeService receives the event and augments the record with any MQTT data it has received.
The augmented record is displayed in the console and written to the log.
The number of records to augment is controlled by the `--records` option.

<!-- markdownlint-enable MD024 -->
