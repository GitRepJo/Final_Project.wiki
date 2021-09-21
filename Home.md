### Welcome to the Final_Project wiki!


The system is realized within the framework supplied by ROS2 in conjunction                               
with Node.js and a virtual environment that is set up in a game engine provided by Unity3d.                                                                              
As a first step a virtual environment is set up in Unity3d. A small vessel                   
that is contained in the virtual environment is equipped with virtual sensors such as             
a Light Detection and Ranging (LIDAR) and an Intertial Measurement Unit (IMU).             
The sensors publish its data with customized messages via Node.js that serves as a          
transition, to ROS2. In ROS2 the distinction between the three subsystems of the                            
Guidance, Navigation and Control (GNC) system is made and the sensor data is         
preprocessed by the navigation subsystem if necessary. 

Please find detailed information in the links provided below                                             

[Convert Height data to Unity3d terrain](https://github.com/GitRepJo/Final_Project/wiki/Height-data-.xyz-data-to-unity3d) 
                                         
[Installing ROS2 and rosbridge](https://github.com/GitRepJo/Final_Project/wiki/Install-ROS2-and-rosbridge)

[Use Unity3d together with ROS2](https://github.com/GitRepJo/Final_Project/wiki/Use-Unity3d-together-with-ROS)

