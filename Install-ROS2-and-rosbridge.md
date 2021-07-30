To install ros2 follow the instructions on:
https://docs.ros.org/en/foxy/Installation/Ubuntu-Install-Binary.html
The warning that connext is not available... can be fixed with installing the following
sudo apt-get isntall ros-foxy-rmw-connext-cpp

Build the workspace
cd dev_ws
colcon build

Create a new package
cd ~/dev_ws/src
ros2 pkg create --build-type ament_python <packagename>

To install the rosbridge suite follow the Install instructions on 
https://github.com/RobotWebTools/ros2-web-bridge
Mind that the node .js has to be installed
Github repository is saved in the workspace root 
cd dev_ws

Run the websocket with
cd dev_ws/ros2-web-bridge
node bin/rosbridge.js

Set up a custom message
https://docs.ros.org/en/foxy/Tutorials/Custom-ROS2-Interfaces.html


That is not specifically ros related:

install program to view pointcloud .pcd data
sudo apt install pcl-tools
Open a pointcloud .pcd data saved by the lidarsensor script
pcl_viewer -ps 10 <pointcloudfile.pcd>  