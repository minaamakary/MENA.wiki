# Welcome to my **Autonomous Navigation and Mapping** wiki!

### About

This is a blog dedicated to provide a step by step update to the project from start to finish. 

The wiki will consist of multiple pages providing step by step insight on how the implementation is done from start to finish, with all the challenges faced and steps taken to overcome those challenges.


### Problem Definition
Given a wall, canvas dimension as well as an input image, the robot aims to calculate the size of the wall using a LiDAR Scanner and take interior designing to a heightened level by scaling the image to fit the dimensions of the wall optimizing interior design and saving clients' time. The robot will also suggest potential templates/colors to suit the given environment, that environment given the color of furniture, appliances and other aspects of the room scanned.

### Aims

Create a smart system that analyses the environment and provide art & paint suggestion based on the room ambience and color schemes. 
Allow user input given the robot suggestions do not meet the requirements. 
Paint the wall using a 6 D.O.F. arm. 

### Objectives

* Scan different walls of the room, identify the colors of the furniture and the current lighting scheme in the room. Using the current room analysis, provide the optimum images/patterns to decorate the walls from a given dataset of templates stored within the system.

* Allow the user to upload a customized suggestion and scale the image to fit the wall measurement.

* Translate pixels into co-ordinates on the wall to allow the system to paint the wall in different shades and colours to replicate the image. 

### Evaluation Strategy

Evaluation method would be to capture a final image of the painted wall canvas and compare this to the suggested/input image and check if the images are at least 95% identical.
The system should be able to demonstrate competency to paint a wall in a given time that proves to be time efficient in comparison to wall size scaling (linear).

