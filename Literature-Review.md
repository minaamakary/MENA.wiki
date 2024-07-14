### Introduction to the problem
The subject we are keen on addressing today lies in the core of interior designing, finding a solution to labor of huge wall paintings in big rooms belonging to offices, industries and regular rooms. The idea addressed today, is having the painting job automated, by a robot who is capable of sensing the room, with all its walls, being able to detect dimensions of the walls and providing templates of color suitable to the design of the room, eventually leading to completion of the walls paint job. 

The topic has not been widely addressed in the market, but there are a few projects that focused on the subject in the previous years. This project can be divided into many sectors, starting with detecting and finding key points in the room, in that case the walls, understanding the ambience of the room from the colors, objects, furnitures etc, to determine suitable templates to suit the room layout, setting up the robot, with an end effector and a reach capable of expanding to higher walls and eventually painting the walls whether it is one color, or a template provided to the robot. 

To divide this project, we chose to focus on the mapping part of the room, and trying to achieve an accurate representation of the room, looking at previous work that has addressed the same issue.


### Previous work and limitations

A lot of projects have effectively used 2D LiDAR technology to simulate the room vertically and horizontally. The challenge here arises in the inability of 2D LiDAR to detect measurements vertically. Most of the papers that approached the problem with this solution, mounted the scanner on a base rover that can allow the scanner to move up and down detecting the whole room. 

The work done by [] and [] emphasizes on the above, that there are limitations with the scanning of 2D LiDARs due to its inability to scan accurately when measuring in 3D planes.  

### Solution

