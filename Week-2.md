### 14th July

### 15th July

### 16th July

### 17th July

Successfully worked out the issue with the code preventing the reading of data from the 3D LiDAR. Since the topic /velodyne_points is publishing messages of type sensor_msgs/LaserScan, we modified the code to handle LaserScan messages. Also modified the code to discard infinite readings from the LiDAR and converted LaserScan to cartesian co-ordinates. Below is a representation of the code.

![Gazeboand3DReading](https://github.com/user-attachments/assets/9899fda5-03e5-427c-b815-1ee0906fb10c)
