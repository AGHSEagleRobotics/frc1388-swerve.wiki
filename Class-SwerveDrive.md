***
_This page represents an overview of expected features, and should not be interpreted as a design specification._
***
This class implements swerve drive controls.
Motion control inputs may be in the form of Cartesian or polar coordinate systems.
This class manages four [SwerveModule](Class-SwerveModule) objects, and converts the motion control inputs into commands for each SwerveModule required to achieve the specified motion.

This class will be roughly modeled after similar [WPILib](http://first.wpi.edu/FRC/roborio/release/docs/java/) classes, as it's expected that this class will generally be used in the context of a WPILib / FRC robot.

### Constructors

Constructors for this module will specify the four independent swerve modules.

* [SwerveModule](Class-SwerveModule) **frontLeftModule**
* [SwerveModule](Class-SwerveModule) **rearLeftModule**
* [SwerveModule](Class-SwerveModule) **frontRightModule**
* [SwerveModule](Class-SwerveModule) **rearRightModule**

### Methods

* void **driveCartesian**(double ySpeed, double xSpeed, double zRotation)  
  Drive with Cartesian coordinates, relative to the robot
* void **driveCartesian**(double ySpeed, double xSpeed, double zRotation, double gyroAngle)  
  Drive with Cartesian coordinates, relative to an external reference angle (a.k.a. field perspective)
* void	**drivePolar**(double magnitude, double angle, double zRotation)  
  Drive with polar coordinates