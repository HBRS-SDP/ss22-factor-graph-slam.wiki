# Meeting Notes

# Fifth meeting on May 16th

1. Fill the readme with appropriate content 
2. For toy example what are the function needed for the toy example(from the paper) 

Minimum viable:
1. Gtsam 

- IMU + aruco (data from hand held camera)
- Pose + aruco (data from the robot)

Question:

1. Does the factor represent the joint probability or conditional probability?
2. Does factor graphs directed graph like a bayesian network (does loops possible in factor graphs)?
3. Is the sum product a sampling-based algorithm?


# Fourth meeting on May 9th

* C version of krashkov GitHub link 
* Print and take video of aruco markers 
* Use aruco marker detection tools
* Use youbot for marker detection (record the bag file for camera and tf)
* This is to create the dataset 

* Need to show something on GTSAM 
* Collect the video/bag files on (Camera, TF, cmd_vel)



# Third Meeting on April 25th

* Goal setting for next sprint meeting 
* Retrospection on the past sprint 
* Discussion on GTSAM UML diagram
* Importance of factor graphs 
  - Factor graphs are base tools and SLAM is a forward application
* Discussion on factor graphs
* Factor graphs (Analogy Aluminium profile)
* What is marginal probability?
* What is the sum-product algorithm?
* Create a glossary to understand the factor graph
* Create a list of terms that are not understood
* Goal is landmark-based slam, don't use toy problem
* Understand the GTSAM and implement landmark-based slam
* create a factor graph in GNU GSL from scratch


# Second Meeting on April 11th
* Discussion on Probability theory, Bayes theorem
* DIscussion on Distributions 
* Goal setting for next sprint on April 25th

# First Meeting April 6th

Deebul
* What is the process
* SCRUM 
    * 2 Meetings every week 
    * 1st meeting among developers to discuss what will be done/doing the week [10 in]
        * Meeting will be documented in this wiki
    * 2nd meeting with Deebul [30 min]
    * 3-week sprint meeting [1hr]
        * April 25
        * May 16th
        * June 6th holiday -> June 7th
        * June 27th official ends
        * But obvious I will like to continue
    * Sprint meeting
        * There should be some deliverable before each sprint meeting
        * Then discussion on what went wrong or good 
        * Then discussion on setting a goal for the next sprint
* Experience from old SDP
* How to approach SDP?
* Goal
    * Factor Graph -> Build a library using GNU GSL 
    * SLAM -> Use GTSAM (which has a factor graph) and build a SLAM with markers
    * Deploy on the robot using the camera.
    * If possible do the SLAM with the factor graph build using GNU GSL
* Why Factor graph
    * A basic algorithm(tool) for solving many problems
    * https://twitter.com/AjdDavison/status/1511383584535461895
    * 
* Why SLAM
    *

* What you will learn
    * A very basic and important algorithm of Factor graph
    * Software building experience
    * Using to solve a problem in our case robot 



         