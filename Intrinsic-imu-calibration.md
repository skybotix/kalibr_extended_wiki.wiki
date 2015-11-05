In addition to calibration of the camera chain in-/extrinsics and of the IMU to camera chain extrinsics, one can additionally choose to calibrate the intrinsics of the IMU, which include:

1. scale matrices for the gyroscope and accelerometer: **S**_g and **S**_a
1. misalignment matrices for the gyroscope and accelerometer: **M**_g and **M**_a
1. acceleration influence to gyroscope: **B**_g
1. orientation of accelerometer to gyroscope: **R**_b_g

Detailed information about these parameters and how they are estimated is available in this [report](https://drive.google.com/file/d/0ByQQcqTSHdB1ZGtKZkZWR1hJRmM/view?usp=sharing).

All what needs to be done, after recording a dynamic bag (which was explained in previous examples), is to add the corresponding arguments when calling the visual-inertial calibration code.

So, you would have for example something like this:

    > kalibr_calibrate_imu_camera --cam camchain.yaml --target aprilgrid_6x6.yaml --imu imu0.yaml --bag dynamic.bag [...]

where you replace [...] by one or more of the following arguments:

* --gyro-scale-calibration: Enable scale matrix calibration for the gyroscope
* --accel-scale-calibration: Enable scale matrix calibration for the accelerometer
* --gyro-misal-calibration: Enable misalignment matrix calibration for the gyroscope
* --accel-misal-calibration: Enable misalignment matrix calibration for the accelerometer
* --accel-infl-on-gyro: Enable calibration of the influence matrix of linear acceleration on the gyroscope
* --accel-to-gyro-orientation: Enable calibration of relative accelerometer to gyroscope orientation

or simply use --full-intrinsic-imu-calibration to enable full calibration of all intrinsic IMU parameters