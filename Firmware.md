## IMU and Sensor Fusion

The Arduino library that seems to work best for the MPU9260 IMU is the one from Sparkfun, which can be downloaded with the Arduino library manager (SparkFun MPU-9250 9 DOF IMU Breakout).  One of the example programs in that library works fine with the common platform and Teensy 4 (MPU9250BasicAHRS_I2C).  One thing we have noticed is that it is important to do the magnetometer calibration in order to get good heading values from the sensor.  In the example program, uncomment this line:

`//    myIMU.magCalMPU9250(myIMU.magBias, myIMU.magScale);`

and you will be prompted to move the robot in figure 8 motions.  You can do this manually (by moving the robot as if it was driving in figure 8s).