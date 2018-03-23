## Introduction
This dataset contains sensor data from Time Domain UWB P440 and DJI N1 flight controller in DJI M100.

In order to get the data, we used our custom ROS package in https://github.com/jungwonkang/vai_uav_data_logger

We gathered the data at the Toronto Track and Field Centre on Mar 9 (Fri) 2018, and the data was acquired according to [our experimental plan](https://github.com/yorku-ausml/vai_uav/blob/master/doc/plan_for_experiment20180309/plan_for_experiment20180309.pdf).

For more details of ROS messages provided by DJI N1 flight controller, please visit
  - http://wiki.ros.org/dji_sdk
  - http://wiki.ros.org/dji_sdk/Tutorials

Note that this dataset is **private** so far. The dataset files can be opened with password.
<br/>
<br/>

## Dataset files
You can download bag files or csv files (generated from the bag files).

* [bag files](https://drive.google.com/file/d/1Z_1DWTLFYVyVula999F0B6qPvRs9gXQ7/view?usp=sharing)
* [csv files](https://drive.google.com/file/d/1GzMJIu1mNSM9vIAOM4USonVdSnpoxu_7/view?usp=sharing) 
  (Now, it contains only UWB data.)
  - Two rows are one set of data. The upper row indicates sensor type, and the lower row contains sensor data.
<br/>


The positions of the UWB stations are as follows: (Unit: m)

| Module  |  X      |  Y      |  Z      | 
|:-------:|:-------:|:-------:|:-------:|
| 100     | 0       | 0       | 1.526   |
| 101     | 9.665   | 0       | 1.091   |
| 102     | -0.051  | 10.578  | 1.730   |
| 103     | 9.538   | 10.049  | 1.443   |
<br/>

## Movies
[Hovering 1](https://youtu.be/X7s8vu4Px_g)

[Hovering 2](https://youtu.be/QsItV8wJzAc)

[Simple Path](https://youtu.be/gYQy-bZzrJM)

[Square Path (counterclockwise)](https://youtu.be/5nx3_cUQRXg)

[Square Path (clockwise)](https://youtu.be/AmLsMf1WkNo)
<br/>
<br/>


## Description of dataset files

| Name                    | Duration       | Description                                 |
|:------------------------|:--------------:|:--------------------------------------------|
| 2018-03-09-09-12-25     | 4m 9s (249s)   | hovering around center point (low height)   |
| 2018-03-09-09-20-09     | 4m 5s (245s)   | hovering around center point (low height)   |
| 2018-03-09-09-26-42     | 2m 55s (175s)  | hovering around center point (high height)  |
| 2018-03-09-09-31-07     | 3m 1s (181s)   | line path around center line (low height)   |
| 2018-03-09-09-37-00     | 3m 51s (231s)  | line path around center line (high height)  |
| 2018-03-09-09-44-03     | 4m 44s (284s)  | square path, counter-clockwise (low height) |
| 2018-03-09-09-52-31     | 4m 26s (266s)  | square path, clockwise (low height)         |
<br/>


## ROS Topics in the dataset
| Topic                               | Type                                        |
|:------------------------------------|:--------------------------------------------|
| /dji_sdk/attitude                   | geometry_msgs/QuaternionStamped             |
| /dji_sdk/battery_state              | sensor_msgs/BatteryState                    |
| /dji_sdk/flight_status              | std_msgs/UInt8                              |
| /dji_sdk/gimbal_angle               | geometry_msgs/Vector3Stamped                |
| /dji_sdk/gps_health                 | std_msgs/UInt8                              |
| /dji_sdk/gps_position               | sensor_msgs/NavSatFix                       |
| /dji_sdk/height_above_takeoff       | std_msgs/Float32                            |
| /dji_sdk/imu                        | sensor_msgs/Imu                             |
| /dji_sdk/rc                         | sensor_msgs/Joy                             |
| /dji_sdk/velocity                   | geometry_msgs/Vector3Stamped                |
| /rosout                             | rosgraph_msgs/Log                           |
| /rosout_agg                         | rosgraph_msgs/Log                           |
| /tf                                 | tf2_msgs/TFMessage                          |
| /timedomain_uwb/range               | pkg_timedomain_uwb/msg_timedomain_uwb       |
| /visualization_marker               | visualization_msgs/Marker                   |
