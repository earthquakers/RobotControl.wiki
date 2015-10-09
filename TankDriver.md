`TankDriver` is a wrapper around the `DcMotor` class to control two motors at once, and add the functionality to steer like a tank.

## Methods
### Public
```java
// The constructor, takes two DcMotor instances
TankDriver(DcMotor dcleft, DcMotor dcright);

// Check if motor 'l' or 'r' is running,
// if the argument != 'r' or 'l',
// return in any of the two are running
boolean isBusy(char motor);

// Drive at the given speed to the given direction,
// both range from -100 to 100
void drive(int power, int direction);

// Drive forward at the given speed,
// range from -100 to 100
void drive(int power);
```