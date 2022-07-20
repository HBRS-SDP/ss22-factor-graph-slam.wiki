## Overall Goal

    * Factor Graph -> Build a library using GNU GSL
    * SLAM -> Use GTSAM (which has factor graph) and build a SLAM with markers

# Final goals  

1. Belief propagation in python 
- try networkx for representation

2. Gtsam implemented + ROS node + Real-time or simulation 

3. Video presentation [1hr]

- Factor graph
- Forney style factor graph
- Inferencing methods
- Jupyter notebook for examples 
- Exercises for learning factor graph 

# July 15th Sprint Goal
1. Generate a world in gazebo.
Acceptance criteria:
- World shoud contain aruco markers on the floor.
- Robot should follow a path.
- Robot should Locate the markers.
- Save location of the markers relative to the robot's base on a .CSV file.

2. Create an example forney style factor graph. Acceptance criteria:
- Deliver a python file. 
- Implement some product algorithm. 
- Data structure for forney style factor graph.

3. Plot raw odom data. Acceptance criteria:
- Deliver a python file and graph of data.

4. Implementation of basic examples of GTSAM using /odom data as input. Acceptance criteria:
- Plot the robot trajectory.
 
5. Implement C for the forney style factor graph example. Acceptance criteria:
- Deliver a C file.



# June 15th Sprint Goal
## Backlog for this sprint
1. Make a presentation on Factor graphs 
   - Identify all the algorithms needed 
   - Understand the algorithms needed for our implementation
2. SDP presentation - Midterm (D3) 
3. Learn forney style factor graph (do the [B4 video](https://biaslab.github.io/teaching/bmlip/))
4. GNU GSL library: The functions to be implemented, the algorithms to be implemented. 
    - Acceptance criteria: with a documentation
    - First draft for GNU GSL library
    - Decision to be made: Do we need to continue with building the GNU-GSL library 
5. Gazebo based data collection and aruco and the youbot based data collection
Acceptance criteria:
- Documentation:
- docs => blog mapping from the dellawart paper with GTSAM library  (how to use the collected dataset with GTSAM)
- video => explaining the process of data collection
6. Convert the Krashkov repo to C (for discrete case)
7. Collect a Video of the aruco marker and make a graph as in Factor graph paper![](https://gtsam.org/assets/fg-images/image1.png)

# May 16th Sprint Goal

## Backlog for This Sprint 
1. Make a presentation on Factor graphs 
   - Identify and understand all the algorithms needed
2. Make the SDP presentation (D2)
3. GNU GSL library: The functions to be implemented, the algorithms to be implemented. 
    - Acceptance criteria: with a documentation
    - First draft for GNU GSL library
    - Decision to be made: Do we need to continue with building the GNU-GSL library 
4. GTSAM: Draw the UML Diagram.
    - Acceptance criteria: 
           - C++ - Basic examples, Kalman filter, 2D pose slam and Planar slam with landmarks
           - create a wiki with  all the details 
           - Explain with the wiki to all team members
5. Well formulated UML diagram of classes related to marker-based SLAM
           - Acceptance Criteria: 
                        - Proper UML diagram
                        - First draft for GNU GSL library
6. Why it's difficult to use GTSAM? (Find problems in the GTSAM library)
7. Give a name to the library
8. Create the First draft of TODOs for doing landmark-based SLAM using GTSAM [DONE]
           - Execute the Aruco marker code
9. Draw factor graph for SLAM(Frank dellawart paper) 


# April 25th Sprint Goal

## Backlog for This Sprint 
1. GNU GSL library : The functions to be implements, the algorithms to be implemented . 
    - Done with a documentation
2. GTSAM =? Draw the UML Diagram . Do 1 example .
    - Ipython notebook with  all the detals 