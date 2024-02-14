# Debugging

https://github.com/bellrichm/WeeWX-MQTTSubscribe/wiki/Simulator-mode

not impact running WeeWX install
specify log

initialize environment (need a different word)

python3 $USER_ROOT/MQTTSubscribe.py simulate $RUN_MODE --conf mqttsubscribe.template.conf --verbose --log-file=log.txt


## MQTTSubscribeDriver

```
Initialize MQTT
    connect
    subscribe
    start secondary thread

Secondary thread processing
   receive message, 
   transform data as necessary
   put data on a queue (each topic has its own queue)

primary thread
    For each queue
        take data off
        create loop packet
        yield packet to WeeWX
```
       
## MQTTSubscribeService

```
Initialize MQTT
    connect
    subscribe
    start secondary thread

Secondary thread processing
   receive message, 
   transform data as necessary
   put data on a queue (each topic has its own queue)
   
primary thread
    Called by WeeWX to augment loop packet
    For each queue
        take data off
        'accumulate' the data for a given observation into a single value (average, sum, first, last, etc)
        update the loop packet
```
        
        
        
The easiest is to verify the expected values are displayed in one of WeeWX skins.
If it is displaying incorrect data, there are multiple places where an error might have occurred.
Some of the most common are:

1. Data is not received from MQTT.
2. Incorrect transformation.
3. Incorrect skin configuration.

The following are some things that can be done to help narrow down where the problem is:

- Run WeeWX [directly from the command line](http://www.weewx.com/docs/usersguide.htm#Running_directly).
This allows one to see the values in the WeeWX loop packets and archive records.
If the values are correct, the problem is probably something in the WeeWX pipeline that runs after MQTTSubscribe.
If they are incorrect or missing, the problem is probably related to MQTTSubscribe.
- Query the WeeWX database. If the value is correct in the database, the problem is probably skin related.
- If all else fails, set `debug = 1`, restart WeeWX, capture the log from startup and ask for help.


o find the root cause, take one piece at a time.

start by running rtl_433 directly.  look a the values there and see if they match what you see on the hardware/reality.

then run weewx-sdr directly.  see what the values look like there.

then run weewxd directly, and check the values in the LOOP output.

finally, run weewxd directly and look at the values coming out of mqtt.