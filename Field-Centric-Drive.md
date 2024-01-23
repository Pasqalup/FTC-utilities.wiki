
# Field Centric Drive

This is the field-centric drive class from FieldCentricDrive.java

## Basic Use

To use the drive, put
```
FieldCentricDrive drive = new FieldCentricDrive(hardwareMap)
```
in the `init()` function in your OpMode. 
Then call 
```
drive.drive(gamepad1);
```
or
```
drive.drive(gamepad1.left_stick_x, gamepad1.left_stick_y, gamepad1.right_stick_x);
```
in the `loop()` function.
This will automatically calculate what power each motor should be at based on gamepad inputs.

## IMU

This class also has a `getHeading()` function that allows you to get the reading from the IMU without having to initialize a new IMU class. By default, `getHeading()` will return an angle in radians, but it can be switched to degrees by passing an AngleUnit through the function
```
double headingRadians = drive.getHeading();
double headingDegrees = drive.getHeading(AngleUnit.DEGREES);
```
To reset the IMU, use the `resetIMU()` function. This will set the current heading back to zero and make the current direction the robot is facing become "forward"
```
drive.resetIMU();
```
<br />

An in-depth explanation of how the field-centric drive works can be found [here](https://gm0.org/en/latest/docs/software/tutorials/mecanum-drive.html)