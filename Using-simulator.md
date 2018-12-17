When you launch simulator, Rviz will appear in default. You can change that in selfie_sim.launch
Gazebo publishes /scan and /camera_raw(640*480) and subscribes to /drive.
Type rosrun selfie_sim_control sim_manager.py to drive Selfie.
 This node can work in background. Steering is pretty straight forward. Use 'w', 's', 'd', 'a' to drive, and press 'space' to switch between steering modes. When you switch mode, info will be shown in your terminal. Default mode is manual, where every command from your keyboard is sent to gazebo. Next is semi_automat where only speed is set by keyboard and the rest of Ackermmann msg is taken from topic /drive. The last one is full_automat where topic /drive is directly sent to /sim_drive. Don't type 'f' button please.
pozdr
### launching the simulator
To launch the simulator with the following track type:
* a parking track:
```roslaunch selfie_race parking{1-4}.launch```
* a basic track:
```roslaunch selfie_race easy_track{1-2}.launch```
* track with missing lines:
```roslaunch selfie_race missing_lines.launch```
* calibration mat:
```roslaunch selfie_race calibrate.launch```

Generating tracks is described in [generator](https://github.com/KNR-Selfie/selfie_carolocup2019_simulator/wiki/generator) page.
