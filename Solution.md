### 1. Room scan:
     A.
     Scan the room next to the D435 real sense 3D camera to study the
     Dimensions of the room and its character, while paying attention to characteristics of the wall such as the ceiling of the room floor
     The room, sockets, lintels, connection point with the wall, power points, and other dimensions, including
     This wall can be uniquely characterized so that it can be identified in the future at the time of the issue
     User information
     It should be noted that the system will need to set the number of waypoints it will want to use
     In them to identify the structure of the room in the future that is to say the more they will be scanned the score so
     The room will be more unique and easy to identify in the future.
     Using existing algorithms in real sense that allow learning about the structure being filmed while
     Use of landmark markers and landmarks.

     B.
     Scanning the pipes: will be done so that we can get the necessary information about the width, width, and depth
     The tube from the camera
     The pipes will be identified:
     Using detection by Canny Algorithm taught in an image processing course so we can
     Identify the ends of the tubes and basically, we can pull the necessary object out of the image.

     Important note :
     The system will need to divide between the characteristics of the room
     - The features of the room such as landmarks and parts that will help identify the room
     The pipes are the same objects that we are supposed to use in the future and are not smooth
     From the identification of the room but the real information that we need to make accessible to the user
### 2. 
     Saving the information from the previous step on separate files in the system so that it can be done
     Use of all parts of the information separately.
### 3. Information analysis from Phase 1, Section B:

     ● Calculate the length, width, and depth of the pipe for each point and point in the pipe     
     Use the real sense API to calculate the depths and latitudes to discover pipes up
     A certain width (minimum 5 cm), and then at a later stage of the project
     We will focus on optimizing the software so that we can identify smaller pipelines such as gas pipelines
     And the like.

### 4. Scan the room when the room is already built and completed:
      ● Gather relevant information for identifying the desired wall.
      Use landmarks to uniquely identify the wall.
      ● Comparison between the walls and attachment to the correct scanned wall in the system (a kind of search within the system
      To find the desired wall)
### 5.Issuing the existing information in the system from stage 1 on the scan from stage 4:
      ● Issuing the information using a picture of the new wall with the markings and pipes from step 1
      ● Issue charts and distances on the existing image.
### 6. A platform for the user:
     As an output to the user, two options are created:
One is pre-marking the drilling area and re-scanning so that when you can support the computer on the use we made we see in a visual option whether it is possible to drill in this area or not
A second option is to mark points on the final image and calculate distances between objects based on the batch of materials in three dimensions.