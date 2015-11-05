First of all, it is important to notice that although the previous [example](Calibrating-the-vi-sensor) is for a setup of 2 cameras and an imu, there is no constraint in any of the calibration codes on the number of cameras that can be involved. The procedure can thus be trivially extended to account for more cameras if they exist.

However, a non-trivial situation might occur in which some of the cameras have non-overlapping fields of view, and such a situation is not supported by the _kalibr_calibrate_cameras_ script (used in the previous example), since that script requires visibility of the same target in both cameras at least at some point in time.

Moreover, even for cases where cameras in the system share small portions of their fields of view, it would be inconvenient to calibrate their in-/extrinsics all at once using the procedure of the previous example. That's because one has to simultaneously ensure that the whole field of view of each of those cameras was covered by a target, all in a single experiment.

A better way is to split camera intrinsics calibration from camera extrinsics calibration in such situations, proceeding as explained in the below tutorial. To give a concrete example, this tutorial is for a system consisting of an IMU and 2 camera pairs, where fields of view of cameras of the same stereo pair vastly intersect, while those of cameras from different pairs do not intersect, i.e. as you can see in this picture:

![system](https://drive.google.com/open?id=0ByQQcqTSHdB1NkxlRm0zUjdTWHM)

**Note**: It is often beneficial to use several targets in such cases, since this facilitates moving the system around while keeping the targets in sight for more than one camera. That is also illustrated in this tutorial by using three 6x6 targets with code offsets 0, 36 and 72 respectively. Note however that, although the use of multiple targets is supported in the code, it has been tested and verified on Aprilgrid targets only.

##Procedure

1. collect calibration data
    1. cameras intrinsics calibration
    1. camera chain extrinsics calibration
    1. imu-camera calibration
1. run the calibration
    1. cameras intrinsics calibration
    1. camera chain extrinsics calibration
    1. imu-camera calibration

##Requirements

* ROS sensor driver is running (image/imu data)
* Three 6x6 Aprilgrid targets: (code offset 0: [pdf](https://drive.google.com/open?id=0ByQQcqTSHdB1ZnlzSlVKd3V0c2c&authuser=0), [yaml](https://drive.google.com/open?id=0ByQQcqTSHdB1RXVrZkk5SDZMN3M&authuser=0), code offset 36: [pdf](https://drive.google.com/file/d/0ByQQcqTSHdB1VDZSMjVZQTZVM3M/view?usp=sharing), [yaml](https://drive.google.com/file/d/0ByQQcqTSHdB1TEVYMng3WW9jaTQ/view?usp=sharing), code offset 72: [pdf](https://drive.google.com/file/d/0ByQQcqTSHdB1Z21uRnhFcnZDSHM/view?usp=sharing), [yaml](https://drive.google.com/file/d/0ByQQcqTSHdB1YlNQSnpPajA4Q0k/view?usp=sharing))
* Siemens star (or similar camera focus test pattern)
* IMU configuration for ADIS16448 ([yaml](https://drive.google.com/open?id=0ByQQcqTSHdB1MzlyaFFNaFU2dVk&authuser=0))

##1) Collect calibration data
Assuming the preparation and focus are already performed (just as in the previous [example](Calibrating-the-vi-sensor) but for each camera pair separately), we now need to collect the following datasets:

1. **Cameras intrinsics calibration datasets**
    * focusing on one stereo pair at a time, attach the system in a convenient manner to move one of the targets in front of that pair
    * limit the stream of the cameras to ~4 Hz
    * make sure to cover the entire field of view of that pair when moving the target
    * use skewed views and varying distances to the calibration target

    view images with:
    >rosrun image_view image_view image:=/cam0/image_raw &<br>
rosrun image_view image_view image:=/cam1/image_raw &

    record bag with:
    >rosbag record /cam0/image_raw /cam1/image_raw /imu0 -O run01.bag

    Repeat the above steps for the other pair (cam2 & cam3), & save into run23.bag

    You should end up with bags similar to those: [run01.bag](https://drive.google.com/open?id=0ByQQcqTSHdB1T3JZdVFQUXc5bXM) & [run23.bag](https://drive.google.com/open?id=0ByQQcqTSHdB1SGVralh4SnhfVTA).

1. **Camera chain extrinsics calibration dataset**
    * move the whole system (with the 3 targets being fixed) in slow motion trajectories (to avoid motion blur)
    * Try to place the targets in a manner that allows each camera to keep looking at a certain target during the motion of the system
    * no need for huge displacements, small ones should be enough
    * The minimum requirement is that each camera sees some target at some point in time
    * cameras should run at 20 Hz and IMU at 200 Hz
    * avoid shocks (e.g. while picking up the system)
    * good illumination and shutter times are crucial (to avoid motion blur)

    view images with:
    >rosrun image_view image_view image:=/cam0/image_raw &<br>
rosrun image_view image_view image:=/cam1/image_raw &<br>
rosrun image_view image_view image:=/cam2/image_raw &<br>
rosrun image_view image_view image:=/cam3/image_raw &

    (or using [rqt_kalibr_gui](rqt-kalibr-gui))

    record bag with:
    >rosbag record /cam0/image_raw /cam1/image_raw /cam2/image_raw /cam3/image_raw /imu0 -O slow.bag

    An example slow bag can be downloaded [here](https://drive.google.com/open?id=0ByQQcqTSHdB1a2dSVXpaTFl6d2c).

1. **dynamic dataset (spatial camera-imu calibration)**
   
    Record another dataset similar to the one you recorded in the previous step, but with dynamic manoeuvers in which you try to excite all the degrees of freedom of the IMU.

    An example dynamic bag can be downloaded [here](https://drive.google.com/file/d/0ByQQcqTSHdB1VUM1UmthNVkwWWs/view?usp=sharing).

    **Note**: This step was not merged with the previous one since it requires significant motion, which might produce motion blur, thus affecting the quality of the estimate of inter-camera extrinsics.

##3) Run the calibration
1. calibration of cameras intrinsics
    1. run intrinsic calibration for each camera pair

    > kalibr_calibrate_cameras --models pinhole-equi pinhole-equi --topics /cam0/image_raw /cam1/image_raw --bag run01.bag --target aprilgrid_6x6_80x80cm.yaml

    > kalibr_calibrate_cameras --models pinhole-equi pinhole-equi --topics /cam2/image_raw /cam3/image_raw --bag run23.bag --target aprilgrid_6x6_80x80cm.yaml

    1. inspect the result plots
    1. verify calibration on the live image stream<br>
       reprojection errors should be in a normal range (0.1-0.2 px for a good calibration)

    > kalibr_camera_validator --cam camchain-run01.yaml --target aprilgrid_6x6_80x80cm.yaml

    > kalibr_camera_validator --cam camchain-run23.yaml --target aprilgrid_6x6_80x80cm.yaml

    1. Extract the individual intrinsic camera calibration (cam0.yaml, cam1.yaml, cam2.yaml and cam3.yaml) from the generated yaml files. This is clearly suboptimal since it discards information about extrinsics, which will be calibrated in the 2nd step.

1. camera chain extrinsics calibration
    1. run calibration
    > kalibr_calibrate_inter_camera_extrinsics --cam cam0.yaml cam1.yaml cam2.yaml cam3.yaml --target aprilgrid_6x6_80x80cm.yaml aprilgrid_6x6_80x80cm_offset_36.yaml aprilgrid_6x6_80x80cm_offset_72.yaml --imu imu0.yaml --bag slow.bag

    1. inspect the result plots
        * reprojection errors should be in a normal range (0.1-0.2 px for a good calibration)

1. camera-imu calibration
    1. run calibration

    > kalibr_calibrate_imu_camera --cam visual-calib-slow.yaml --target aprilgrid_6x6_80x80cm.yaml aprilgrid_6x6_80x80cm_offset_36.yaml aprilgrid_6x6_80x80cm_offset_72.yaml --imu imu0.yaml --bag dynamic.bag

    1. inspect the result plots
        * make sure the predicted accelerations & angular velocities fit the IMU measurements
        * reprojection errors should be in a normal range (0.1-0.2 px for a good calibration)

##4) Collect results
All calibration codes write reports to the working directory containing the plots shown at the end of the calibration. Further, a _camchain.yaml_ has been written for each camera pair after running the 1st step of the above procedure, and from that, individual cam_i.yaml files were extracted. Those got grouped and extended by the extrinsics into the _visual-calib-slow.yaml_. Finally, this got extended further by the imu-camera calibrator with imu-camera transformations to the file _visual-inertial-calib-dynamic.yaml_. Please refer to the [YAML formats](yaml-formats) page for the format.

