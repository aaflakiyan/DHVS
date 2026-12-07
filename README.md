# DHVS + Tracker
 This repository contains an implementation of visual servoing designed for compatibility with diverse robot types through ROS. Moreover, the tracker package is implemented to track modules and bolts.

![agilus](https://github.com/aaflakiyan/HDVS/assets/48828461/d63e1d04-7f5c-4fc8-a9a7-5cfc2962b8d4)

 ## Installation 

1. Clone this repository to the `src` folder of your ros workspace. 
2. Unzip the visp_ros.zip file inside this repository to your src folder in your ros workspace. 
The zip file contains visp_ros and vision_visp ros nodes based on the VISP library [GitHub Pages](https://github.com/lagadic).
3. Clone the realsense camera ros package (in case of using RealSense camera series):
```
git clone https://github.com/IntelRealSense/realsense-ros.git -b ros1-legacy
```
4. Catkin_make.

## Usage 
To run the code on: 
```
roslaunch realsense2_camera rs_camera.launch 
```
```
rosrun vs_code vs_camera 
```
The package produces Cartesian velocity commands through three distinct topics, supporting various visual servoing methods, including:
IBVS: "IBVS/command"
PBVS: "PBVS/command"
DHVS: "DHVS/command"

Trying the package with different robots in both simulation and real world. 
<img width="722" height="449" alt="image" src="https://github.com/user-attachments/assets/d28273e9-9319-4d39-b8f1-73edabf61480" />


The Model-Based Tracker package improves the setup by providing the 3D positions of tracked models (battery module and bolt).

![tracker](https://github.com/aaflakiyan/HDVS/assets/48828461/40b8e254-9400-4d3b-960a-8af46830da85)
