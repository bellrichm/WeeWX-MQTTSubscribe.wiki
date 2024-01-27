# Configure MQTTSubscribe

Note, this function was intoduced in MQTTSubscribe version 3.0.

The MQTTSubscribe `configure` mode provides functions to make it easier to configure MQTTSubscribe.
It also provides functions to validate and test the vonfiguration without having to update a running WeeWX instance.

## Environment setup

## Invocations

## Options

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

### --create-example CREATE_EXAMPLE

Create an example MQTTSubscribe vonfiguration.
The CREATE_EXAMPLE file can be used as a starting point for configuring MQTTSubscribe.

## Configuring MQTTSubscribe

### --conf CONFIG_FILE

The MQTTSubscribe configuration to use. This file must contain a `MQTTSubscribeDriver` or `MQTTSubscribeService` section.
All other sections are not necessary and are ignored.
This is a required option.

### --validate

Validate the configuration file, CONFIG_FILE.
  
### --export EXPORT

Export the `MQTTSubscribDriver` or `MQTTSubscribeService` of CONFIG_FILE to the file, EXPORT.

### --remove

Removes the `MQTTSubscribDriver` or `MQTTSubscribeService` from CONFIG_FILE.

### --replace-with REPLACE_WITH

The MQTTSubscribe configuration in the file REPLACE_WITH will be added to the configuration in CONFIG_FILE.
For example, if the configuration in CONFIG_FILE is

```
[[topic]]
    [[[field-1]]]
        name = rename-1a
    [[[field-2]]]
```

And the configuration in REPLACE_WITH is

```
[[topic]]
    [[[field-1]]]
        name = rename-1b
    [[[field-3]]]
```

The resulting configuration will be

```
[[topic]]
    [[[field-1]]]
        name = rename-1b
    [[[field-3]]]
```

### --update-from UPDATE_FROM
  
The MQTTSubscribe configuration in the file UPDATE_FROM will update and add to the configuration in CONFIG_FILE.
For example, if the configuration in CONFIG_FILE is

```
[[topic]]
    [[[field-1]]]
        name = rename-1a
    [[[field-2]]]
```

And the configuration in UPDATE_FROM is

```
[[topic]]
    [[[field-1]]]
        name = rename-1b
    [[[field-3]]]
```

The resulting configuration will be

```
[[topic]]
    [[[field-1]]]
        name = rename-1b
    [[[field-2]]]
    [[[field-3]]]
```
  
### --add-from ADD_FROM

The MQTTSubscribe configuration in the file ADD_FROM will be added to (but not update) the configuration in CONFIG_FILE.
For example, if the configuration in CONFIG_FILE is

```
[[topic]]
    [[[field-1]]]
        name = rename-1a
    [[[field-2]]]
```

And the configuration in ADD_FRON is

```
[[topic]]
    [[[field-1]]]
        name = rename-1b
    [[[field-3]]]
```

The resulting configuration will be

```
[[topic]]
    [[[field-1]]]
        name = rename-1a
    [[[field-2]]]
    [[[field-3]]]
```
  
### --print-configspec PRINT_CONFIGSPEC

Write the configspec to the file PRINT_CONFIGSPEC.
The configspec file is used to generate the example file and validate configuration.
This one way to see all the valid options in one place.

### --no-backup

When updating the WeeWX configuration, CONFIG_FILE, do not back it up.
  
### --output OUTPUT

Instead of updating the WeeWX configuration, CONFIG-FILE, write it to the file, OUTPUT.

### --enable ENABLE

Enable/Disable the service.
coming soon
