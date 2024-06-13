# Rosbag reformat
Transfer /velodyne_packets to /velodyne_points:
```
roslaunch velodyne_pointcloud VLP16_points.launch
```
in another terminal, record the data:
```
rosbag record /velodyne_points /imu/data -o name_of_new_bag.bag
```

# Run LIO SAM 6Axis
start lio-sam-6axis docker:
```
docker run -it --net=host --privileged -e DISPLAY=:0 -v ./thesis/catkin_anavs/src/lio-sam-6axis:/ros/src/lio-sam-6axis 70dce5e4d214 /bin/bash
```
other operation:
```
docker start <container id>
docker attach <container id>
docker exec -it <container id> /bin/bash
```
before run `roscore`, source:
```
source /opt/ros/noetic/setup.bash
```

# Run FAST-LIO-SAM
run FAST-LIO in FAST-LIO-SAM
```
roslaunch fast_lio_sam run_fast_lio.launch lidar:=velodyne
```
run FAST-LIO-SAM
```
roslaunch fast_lio_sam run.launch lidar:=velodyne
```
# ROS bag to UBX
run FAST-LIO-SAM or LIO-SAM-6Axis, then record the odometry topic:
```
rosbag record /Odometry -o lidar_odo.bag
```
Replay the lidar_odo.bag, then record the data:
```
./install/lib/ros_ethernet_adapter/anavs_ros_ethernet_server rosslam2padfeeder --source_id 1 --port 6001 --ros_topic_name /Odometry  --writeToFile ./lidar.ubx --fuse_type rel_pose --world_frame_id 0 --gps_week 2311
```
if the LiDAR odometry is not synchronized, then run
```
rosparam set use_sim_time true
rosbag play NAME_OF_BAG.bag --clock
```

# Run ouster-ros

```
docker run -it --network=host cb0a59877ddb roslaunch ouster_ros replay.launch timestamp_mode:=TIME_FROM_ROS_TIME
```

# Run solution converter

```
./BinSolutionConverter -in ./solution.bin -out ./solution.csv
```
filter the solution

output all solutions after the RTK position get fixed for the first time
```
python filter_csv_res_code.py --ifile input.csv --ofile output.csv
```
output solution with RTK position fixed (trajectory may not be continuous)
```
python filter_csv_res_code.py -f --ifile input.csv --ofile output.csv
```
output solution with RTK position and attitude fixed
```
python filter_csv_res_code.py -f -a --ifile input.csv --ofile output.csv
```
