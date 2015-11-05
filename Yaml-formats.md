###Visual-inertial calibration (visual-inertial-calib.yaml)
This file stores the calibration of the camera intrinsic and extrinsic parameters as well as the spatial and temporal calibration parameters of the IMU with respect to the cameras, the intrinsic parameters of the IMU, and the spatial transformation parameters in between the targets, if several are used.

Each camera has the following parameters:

* **camera_model**<br>
    camera projection type (pinhole / omni)
* **intrinsics**<br>
    vector containing the intrinsic parameters for the given projection type. elements are as follows:<br>
    pinhole: [fu fv pu pv] <br>
    omni: [xi fu fv pu pv] <br>
    see [Supported models](supported-models) for more information<br>
* **distortion_model**<br>
    lens distortion type (radtan / equidistant)<br>
* **distortion_coeffs**<br>
    parameter vector for the distortion model<br>
    see [Supported models](supported-models) for more information<br>
* **T_cn_cnm1**<br>
    camera extrinsic transformation, always with respect to the last camera in the chain<br>
    (e.g. cam1: T_cn_cnm1 = T_c1_c0, takes cam0 to cam1 coordinates)<br>
* **T_cam_imu**<br>
    IMU extrinsics: transformation from IMU to camera coordinates (T_c_i)<br>
* **timeshift_cam_imu**<br>
    timeshift between camera and IMU timestamps in seconds (t_imu = t_cam + shift)<br>
* **rostopic**<br>
    topic of the camera's image stream
* **resolution**<br>
    camera resolution [width,height]

IMU intrinsics are:

* **S_g**<br>
    Gyroscope scale matrix<br>
* **S_a**<br>
    Accelerometer scale matrix<br>
* **M_g**<br>
    Gyroscope misalignment matrix<br>
* **M_a**<br>
    Accelerometer misalignment matrix<br>
* **B_g**<br>
    Acceleration influence to gyroscope<br>
* **R_b_g**<br>
    Orientation of accelerometer to gyroscope<br>

The target chain has the following parameters:
* **T_t0_ti**<br>
    target transformation, always with respect to the 1st target in the target chain<br>

