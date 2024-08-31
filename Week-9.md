### 28-08-2024 - Changing navigation approach
After numerous attempts, I realized that navigation using the LiDAR co-ordinates will be very inefficient and will cause a lot of inconsistency. This is because the data from the LiDAR Scanner is all 3D so it causes confusions with corners and turns. To eliminate this issue I decided to use laser scan for navigation since it only sends readings in 2D, which will ease the navigation process.   


### 29-08-2024 - Inconsistent readings with /laserscan
The laser scanner is not giving me the readings which reflect front, left and right sides of the robots. By initial troubleshooting it appears that the configuration of the laser sensor on the robot might not be pointing to the correct direction. We modified the data range for front scan to be 85-105, left scan to be 165-175 and right scan 0-10 and printed out the values to see it finally making sense.

