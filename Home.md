Welcome to the Sprocket wiki!


Our goal is to extend the WPI Library and allow teams to quickly and easily create powerful code.
We provide simple and easy to understand tools that allow teams to get a robot running in 10 minutes or less,  
while still retaining a large amount of functionality for teams to play around with and build upon.

For example, getting a simple DriveTrain up and running takes only 3 simple steps.

    //Define ports for the motors
    int[] leftWheels={0,1},rightWheels={2,3}; 
    
    //Create a DriveTrain
    DriveTrain driveTrain=DriveTrain.makeStandard(leftWheels, rightWheels, motorType);
    
    //Attach it to Joystick 0
    ArcadeTranslator driver=new ArcadeTranslator(driveTrain, Control.getJoystick(0));


We support practically every type of drive train imaginable, including Standard drive, Mecanum Drive, Kiwi Drive, and even Swerve drive.  
Our package also includes support for multiple USB cameras, auto-tuning PID controllers, and more.  
Sprocket is a project made by Montclair Robotics FRC team 555.  