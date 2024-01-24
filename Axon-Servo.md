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
By default, the range is set to 255 degrees. If the servo isn't programmed [^1] to have a range of 255 degrees, use the `setRange()` function to set the range in the program.      
⚠️ This does not reprogram the servo range. The set servo range is used for calculations in other functions.

[^1]: Refer [here](https://axon-robotics.com/products/axon-servo-programmer) for reprogramming the servo.