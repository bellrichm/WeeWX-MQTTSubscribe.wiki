# Configure MQTTSubscribe

Note, this function was intoduced in MQTTSubscribe version 3.0.

ToDo

If WeeWX was installed using pip, the following is how MQTTSubscribe would be run to perform configuration functions.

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
        python3 $USER_DIR/MQTTSubscribe.py configure driver --help 
        ```
    b. As a service

        ```
        python3 $USER_DIR/MQTTSubscribe.py configure service --help
        ```

If WeeWX was installed using the package method, the following is how MQTTSubscribe would be run to perform configuration functions.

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

    b. As a service

        ```
        PYTHONPATH=$BIN_DIR python3 $USER_DIR/MQTTSubscribe.py configure service --help
        ```

## Create an example/template MQTTSubscribe configuration

### --create-example

## Configuring MQTTSubscribe

### --conf

The MQTTSubscribe configuration to use. This file must contain a `MQTTSubscribeDriver` section.
All other sections are not necessary and are ignored.
This is a required option.

### --validate VALIDATE

Validate the configuration file.
  
### --export EXPORT

Export the existing configuration.

### --replace-with REPLACE_WITH

The configuration that will replace the existing configuration.

### --update-from UPDATE_FROM
  
The configuration that will update (and add to) the existing configuration.
  
### --add-from ADD_FROM

The configuration that will and add to (but not update existing settings) the existing configuration.
  
### --print-configspec PRINT_CONFIGSPEC

Write the configspec to a file.

### --no-backup

When updating the WeeWX configuration (--conf), do not back it up.
  
### --output OUTPUT

Instead of updating the WeeWX configuration (--conf), write it to this file

### --enable ENABLE

Enable/Disable the service.
coming soon
