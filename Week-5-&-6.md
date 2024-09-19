### 01-08-2024 - PCD file issues 
The pcd file shows the room layout but has some noise around the room. This was resolved when clearing the cache. Also the same was with rviz where it was not recognizing the displays added to the config file. 

### 02-08-2024 - Trying turtlebot3_slam 
The turtlebot3 slam runs but the launch file is not recognized in rviz. The turtlebot does not move around. Trying to debug the launch file to understand what might be the issue 


### 05-08-2024 - Creating a script for autonomous navigation 
Created turtlebot_automovement.py 
The file only moves around for a couple of seconds before turning around. This script does not yet recognize walls. 

### 08-08-2024 - Navigation movement
The robot doesn't move the way it should. Using twist command lines move.linear.z = 0.5 doesn't rotate exactly 90 degrees. 


### 10-08-2024 - Turn 90 degrees function
Decided to create a function just for turning 90 degrees. the function would be called whenever there is a wall less then 0.75 meters, to make the rotation. 


### 11-08-2024 - Topic Inconsistencies
The readings we are trying to get from the LiDAR Scanner (PointCloud2) are 3D and 360 degrees. These can be very effective for mapping but for navigation, they are creating limitations with the movement of the robot as it is not handling that data to be suitable for navigation. Instead we are going to use, laser scanner /scan topic which is in 2D to figure out the wall distances for navigation purposes and keep the LiDAR data strictly for mapping the room at a later stage.