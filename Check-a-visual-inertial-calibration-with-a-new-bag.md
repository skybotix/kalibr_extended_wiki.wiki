Sometimes we have a previously-done calibration of our system and we would like to check how good does this calibration perform on a new bag.

This is useful in situations where the previous calibration is too old, or if a certain event happened (crashing into something for example), and one wants to make sure whether the calibration is still good or not.

##Procedure

1. collect testing data
1. run the calibration check
1. collect results


##1) Collect a dynamic dataset
   * move the system (target is fixed)
   * cameras should run at 20 Hz and IMU at 200 Hz
   * try to excite all rotation and acceleration axes of the IMU
   * avoid shocks (e.g. while picking up the sensor)
   * good illumination and shutter times are crucial (to avoid motion blur while exciting the IMU)

   view images with:
   >rosrun image_view image_view image:=/cam0/image_raw &<br>
rosrun image_view image_view image:=/cam1/image_raw &

   (modify this according to the number of cameras in your system)


   record bag with:
   >rosbag record /cam0/image_raw  /cam1/image_raw /imu0 -O dynamic.bag

   (also modify this according to the number of cameras in your system)

##2) Run the calibration

   >kalibr_calibrate_imu_camera --cam prev_calib.yaml --target aprilgrid_6x6.yaml [...] --imu imu0.yaml --bag dynamic.bag --only-check-prev-calib

   where prev_calib.yaml is the old **visual-inertial** calibration that is to be checked.

   (adjust [...] according to the number of targets used in your setup when recording the new bag)

##3) Collect the results
   * inspect the resulting plots
   * check whether the predicted accelerations & angular velocities fit the IMU measurements
   * reprojection errors should be in a normal range (0.1-0.2 px for a good calibration)