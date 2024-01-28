# The Axon Servo Easy Interface
The `AxonServo` class is a way to easily control Axon servos with absolute positioning feedback.

### Initialize the interface

To initialize an Axon servo:
```
AnalogInput potentiometer = hardwareMap.get(AnalogInput.class,"feedback");
Servo servo = hardwareMap.servo.get("axonServo");

AxonServo axonServo = new AxonServo(servo);
AxonServo axonServoWithFeedback = new AxonServo(servo, feedback);
```

### Set the range
By default, the range is set to 255 degrees. If the servo isn't [programmed](https://axon-robotics.com/products/axon-servo-programmer) to have a range of 255 degrees, use the `setRange()` function to set the range in the program.
     
⚠️ This does not reprogram the servo range. The set servo range is used for calculations in other functions.

### Usage

There are many different functions to use in the AxonServo class:   
#### Simple servo usage:    
- `setPos(double pos)`
  - Sets the position of the servo (between 0 and 1) like a normal servo.
- `getPos()`
  - Gets the position of the servo (between 0 and 1) like a normal servo. Returns double.
#### Degree controller:  
- `setRange(double range)`
  - Sets the degree range of the servo. Default range is 255 degrees.
- `getRange()`
  - Returns the current set range of the servo in degrees as a double
- `setZeroPosOffset(double offset)`
  - Sets the servo value (between 0 and 1) where the servo should be at a zero-degree position