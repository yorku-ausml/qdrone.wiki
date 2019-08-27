We need to setup the following things:
* UWB anchors
* GCS(Ground Control System)
* Drone
* Total station (if we have)

Make sure that we also have insurance.
<br/>


## Prerequisites
Make sure that the following batteries are fully charged.
* Drone batteries (TD47, TD48)
* 5 UWB module batteries
* 110V supply battery (for Wifi router and 24-inches monitor)
* Payload battery (for Intel NUC and UWB receiver module)
* Laptop batteries
<br/>

## 0. Placing GCS
* Place a table and chairs
* Put Wifi router, 24-inches monitor, and GCS laptop on the table, and 110v battery under the table.
<br/>

## 1. UWB anchor setup
### Installing UWB anchors
* Install UWB anchors (Now, we use Unit 100, 101, 102, 103 as UWB anchors.)
* Install anchors with the following configuration and make all the UWB anchors have different height.

  [102][H3] &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [103][H2]

  [100][H1] (0,0) &nbsp;&nbsp;&nbsp; [101][H4] (xxx,0)

  Here, Hx indicates the magnitude of height, and H1<H2<H3<H4.

### Setting operation mode
* Set all the UWB modules (Unit 100, 101, 102, 103) to *ranging* mode.

### Getting positions of the UWB anchors
[Method 1] Using RangeNet
* Run RangeNet auto-survey, and get the positions of the UWB anchors.

[Method 2] Using total station
* Put on laser tag in each UWB anchor, and get the positions of the anchors.
<br/>


## 2. GCS setup
* Turn on Wifi router, 24-inches monitor, and GCS laptop.

### Setting UWB 104 on the drone
* Set UWB 104 to *ranging* mode.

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
  - ACC, GYRO -> Raw Data
  - ALTI -> Data Fusion
<br/>
