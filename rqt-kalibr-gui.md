Especially for users with little know-how in recording datasets that yield good calibration results, rqt_kalibr_gui can be of great help facilitating the calibration process for the user and guiding him through the way.

In this tutorial, we will explain how to setup and use the different functionalities provided by rqt_kalibr_gui.

**Disclaimer**: Empirical tuning of several parameters was performed to ensure good performance of this GUI. Although further tuning and optimization is certainly possible, we were satisfied with the current performance.

**Note 1**: rqt_kalibr_gui is written as a stand-alone package with no interdependency with any of kalibr's subpackages. Therefore, make sure that it is actually built before you try to use it (it won't get built automatically if you just build kalibr).

**Note 2**: Most of this GUI's functionality is applicable for setups with an arbitrary number of cameras, except some of them which are specific to the VI sensor, and those are basically the points in the below outline in which the word "sensor" is mentioned.

##Outline

1. Setup
    1. Start up the GUI
    1. Set the sensor series number
    1. Configure the setup
    1. Switch between Slow and Dynamic recording
    1. Change exposure and gain
    1. Select image topics
1. General functionality
    1. Flip the output of the sensor cameras
    1. Start/Stop sensor
    1. Record a bag
    1. Check a given calibration with a given bag
    1. Generate calibration scripts
    1. Zoom in/out
    1. Freeze image
    1. Show extraction of the April tags
1. Functionalities for slow/static bag recording
    1. Show the covered area of an image's field of view
    1. Track the skewness of the images
1. Functionalities for dynamic bag recording
    1. Track amplitude and frequency of the IMU/MPU outputs
    1. Track excitation level of the IMU/MPU outputs
    1. Saturation & Spike detection

##1) Setup

1. **Start up the GUI**

   Start `roscore` in a terminal and, in another terminal, `cd` to the directory where you would like the calibration folder with the scripts and bags to be saved, then run `rqt`.

   Once the rqt window opens, navigate to the _Plugins_ tab -> _Robot Tools_ -> _Kalibr GUI_.

   rqt_kalibr_gui should now be up and running, showing a 2x2 grid of black-to-white images with buttons around them.

   If you don't find _Kalibr GUI_ under _Robot Tools_, try restarting the terminal and `roscore`.
1. **Set the sensor series number**

   At the top right corner of the GUI window, the user can select the p-series number of the VI sensor he is trying to calibrate in the field called _Sensor ID_. This number will be used in naming the top folder of the folder structure that will be created and filled by the GUI once recording and/or script generation is performed.
1. **Configure the setup**

   Many capabilities of the GUI cannot function unless the user provides further information about his setup. It is therefore recommended that the user provides this information at the very beginning. This can be done via the _Configure Setup_ button which asks the user in consecutive pop-up windows to input the required information.

   Since some functionality requires only some of the information, the user has the choice to provide necessary information for the functionality he cares about only, simply by pressing cancel (or closing) the pop-up windows asking for information that is irrelevant for his purposes.

   Note that each time the _Configure Setup_ button is pressed, any previously saved user inputs are cleared and configuration is set to the new selections.
1. **Select Slow or Dynamic recording**

   In the _Motion Speed_ combo box, one has to choose the type of the bag he is going to record.

   This choice affects how the GUI looks like and what functionalities are available. It also affects where the recorded bags will be saved, whether IMU/MPU topics will get recorded, and what value is set for the camera frame rate.
1. **Set exposure and gain**

   The coarse shutter width and the global analog gain for the cameras can be set via the _Exposure_ and _Gain_ buttons in the right tab of the GUI.
1. **Select image topics**

   The combo box on the top left of each image is to select the topic to be shown in that image. Only the topics selected in the combo boxes will be recorded when recording is started.

   Next to the topics combox box is a refresh button which refreshes the list of possible topics choices. When refresh is pressed and some image has no topic selected, default selection is such that image i shows the topic /cami/image_raw.

##2) General functionality

1. **Flip the output of the sensor cameras**

   Most users of the VI sensor usually choose to fix the sensor in their setups flipped upside down wrt its default configuration. And since it is better to calibrate the sensor in the configuration in which it will be actually used, the _Flip Sensor_ button flips the camera images output if desired.
1. **Start/Stop sensor**

   At startup, any previously running visensor_node is killed. To start the VI sensor, the _Sensor Start_ button can be clicked, and that same button switches to _Sensor Stop_ to enable stopping it afterwards.