**Example calib.yaml**
```
cam0:
  T_cam_imu:
  - [0.9992580134280401, -0.0385076472614115, 0.0007640040827541418, 0.06871623557346213]
  - [0.038505092522825614, 0.999253545032883, 0.0031161818023956664, -0.011105539831294758]
  - [-0.0008834306177607537, -0.003084451589448237, 0.9999948528411218, -0.02497967427890746]
  - [0.0, 0.0, 0.0, 1.0]
  camera_model: pinhole
  distortion_coeffs: [0.004095285677916621, 0.00017289017850012652, -0.004560581387357555,
    0.007817822028974382]
  distortion_model: equidistant
  intrinsics: [471.0539391902314, 469.7617107316124, 371.67488617382423, 261.3765230276956]
  resolution: [752, 480]
  rostopic: /cam0/image_raw
cam1:
  T_cam_imu:
  - [0.9988952746863964, -0.046705075924950115, 0.005183251106598255, -0.0433285626743793]
  - [0.046694315887428686, 0.998906851223472, 0.0021779445846840033, -0.013160564191175577]
  - [-0.005279306109180639, -0.0019335101896743132, 0.999984195107779, -0.023907446700126435]
  - [0.0, 0.0, 0.0, 1.0]
  T_cn_cnm1:
  - [0.9999565704198263, -0.008191505763847728, 0.00444482930365881, -0.11202175463588734]
  - [0.008195780616687338, 0.9999659680675047, -0.0009443976388401196, -0.002642176239835372]
  - [-0.004436941998826075, 0.0009807854698985592, 0.9999896757494849, 0.0013877517860850326]
  - [0.0, 0.0, 0.0, 1.0]
  camera_model: pinhole
  distortion_coeffs: [-0.0030922574130434403, 0.012772038308696939, -0.011131595886499155,
    0.0033830183031057677]
  distortion_model: equidistant
  intrinsics: [468.7069810756303, 467.4448886629881, 373.11032796543134, 255.53699369920236]
  resolution: [752, 480]
  rostopic: /cam1/image_raw
cam2:
  T_cam_imu:
  - [0.9996936696438733, -0.024524621428371023, -0.003333139325277512, 0.011094398019835257]
  - [0.006744189270468376, 0.39950207231111545, -0.9167074834047165, 0.0015344375827624178]
  - [0.02381350005880542, 0.9164041887523865, 0.3995450913877304, -0.05444219600809016]
  - [0.0, 0.0, 0.0, 1.0]
  T_cn_cnm1:
  - [0.9997174305489154, 0.02217494023980853, -0.008563356937400173, 0.05449782409094976]
  - [-0.016673560903388403, 0.3973837343145275, -0.9175010409089701, -0.015893316934711462]
  - [-0.01694259199406622, 0.9173845647969032, 0.3976411810274694, -0.03359641037297865]
  - [0.0, 0.0, 0.0, 1.0]
  camera_model: pinhole
  distortion_coeffs: [-0.0037585071231470125, 0.02221712366317502, -0.034398302348747904,
    0.022630672824107544]
  distortion_model: equidistant
  intrinsics: [469.6728743147648, 469.88601352593656, 369.4099239462306, 214.79233334387166]
  resolution: [752, 480]
  rostopic: /cam2/image_raw
imuIntrinsics:
  B_g:
  - [0.00013684769253242062, 0.0005490203453806787, -0.0003722267658652188]
  - [0.00021861427122523759, -9.973720602421155e-05, 0.0014609431986917604]
  - [0.0010021118625904797, 0.00041694851607040396, -0.0008409656382718164]
  M_a:
  - [1.0, 0.0, 0.0]
  - [0.018176429372428644, 1.0, 0.0]
  - [0.009814945469917086, -0.03938571441104389, 1.0]
  M_g:
  - [1.0, 0.0, 0.0]
  - [0.0043312684027391295, 1.0, 0.0]
  - [-0.0025822055355025886, -0.0070012507271677215, 1.0]
  R_b_g:
  - [0.9997047445476962, 0.021107886973599343, 0.012036645559964677]
  - [-0.021144233473453723, 0.9997722285382725, 0.002900419700205546]
  - [-0.011972682224403241, -0.003154068979432193, 0.9999233504270352]
  S_a:
  - [1.016352902268939, 0.0, 0.0]
  - [0.0, 1.019859227111172, 0.0]
  - [0.0, 0.0, 0.9377276925408023]
  S_g:
  - [0.9987224824600598, 0.0, 0.0]
  - [0.0, 0.9997626794551732, 0.0]
  - [0.0, 0.0, 1.0001545858624274]
targetChain:
  T_t0_t1:
  - [0.9994628127493612, 0.031164372935450144, -0.010142375987710731, -0.04103286145241426]
  - [0.009424746937908235, 0.023088467931798307, 0.9996890000363711, -0.14312658218513782]
  - [0.03138885273934519, -0.9992475691779806, 0.022782348772793393, 1.2620153752567362]
  - [0.0, 0.0, 0.0, 1.0]
```

###IMU configuration (imu.yaml)
IMUs are configured using a YAML file. Please refer to the example below for details:

**imu.yaml**
```
#Accelerometers
accelerometer_noise_density: 0.01   #Noise density (continuous-time)
accelerometer_random_walk:   0.0002 #Bias random walk
max_acceleration:            170.0  #m/s^2 (optional parameter, for saturation detection)
max_acceleration_rate:       1000.0 #m/s^3 (optional parameter, for spike detection)

#Gyroscopes
gyroscope_noise_density:     0.005   #Noise density (continuous-time)
gyroscope_random_walk:       4.0e-06 #Bias random walk
max_angular_speed:           17.0    #rad/s (optional parameter, for saturation detection)
max_angular_acceleration:    300.0   #rad/s^2 (optional parameter, for spike detection)

update_rate:                 200.0 #Hz (for discretization of the values above)
```

###Calibration target configuration (target.yaml)
Please refer to the [Calibration targets](Calibration-targets) page.
