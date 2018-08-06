***
_This page represents an overview of expected features, and should not be interpreted as a design specification._
***
This class manages a swerve module's drive and steering motors, based on input from the user interface (operator controls, autonomous controls, swerve drive inputs, etc), and a steering angle encoder and (optionally) drive motor encoder.

### Constructors

Constructor(s) will accept parameters for motor and sensor objects.
Drive and steer motors are required, as is the steer angle encoder.
A drive motor encoder (speed and/or position) is a future consideration.

Parameters:
* SpeedController **driveMotor**  
  The motor which turns the drive wheel
* SpeedController **steerMotor**  
  The motor which steers the swerve drive module
* AnalogInput **steerEncoder**  
  An analog sensor such as a potentiometer or analog rotary encoder,
  which indicates the absolute position (angle) of the steering unit.
* Encoder **driveEncoder**  
  Quadrature encoder on the drive system.
  Future use may include speed control and/or distance measurement.

### Methods

* void **setDrivePwr**(double pwr)  
  Set the drive motor power.  This function must be called periodically.
* void **setSteerAngle**(double angle)  
  Set the steer angle.  This function must be called periodically.
* void **setSteerEncoderOffset**(double angle)  
  Specifies the zero-degree angle of the encoder relative to the zero-degree robot reference.
* double **getSteerAngle**()  
  Returns the current steering angle of the swerve module
