# Servo Controllers
There are two servo controllers, ServoDegreeController and ServoSpeedController

## Servo Degree Controller
The servo degree controller allows you to control the position of a servo using degrees or radians
This class is initialized by specifying a range and either a min/max or a zero-degree position.
```
Servo servo = hardwareMap.servo.get("servo");

ServoDegreeController sdc1 = new ServoDegreeController(servo, 180, 0.5, 1);
ServoDegreeController sdc2 = new ServoDegreeController(servo, 180, 0.5);
ServoDegreeController sdc3 = new ServoDegreeController(servo, 180);
```

### Min-Max setting

To set the servo using min-max, you input the servo position (between 0 and 1) of where the minimum and maximum positions are. For example, if you have a servo with a range of 180 and want to confine it to the last 90 degrees, you would initialize it with the values `(servo, 180, 0.5, 1)`. When you set the servo to zero degrees, the controller will send the signal to go to position 0.5, and when you set the servo to 90 degrees, the controller will put the servo at the 1 position.

### Zero Position setting

To set the servo using zero-position, pass through a value where the servo is intended to be at zero. This will "shift over" the servo such that when it is set to 0 degrees, the controller will put the servo at the provided zero position. 

### No setting

If no extra parameters are passed, the servo degree controller will take advantage of the full range of the servo. 

## Usage
To set the servo to a position using degrees, use the `setPositionDegrees()` or `setPositionRadians()` function.
The servo can also be manually set with a value between 1 and 0 using the `setPosition()` function.
```
sdc.setPositionDegrees(90);
sdc.setPositionRadians(3.14)
sdc.setPosition(0.5)
```

Getting the servo position works similarly:
```
double posDegrees = sdc.getPositionDegrees();
double posRadians = sdc.getPositionRadians();
double pos = sdc.getPosition();
```

## Servo Speed Controller
### Initialization
Not implemented yet

To initialize:
```
ServoSpeedController ssc = ServoSpeedController(Servo servo);
ServoSpeedController sscAxon = ServoSpeedController(AxonServo servo);
```

To set the speed:
```
ssc.setSpeed(double speed);
```
The speed isn't in uniform units

### Usage
There are multiple ways of turning the servo with speed:
```
ssc.setPositionWithSpeed(double position);
ssc.setPositionWithSpeed(double position, double speed);
```
These functions will get the servo to the desired position before ending. This means that this function takes up time.

If you want to use this in a loop (e.g. TeleOp):
```
ssc.setTargetPos(double pos);
//in loop:
ssc.loopEvery();
```
Instead of waiting for the servo to get to the right position, this will combine the servo instructions with the loop. 
## How It Works

The servo degree controller works primarily by using a range and a min-max value to calculate the proper servo position.<br />
The algorithm begins by finding a servo position based on a full range: <br />

$targetPosition/range$ <br />

Now we add out minimum value to it <br />

$targetPosition/range + min$


The servo speed controller works by calculating how much the servo needs to loop and how many loops there need to be to get the servo to the position with a set speed.     
      
$error = currentPosition - targetPosition$     
$delta = speed / 1000$   
$loops = error / delta$

repeat $loops$ times:     
&emsp; servo.setPosition( servo.getPosition() - $delta$ )