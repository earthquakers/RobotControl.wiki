[`TankDriver`](https://github.com/earthquakers/RobotControl/blob/master/src/main/java/com/qualcomm/ftcrobotcontroller/opmodes/TankDriver.java) is a simple wrapper around the `DcMotor` class to control two motors at once, and add the functionality to steer like a tank.

## Methods
The constructor, takes two `DcMotor` instances
```java
TankDriver(DcMotor dcleft, DcMotor dcright);
```


Check if motor `'l'` or `'r'` is running,
if the argument is not equal to `'r'` or `'l'`,
return true if any of the two are running
```java
boolean isBusy(char motor);
```


Drive at the given speed to the given direction,
both range from `-100` to `100`
```java
void drive(int power, int direction);
```


Drive forward at the given speed,
range from `-100` to `100`
```java
void drive(int power);
```

## Usage
When calling from a class extending `OpMode`, you can use `hardwareMap` to get `DcMotor` instances
```java
TankDriver myDriver = new TankDriver(
	hardwareMap.dcMotor.get("motor-left"),
	hardwareMap.dcMotor.get("motor-right")
);
```