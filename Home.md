# Before Playing Unity-ROS-Bridge
### Import websocket-sharp.dll
1. Open a new Unity project
2. Asset --> Import New Asset

![Import New Asset...](https://github.com/nichinglin/Unity-ROS-Bridge/blob/master/images/import%20New%20Asset....png)

3. Find your websocket-sharp.dll and click Import.

![Add websocket-sharp.dll](https://github.com/nichinglin/Unity-ROS-Bridge/blob/master/images/websocket-sharp.png)

4. Choose your Unity3D working machine and click Apply.

![websocket-sharp Import Settings](https://github.com/nichinglin/Unity-ROS-Bridge/blob/master/images/websocket-sharp%20Import%20Settings.png)

### Drag and drop Assets/ROS_LIB into your project
1. Drag and drop ROS_LIB into Project/Asset

![Drag and drop ROS_LIB](https://github.com/nichinglin/Unity-ROS-Bridge/blob/master/images/ros_lib.PNG)

### Install package for ROS
1. `sudo apt-get install ros-<rosdistro>-rosbridge-server`
2. `roslaunch rosbridge_server rosbridge_websocket.launch`

### You can start playing Unity-ROS-Bridge!