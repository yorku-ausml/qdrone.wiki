We need to setup the following things:
* UWB stations
* GCS
* Drone
* Total station (if we have)
<br/>


## 0. Prerequisites
Make sure that the following batteries are fully charged.
* Drone batteries (TD47, TD48)
* 5 UWB module batteries
* 110V supply battery (for Wifi router and 24-inches monitor)
* Payload battery (for Intel NUC and UWB receiver module)
* Laptop batteries
<br/>


## 1. UWB station setup
### Installing UWB stations
* Install UWB stations (Now, we use Unit 100, 101, 102, 103 as UWB stations.)
* Make all the UWB stations have different height.
* Install stations with the following configuration:

  [102] &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [103]

  [100] (0,0) &nbsp;&nbsp;&nbsp; [101] (xxx,0)

### Getting positions of the UWB stations
* Run RangeNet auto-survey, and get the positions of the UWB stations.

### Setting operation mode
* Set all the UWB modules (Unit 100, 101, 102, 103, 104) to *ranging* mode.
<br/>


## 2. GCS setup
### Arranging GCS
* Place a table and chairs
* Put Wifi router, 24-inches monitor, and GCS laptop on the table, and 110v battery under the table.
* Turn on Wifi router, 24-inches monitor, and GCS laptop.

### Connecting GCS with Intel NUC (drone payload)
* Turn on **Intel NUC with 24-inches monitor, a keyboard and a mouse**.
* Connect Intel NUC to the Wifi router (through wireless connection).
* Access Intel NUC through VNC viewer of the GCS laptop.
<br/>


## 3. Turning on drone and starting the data logging
* Turn on DJI M100.
* Turn on DJI remote controller.
* Run the ROS packages described in https://github.com/jungwonkang/qdrone_all/tree/master/data_logger_oshawa_exp20180530
<br/>

## Note
For M100, on the right side of the "SDK setting" tab of DJI Assistant 2, set the Data Type of ACC and GYRO to "Raw Data", and ALTI to "Data Fusion". The reason is that the raw data of acc and gyro are part of the /dji_sdk/imu message.
