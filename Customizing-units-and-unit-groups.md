
http://www.weewx.com/docs/customizing.htm#Creating_a_new_unit_group

```

[MQTTSubscribeDriver or MQTTSubscribeService]
    [[weewx]]
        [[[observations]]]
            # Specify group. (Step 1)
            force = group_force

        [[[units]]]
            [[[[pound]]]]
                # Specify what unit is used to measure force in the three standard unit systems used by weewx. (Step 2)
                unit_system = us
                group = group_force

                # Specify format to use. (Step 3)
                format = '%.1f'
                # Specify label to use. (Step 3)
                label = pound
                # Specify how to convert. (Step 4)
                [[[[[conversion]]]]]
                    cubic_meter_per_second = lambda x : x / 35.3147
            [[[[newton]]]]
                # Specify what unit is used to measure force in the three standard unit systems used by weewx. (Step 2)
                unit_system = metric, metricwx
                group = group_force

                # Specify format to use. (Step 3)
                format = %.1f
                # Specify label to use. (Step 3)
                label = newton
                [[[[[conversion]]]]]
                    # Specify how to convert. (Step 4)
                    pound = lambda x : x * 4.44822
```