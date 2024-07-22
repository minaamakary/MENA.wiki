### 14-07-2024 - Adding 3D LiDAR

Added a 3D LiDAR to the model replacing the 2D Lidar for an effective vertical scan. There seems to be a logical error with the reading. The code is running, the topic is being echoed and displays data but the script doesn't display all the methods in the class created.

Below is the representation of the world with the 3D LiDAR installed and running.

<img width="1368" alt="Screenshot 2024-07-17 at 21 36 45" src="https://github.com/user-attachments/assets/6d8acef7-52a3-43ad-978b-a7d5e965a38e">


### 15-07-2024 - Script Debugging

The code seems to have logical errors. Modified the code instead of a class with methods, removing the class and adding independent functions but getting the same exact result. The code runs, the topic /velodyne_points is subscribed, and when it is echoed in the terminal gives results, but the script doesn't. From debugging it seems to be an issue with the arguments in the function because we are passing (pointcloud2, pointcloud_callback)


### 16-07-2024 - Literature Review

Worked on the literature review, most of the related works tend to use 3D LiDAR for effective scanning, some works focused on using a vertically moving 2D LiDAR but that could lead to some miscalculations and errors. There are works that combined ultransonic sensors and 2D LiDARs to increase accuracy. Most of the work that was done using 3D LiDARs had limitations would computing power and high cost. 

### 17-07-2024 - Successful 3D LiDAR Readings

Successfully worked out the issue with the code preventing the reading of data from the 3D LiDAR. Since the topic /velodyne_points is publishing messages of type sensor_msgs/LaserScan, we modified the code to handle LaserScan messages. Also modified the code to discard infinite readings from the LiDAR and converted LaserScan to cartesian co-ordinates. The pointcloud arguments passing through the function was replaced with (LaserScan, laserscan_callback) and the readings are now being displayed. Below is a representation of the result.

![Gazeboand3DReading](https://github.com/user-attachments/assets/9899fda5-03e5-427c-b815-1ee0906fb10c)


### 18-07-2024 - Added read image script 
Added a line to the lidar3Dwall_measurement.py to publish the wall dimensions to a node (wall_dimension node). 
Created a readymade.py script to read an image from the directory and based on the published data on wall dimension node, the script will resize the image to fit the wall. In this testing phase we assume 1 meter = 100 pixels.


### 19-07-2024 - Testing Script
Testing worked in rescaling an image.

