Sprocket DriveMotor

Our DriveMotor does more than just spin the motor.
Each motor must know the angle it produces force along, and a Vector describing the motor's offset from the point of rotation.
With this information, each wheel independently determines how fast to spin to achieve the desired result.
The upshot of this is that you can configure your robot's drivetrain just by modifying these two variables.

Here are some example values to get started; don't be afraid to use your own settings.  

Type of DriveTrain | Offset | Force Vector
---|---|---
Standard | Left: (-1,0), Right: (1,0) | Left: 0°, Right 180°
Mecanum | FL:(-1,1) FR: (1,1) BL: (-1,-1) BR: (1,-1) | Parallel to the rollers as they contact the ground
Kiwi | The location compared to the center of the robot | The angle the wheel rotates compared to straight ahead
Swerve | The location compared to the center of the robot | SEE SWERVE MODULE
