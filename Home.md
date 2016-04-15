Welcome to the Sprocket wiki!


Our goal is to extend the WPI Library and allow teams to quickly and easily create powerful code.
We provide simple and easy to understand functionality that allow teams to get a robot running in 10 minutes or less,
while providing powerful and easy to use tools for more complex robots.

We support practically every type of drive train imaginable, including Standard drive, Mecanum Drive, Kiwi Drive, and even Swerve drive.  
Our package also includes support for multiple USB cameras, auto-tuning PID controllers, and more.  

With our library, getting a simple DriveTrain up and running takes only 3 simple lines.

    //Define ports for the motors
    int[] leftWheels={0,1},rightWheels={2,3}; 
    //Create a DriveTrain
    driveTrain=DriveTrain.makeStandard(leftWheels, rightWheels, motorType);
    //Attach it to Joystick 0
    driver=new ArcadeTranslator(driveTrain, Control.getJoystick(0));

Sprocket is a project made by Montclair Robotics FRC team 555.  