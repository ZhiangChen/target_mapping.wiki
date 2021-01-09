#### Target Mapping
System workflow:  
![system](https://github.com/ZhiangChen/target_mapping/blob/master/img/system.png)

Key components:  
1. [Target Tracking in Image](https://github.com/ZhiangChen/target_mapping/wiki/Target-Tracking-in-Image-Coordinate-System)

2. [Target Localization ](https://github.com/ZhiangChen/target_mapping/wiki/Target-Localization-and-Body-Estimation-by-3D-Points)

3. [Coordinate Convetion](https://github.com/ZhiangChen/target_mapping/wiki/Coordinate-Conventions)

#### Related work
RTAB-Map has been used for RGBD mapping in Gazebo simulation, and it also supports stereo camera mapping, which is more applicable outdoors. I also tried [voxblox](https://github.com/ethz-asl/voxblox) as a pointcloud registration tool,  
```
roslaunch target_mapping voxblox_ros.launch
```
However, voxblox is not very efficient in real time. More tests need to be done to figure out the reasons. 