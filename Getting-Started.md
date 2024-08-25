**This guide will not include ALL Roadrunner setup instructions for those choosing to use it- that can be found [here](https://rr.brott.dev/docs/v1-0/tuning/). However, I will be making use of the Forward and Lateral push tests to find encoder counts for DriveBot.**

***
## Configuration guidelines
Certain subsystems will expect your hardware devices to be named in a particular way. This is true for the Drivetrain, as well as any huskylens or USB cameras. the required names are all listed below. Any hardware device that is not listed below can have different configuration names. Make sure to set the configuration name to EXACTLY how it is listed below.

**Drivetrain:**
``Front Left Drive - leftFront |  
Front Right Drive - rightFront |
Back Left Drive - leftBack  |
Back Right Drive - rightBack |
IMU - imu``

**Huskylens/Cameras:**
``AprilTag HuskyLens - ATHuskyLens |  
Color HuskyLens - COLORHuskyLens |
Apriltag USB Camera - Webcam 1``

**For Sensor Devices:** When you create a sensor object, it will take the `configName` as a condition in the constructor. This also needs to be exactly what the name is in the configuration, as this is how you will attach your code to your hardware object.


**For Articulators:** The motor object is passed to the constructor. This means that when you wish to create an articulator, you must first create your motor object just like you would in traditional robot code- for example, to create an elevator motor, you would run this before constructing your linearArticulator object:

 `elevatorMotor = new Motor(Map, "elevatorMotor");`

After the motor object is created, it is passed to the articulator class in the constructor. Your constructor for a linear actuation should look something like this by the time you're done:

`Elevator = new LinearActuator(
                elevatorMotor,
                EncoderClicksPerInch,
                InvertTrue/false,
                PIDConstants);`


Once all of your hardware is set up and configured properly, there are a couple of tuning steps that we need to take.


