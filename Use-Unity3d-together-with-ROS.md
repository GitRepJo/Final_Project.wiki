## Use Unity3d together with ROS

### Setup the rossharp rosconnector

Install the Unity3d ROS plugin from the asset store by copying the ROSSharp folder to the assets. Link provided below:
https://github.com/siemens/ros-sharp/tree/master/Unity3D/Assets/RosSharp

Edit > Project Settings > Player>Other Settings > Configuration,
Set Scripting Runtime Version* to .Net 4.x Equivalent.

Create an empty object, referred to as ROSmanager in the following.
Add a ROS Connector Script to the ROSmanager.
Show the ip adress of the OS by opening a console and enter 
`hostname -I`
Put the according ip adress in the ROSmanager ROS connector script >Ros Bridge Server URL 

###  Add custom messages

Add ROS messages by opening the ROSBridgeClient in Unity,
In the ROSBridgeClient optios select autogenerate message ,
This generates a c# message class out of the ROS c++ message type

###  Select the path to the messagefolder of the ROS installation and the required message, for example
`/opt/ros/noetic/share/std_msg/msg/String.msg`

If not already filled in, select the ROS package name for example.
std_msg
Click generate. 

###  !!!!! Mind this issue, New messages are not added by itself
https://github.com/siemens/ros-sharp/issues/366
-> Go to $your-ros2-web-bridge-path/node_modules/rclnodejs/generated/ and delete the folder,
Start the rosbridge again and the custom messages will be added to the new gerenerated messages.


###  Add a custom script

Set up a new script StringToRos.cs in: 
(However, the specific directory of the script is not of relevance)
Assets>RosSharp>Scripts>RosBridgeClient>RosCommunication

Use the namespace RosSharp.RosBridgeClient and inherit UnityPublisher
`namespace RosSharp.RosBridgeClient`
`{`
	`public class StringToROS: UnityPublisher<MessageTypes.Std.String>`
	`{`
	`... CustomCode`
	`}`
`}`
Start the scene with the rosmanager object after launching the roscore and rosbridge in ros