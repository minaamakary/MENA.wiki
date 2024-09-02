### 28-08-2024 - Changing navigation approach
After numerous attempts, I realized that navigation using the LiDAR co-ordinates will be very inefficient and will cause a lot of inconsistency. This is because the data from the LiDAR Scanner is all 3D so it causes confusions with corners and turns. To eliminate this issue I decided to use laser scan for navigation since it only sends readings in 2D, which will ease the navigation process.   


### 29-08-2024 - Inconsistent readings with /laserscan
The laser scanner is not giving me the readings which reflect front, left and right sides of the robots. By initial troubleshooting it appears that the configuration of the laser sensor on the robot might not be pointing to the correct direction. We modified the data range for front scan to be 85-105, left scan to be 165-175 and right scan 0-10 and printed out the values to see it finally making sense. Also the velodyne lidar was causing a confusion to the laser scan sensor in the robot urdf file although they are two separate tags. Once we removed the LiDAR Scanner, the laser scanner works in an acceptable way. Now the robot moves as long as the wall in front is greater than the threshold distance. 

![gazeboo09-01 at 13 14 37](https://github.com/user-attachments/assets/1e576a80-4e48-4637-bbf1-42e667d89299)


### 30-08-2024 - Localising Turtlebot
We subscribed to /model_states to print the orientation and current location with respect to the map as it moves around. 

![gazeboo09-01 at 13 14 37 2](https://github.com/user-attachments/assets/80ce7e6b-481b-4192-8007-8ecc004e683d)


### 31-08-2024 - Adding LiDAR correctly 
I tried to find out the correct way of adding the lidar, so I cloned a vlp 16 velodyne 3D LiDAR into my workspace, and imported the description file into my turtlebot3 description file. The LiDAR now is recognized with all its physics aspects, which is a new challenge ...

![simulation_fun](https://github.com/user-attachments/assets/3fd2a7d1-0c8c-45c0-abe6-3dbfb1e71b97)

### 01-09-2024 - Changing to Turtlebot3 Waffle
We tried using the turtlebot waffle instead of the burger due to its bigger surface area, assuming it will have more stability when we place the LiDAR and a bit more room for placement. 

PICTURE HERE OF TURTLEBOT WAFFLE NAVIGATION--