### 11-08-2024 - 

### 12-08-2024 - Turn 90 degrees function modification



### 13-08-2024 - Process dying unexpectedly 
The navigation process on Gazebo suddenly quits, and the process dies. A message that the process has died without killing Gazebo deliberately. Initially with searching one of the issues that pops up frequently from others is processing power. Since the device used is a Mac M1 with a virtual machine this seems to be an issue.
Upon further searching, it appears that there are two scripts for navigation running in the launch file which causes the process to be automatically killed. Upon removing the other script from the launch file the process runs smoother.

### 14-08-2024 - Severe deviation
The robot is now moving from spawn to the first wall, and then rotates 90 degrees and then moves with a deviation to the right to hit the wall for no reason. Images below to demonstrate. 

