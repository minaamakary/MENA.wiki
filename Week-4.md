### 26-07-2024 - Debugging the Rover Launch

Created the rover, but it doesn't display in Gazebo, tried changing pose, size and color but issue still persists.


### 27-07-2024 - Using Turtlebot

After multiple attempts of creating a robot, to be more convenient and time efficient, launching turtlebot and placing a LiDAR on it. 

![Screen Recording 2024-07-27 at 15 32 04](https://github.com/user-attachments/assets/b92cbff6-220d-46f5-838f-09de7cfa63af)

### 28-07-2024 - VLP-16 LiDAR fitting on Turtlebot

After achieving tele-operation successfully, replaced the LiDAR sensor that is on the turtlebot, with VLP-16 LiDAR sensor which was the one configured earlier. This was achieved by modifying the turtlebot3_burger.gazebo.xacro file and replaced the LiDAR configuration with built in on the turtlebot file. Below is a representation of the turtlebot scanning around the room. The next step would be to create a map of the room. 

### 29-07-2024 - Creating a 3D Map

Created a 3D Map of the room
![Image 31-07-2024 at 22 58](https://github.com/user-attachments/assets/fb5982f3-f5f9-4fcb-855e-b282f1fdc637)


### 30-07-2024 - PCD file and next steps (Identifying walls)

The next step would be to identify the number of walls in the room. By detecting corners, and changes in angle, we can identify how many walls are present in the room.