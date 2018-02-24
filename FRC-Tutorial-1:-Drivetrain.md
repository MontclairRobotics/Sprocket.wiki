For FRC, these tutorials will be written for the Eclipse IDE, but instructions for other IDEs should be similar.

When creating a Sprocket FRC robot, you'll want to create a new iterative robot project in Eclipse like you normally would (File > New > Other > Robot Java Project > Iterative Robot).

You'll want to completely remove everything in the default class Eclipse creates and create a new class like this:
```Java
	package org.usfirst.frc.team555.robot;
	
	import org.montclairrobotics.sprocket.core.Sprocket.MODE;
	import org.montclairrobotics.sprocket.frc.FRCRobot;
	
	public class Robot extends FRCRobot {
	
		@Override
		public void debugs() {
			
		}
	
		@Override
		public void disable() {
			
		}
	
		@Override
		public void disabledUpdate() {
			
		}
	
		@Override
		public void enable(MODE mode) {
			
		}
	
		@Override
		public void setup() {
			
		}
	
		@Override
		public void update() {
			
		}
		
	}
```
The class `FRCRobot` itself inherits IterativeRobot, and handles many of the interactions with the WPILib main loop. `FRCRobot` contains a bunch of abstract methods which we have to override to use the class. We won't be using a lot of these right now and most of your code (at least the code that'll be in the main Robot class) will be in two methods, `setup()` which is called when the robot first turns on and `update()` which is called once every 50 milliseconds while the robot is enabled. There are other methods you can override which are more specific, these can be found in the SprocketRobot javadocs.

Now, let's set up our motors. Most code for setting up our robot goes in `setup()`, so let's initialize a `DriveTrainBuilder` and add some motors to our drivetrain. For the purposes of this tutorial, we'll be creating code for four tank drive wheels each individually driven by their own motor, and set up symmetrically on the X and Y axises, without using encoders:
```Java
	@Override
	public void setup() {
		DriveTrainBuilder builder = new DriveTrainBuilder();
		
		builder.addWheel(new FRCMotor(new Talon(0)), new XY(-1, 1), Angle.ZERO); //Front left
		builder.addWheel(new FRCMotor(new Talon(1)), new XY(1, 1), Angle.ZERO); //Front right
		builder.addWheel(new FRCMotor(new Talon(2)), new XY(-1, -1), Angle.ZERO); //Rear left
		builder.addWheel(new FRCMotor(new Talon(3)), new XY(1, -1), Angle.ZERO); //Rear right
	}
```
`DriveTrainBuilder` is a helper class which initializes a `DriveTrain`. The `DriveTrain` constructor can be lengthy so `DriveTrainBuilder` helps break that process down. We start by initializing the builder with a blank constructor, and then we can start adding wheels to our `DriveTrain`. There's several different methods to add wheels to a `DriveTrain` depending on how they're geared and set up. When setting up a simple `DriveTrain` like we're doing here, `addWheel()` is a good method to use.
``` Java
    builder.addWheel(Motor controller, offset vector, force angle)
```
**Motor controller**: Any WPILib or 3rd party class for a motor controller. Must extend SpeedController.

**Offset vector**: This variable should symbolize the position of the wheel this variable is controlling compared to the geometric center of the robot. You can describe this using arbitrary units or real world units, and using either the `XY` class for Cartesian coordinates or `Polar` for polar coordinates. In the method above, we're just using 1 and -1 to symbolize the various corners of the robot.

**Force angle**: The angle on which the wheel applies force. Tank wheels apply force in the same direction that they're rotating, of course. Mecanum wheels apply force on a 45 degree angle in either direction.