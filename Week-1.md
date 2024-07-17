

### 05-07-2024 - Setting up the workspace

Downloaded all the necessary libraries on Parallels Desktop (Virtual Machine - Ubuntu Linux) and successfully created a workspace on visual studio code.

We are running this project on a Mac M1 2020.

### 06-07-2024 - Creating Gazebo world 

Created a neat workspace on ROS with a bedroom containing a bed, a bench and a TV on top of it.
The world seems to run fine, but there are no walls around the room, and the bench, bed and tv are in different locations. 


### 07-07-2024 - Literature review

Downloaded all the necessary research papers, showcasing previous projects that have imnplemented a similar painting robot. 

### 08-07-2024 - Modifying the room (Adding walls)

Modified the room now to have 4 walls and modified the locations of the bench, tv and bed to make the room look more realistic. 
Also added different colors to each wall. While this is not realistic and might not look very appealing, this would be for testing purposes on one room, to see if the machine learning model suggest templates that appeal for each wall color.

Below is a picture of the world created on Gazebo up to date. 

<img width="1435" alt="Screenshot 2024-07-08 at 22 44 38" src="https://github.com/minaamakary/PaintBot/assets/119237248/d0b63c07-696b-48f4-a3ed-299bd505c112">

### 09-07-2024 - Modifying the wall part II - Adding Accessories

Added some accessories in the room but there's an issue with positioning that I am trying to solve. 

### 10-07-2024 - Adding 2D LiDAR

Added a 2D LiDAR to the room. Created a script for reading data from the 2D LiDAR but currently not running.