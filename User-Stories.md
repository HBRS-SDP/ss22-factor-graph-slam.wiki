
# User Story 1

## Implement Robot motion model using youbot, ROS/ROS2 and gtsam

- Create robot motion model( [Chapter 2 Modeling Robot Motion](https://gtsam.org/tutorials/intro.html) using odom data collected from the youbot running for minimum 30 minutes
- Make a ROS node
- Use gtsam
- Use TF from slam as ground truth
### Extra Ablation study
- compare the gtsam output with the ground truth
- Doing same in simulation 

## Acceptance criteria
- ROS node which accepts the /odom and uses gtsam to build the robot state 
- Comparison between the ground truth and real world
- Live demo on robot
- Dataset collected for 30 min (collect camera only per second or slower)


# User Story 2
## Implement Robot Localization model using youbot and ROS/ROS2, gtsam

- Create robot motion model( [Chapter 3 Robot Localization](https://gtsam.org/tutorials/intro.html) using odom data collected from the youbot running for minimum 30 minutes

Note: The tutorial assumes GPS like input data. Can this be rplaced with aruco marker pose is a big problem.

## Acceptance criteria
- ROS node which accepts the /odom + oservation about the robot pose (gps/aruco marker ??? ) and uses gtsam to localize the robot .
- Live demo on robot
- Dataset collected for 30 min (collect camera only per second or slower)

# User Story 3
## Build Landmark based using youbot and ROS/ROS2, gtsam

- Create landmark slam( [Chapter 5 Landmark based SLAM](https://gtsam.org/tutorials/intro.html)

## Acceptance criteria
- ROS node which accepts the /odom + observation about the aruco marker  and uses gtsam to localize the robot and build map .
- Live demo on robot
- Dataset collected for 30 min (collect camera only per second or slower)


# User Story 4
Implementation of c factor graph 
Details and acceptance criteria please fill 

# User Story 4
Do user story 3 with c based factor graph 
Details and acceptance criteria please fill 

# User story 5
Doing all of the above in simulation created using simulated worlds .
Details and acceptance criteria please fill 