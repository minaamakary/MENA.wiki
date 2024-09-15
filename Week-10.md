### 09-09-2024 - Debugging major issues

The ultimate issue that each script had to subscribe to the same topics again, which was creating a confusion with the navigation and with data handling. Data handling always affected the navigation and resulted in a deviation with the robot (Turtlebot3_waffle) sometimes even resulting in random movements or movements in circular motion. 

### 13-09-2024 - Creating separate scripts for data handling and Integrating all together 
To overcome issues, I created different scripts to handle the data and then publish it to topics that are later subscri
bed to, to eventually map the data. 

I created a distance_measurement_node.py which computes the distance from a wall using PointCloud2 topic (/velodyne_points), and added a Kalman Filter for noise handling. After the distance is computed, the data is published to a /processed_point_cloud topic. The same way for position and orientation of the robot, I have created a pose_orientation_node.py which computes both angle and position by subscribing to the Odometry topic (/odom), and then publish the computed data to /robot_pose and /robot_yaw. These topics are then subscribed to by the mappingRoom.py and while the robot is navigating the map is created, once we kill the script, the map data is saved into a room_map.pcd file which can be then accessed for analysis. Below is the rqt_tree for visualizing the above description. 

<img width="1395" alt="Screenshot 2024-09-15 at 18 35 36" src="https://github.com/user-attachments/assets/f1259ec5-b851-46d6-ac2c-b81ed3c5eb85">


### 15-09-2024 - Mapping the Room 

![mapping](https://github.com/user-attachments/assets/3458d7a4-ff64-42b9-8aab-e05fef753381)



