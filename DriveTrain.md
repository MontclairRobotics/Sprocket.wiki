Sprocket DriveTrain

The main idea behind our DriveTrain is that it doesn't do any calculations for any of the Wheels; it just holds the wheels.
Its main purpose is to tell each drive motor the desired translation vector and rotation value. The drive motors then figure out how fast to spin.  
Because of this, our DriveTrain has the capacity to run any imaginable type of robot. For the SwerveDrive, however, make sure to create the DriveTrain with SwerveModules rather than DriveMotors.

For all of our methods, Velocity is expressed as a Vector and a Rotation is expressed as a value from [-1,1].