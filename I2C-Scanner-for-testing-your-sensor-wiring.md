You will find in the [sketches/](https://github.com/jfomhover/ArduSat-utils/tree/master/sketches) directory a sketch called [I2CScanner_AS](https://github.com/jfomhover/ArduSat-utils/tree/master/sketches/I2CScanner_AS). This sketch scans the I2C bus for any answering address. It also resolves the name of the sensor associated to this address.

This sketch will help you validate your wiring and addressing for using the ArduSatSDK with your own sensors.

A typical reading from this sketch would, for instance, indicate :
```
I2C Scanner
Scanning...
I2C device found at address 0x0E MAG3110
I2C device found at address 0x29 TSL2561-1 (bottomplate camera)
I2C device found at address 0x48 TMP102-1 (payload #1)
I2C device found at address 0x53 ADXL345
I2C device found at address 0x69 ITG3200
done
```

Meaning that these 5 sensors have been found on the I2C bus.

You may have some error/issues with some sensors, depending on their wiring. For instance, the ADXL345, TMP102 or ITG3200 have a pin (ADDR or AD0) that you can use to change the address of the sensor on the bus. By wiring this pin to GND or VCC, or leaving it unlinked, the sensor will answer to different addresses.

The I2C scanner integrates this possibility, and will for instance output :

```
I2C device found at address 0x1D ADXL345 !! on HIGH address (try grounding ADDR pin)
I2C device found at address 0x68 ITG3200 !! LOW address instead of HIGH (try to connect AD0 to HIGH)
```

This indicates that the ADXL345 and ITG3200 have been wrongly wired, and their addresses don't match the address used by the ArduSatSDK for communicating with the sensor. As you can see above, indications are given to make your configuration match the requirements of the SDK.