1. **Record a bag**

   After selecting the correct _Motion Speed_ and the desired image topics to be recorded, pressing the _Record bag i_ button starts recording a new bag, and recording proceeds until the button is pressed again.

   Each time recording of a new bag is initiated, many of the functionalities are reset (for e.g. the bars showing the excitation level for each DoF of the IMU/MPU, the bars for the "skewness" and the fields of view coverages are all reset), in order to reflect the values specific to the bag being recorded.

   One trick to reset those functionalities without having to record a bag is to first deselect all image topics and then press record. The GUI will refuse to record since no topic is chosen (and will pop up a message saying so), but the functionalities will get reset as desired.
1. **Check a given calibration with a given bag**

   As explained in [this page](Check-a-visual-inertial-calibration-with-a-new-bag), checking of a calibration can be performed from the command line.

   To make it faster and easier for the user, the GUI can call the required command with the appropriate arguments if the user simply presses the _Check Bag_ button, and inputs the information asked for in the pop-up windows that show up.

   Note that in case any choices were previously made through the _Configure Setup_ button, those are used here too to avoid bothering the user with too much pop-up windows. If the previous choices do not apply though, the user has to clear them first by clicking on the _Configure Setup_ button and canceling/closing all windows that pop-up.
1. **Generate calibration scripts**

   At any point in time, but better be after recording some slow and some dynamic bags, the _Generate Calibration scripts_ button can be clicked to generate the scripts needed for calibration based on the recorded bags.

   Those include on one hand local calibration scripts which are saved next to each recorded bag, and can be used to calibrate based on that bag. If the bag is a "Slow" bag, the scripts would run cameras in-/extrinsics calibration, while if it is a "Dynamic" bag, the accompanying script would run visual-inertial calibration.

   On the other hand, global calibration scripts also get generated and saved directly under the top folder structure. Those can be used to autonomously run the full calibration procedure (similar to the procedure explained in the [example](Calibrating-the-vi-sensor)), including an error minimisation step which selects the best visual calibration among several runs (if several runs were actually done) and uses that for the visual-inertial calibration run(s).
1. **Zoom in/out**

   Next to the refresh button on top of each image, a zoom button can be used to view the image in its original size.
1. **Freeze image**

   Sometimes, especially when showing the April tags extraction, it is hard to track what is going on unless you freeze the image, and this can be done by ticking the _Freeze_ check box on top of each image. This does not affect what is actually being recorded (if the GUI is in a recording state); it only affects what the user sees.
1. **Show extraction of the April tags**

   Rather than recording everything and then at the end extracting the april tags during calibration, being able to directly see the April tag extraction is much better. Selecting the target name from the _Show Extraction_ combo box enables this functionality. One can also choose to simultaneously show the extraction for all the targets.

   Here also, the recorded image topics are the raw ones... Any processing delay or image modification is only in the image stream that the user sees; the actual recorded stream should remain unaffected.

##3) Functionalities for slow/static bag recording

1. **Show the covered area of an image's field of view**

   An important factor desired in slow bags recorded for visual calibration is to have observations of April tags covering the whole field of view of each camera, especially the corners.

   By ticking the _Show Coverage_ check box located on the top right of each image, this coverage gets tracked and visualized. A coarse grid is overlayed over the image, and the intensity of the green color of each grid cell increases the more extractions happen to lie inside this cell.
1. **Track the skewness of the images**

   Another important factor desired in visual calibration bags is to have observations of the tags not only from a view point normal to the tag, but also from skewed view points.

   The GUI visualizes the percentage of the desired "skewness" for a certain image stream through the skew bar if the corresponding _Skew_ check box is ticked.

##4) Functionalities for dynamic bag recording

1. **Track amplitude and frequency of the IMU/MPU outputs**

   For a good visual-inertial calibration bag, there are desired ranges for both magnitudes and frequencies of the angular velocities and the linear accelerations, in a way that ensures sufficient excitation and prevents jerky motions.

   After selecting the yaml file of the IMU/MPU (mainly to know the topic name), those can be tracked and visualized by ticking the appropriate check boxes.

   There is however some delay in the response and a somewhat bad resolution in the frequency range. Those are due to fundamental Fourier Transform limitations related to the trade-off between the frequency resolution and the time length of the computation window.
1. **Track excitation level of the IMU/MPU outputs**

   Good excitation of a certain DoF of the IMU/MPU output is achieved when its output lies in the desired amplitude and frequency range, for a long enough time.

   This is tracked in the GUI via percentage excitation bars which can be activated by ticking the corresponding check boxes.
1. **Saturation and Spike detection**

   Both saturation and spikes are not desired in a dataset. If limits for those are given in the IMU/MPU yaml file, a message box will pop up every time those limits get violated.