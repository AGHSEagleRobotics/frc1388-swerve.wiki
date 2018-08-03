## Software Architecture

The Swerve Drive control system is being designed in Java, and will be modeled after and integrate with WPILib components which should be familiar to every FRC team.

The control system will comprise two components:
- A top-level SwerveDrive class
- A class to manage each SwerveModule

The reasoning for this division, besides logistical considerations, is that the Swerve Module class can be used independently from the Swerve Drive class.
This will allow for robot designs as simple as a single module "tricycle" robot, to 4-wheel designs such as Ackermann-style steering, 4-wheel steering, etc.
And, of course, ultimately a full swerve drive system.

### SwerveModule

The basic unit is a single swerve drive module.
The module contains a drive wheel which has the ability to steer in any direction.
This involves two motors - one for driving, one for steering.
The steering functionality requires an encoder to detect the current steering angle of the module.
To obtain optimal coordination between modules, each module will also contain an encoder on the drive motor to obtain speed and/or position data.

The SwerveModule control system will provide functionality to enable control of drive speed and steering angle.
The drive power will be specified as a percentage of full power; or with an optional drive encoder, speed-based control is possible.
The steering angle is supplied to the control system, which will effectively turn the steering unit into a servo.

### SwerveDrive

The top-level SwerveDrive module will have an interface to four SwerveModules, and will provide a control interface to specify motion of the robot.
The function of the SwerveDrive module will be to convert motion control commands into the corresponding actions required of each independent SwerveModule.

The user interface to the SwerveDrive module will be modeled after WPILib components such as MecanumDrive and DifferentialDrive (formerly RobotDrive), to maximize ease of use for FRC programmers who already have too much to do (and learn) in too little time.