***
_This page represents an overview of expected features, and should not be interpreted as a design specification._
***

The Eagle Robotics SwerveDrive control system will be designed to operate on a robot with four swerve drive modules.
From a control perspective, each swerve drive module will consist of a drive motor, steering motor, steering encoder, and (optionally) a drive motor encoder.

This control system will comprise the following classes:

* [SwerveDrive](Class-SwerveDrive)  
  A class to convert motion control inputs into commands for each independent swerve drive module
* [SwerveModule](Class-SwerveModule)  
  A class to manage each independent swerve drive module

This control system is being designed with the intention of being used in an FRC / [WPILib](http://first.wpi.edu/FRC/roborio/release/docs/java/) robot control system.
As such, it's based on WPILib robot interface objects (motor controllers, sensors), and provides an interface modeled after similar classes in the WPILib library (MecanumDrive, DifferentialDrive).

The general process for instantiating a SwerveDrive object in Java code will be:

* For each of the four swerve drive modules, instantiate objects for the drive motor, steering motor, and encoder(s).
* For each swerve drive module, create a SwerveModule instance using the motors and encoders for that module.
* Create a SwerveDrive instance using these four SwerveModule objects.