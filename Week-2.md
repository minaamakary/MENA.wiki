### 14-07-2024 - Adding 3D LiDAR

Added a 3D LiDAR to the model replacing the 2D Lidar for an effective vertical scan. There seems to be a logical error with the reading. The code is running, the topic is being echoed and displays data but the script doesn't display all the methods in the class created.

### 15-07-2024 - Troubleshooting code



### 16-07-2024 - Literature Review

Worked on the literature review, most of the related works tend to use 3D LiDAR for effective scanning, some works focused on using a vertically moving 2D LiDAR but that could lead to some miscalculations and errors. There are works that combined ultransonic sensors and 2D LiDARs to increase accuracy. Most of the work that was done using 3D LiDARs had limitations would computing power and high cost. 

### 17-07-2024 - Successful 3D LiDAR Readings

Successfully worked out the issue with the code preventing the reading of data from the 3D LiDAR. Since the topic /velodyne_points is publishing messages of type sensor_msgs/LaserScan, we modified the code to handle LaserScan messages. Also modified the code to discard infinite readings from the LiDAR and converted LaserScan to cartesian co-ordinates. Below is a representation of the code.

![Gazeboand3DReading](https://github.com/user-attachments/assets/9899fda5-03e5-427c-b815-1ee0906fb10c)
