Welcome to the URDF wiki!

* What is URDF  :  virtual robot description
If you have a real robot and you want to use the ROS infrastructure, you need a virtual description of how the robot is connected and where each of the sensors is in some applications. For example, if you have a camera mounted on the head of the robot, through the virtual robot description (the URDF file ), you can use the TF ROS structure to know exactly where the camera is based by only the joint sensor readings.
It also allows you to represent the robot model inside RVIZ.
* First step : creating the package : `<cd /home/user/catkin_ws/src>` and then `<catkin_create_pkg my_mira_description rospy rviz controller_manager gazebo_ros joint_state_publisher robot_state_publisher>` then 
`cd /home/user/catkin_ws/src/my_mira_description`
`mkdir launch`
`mkdir models`
`mkdir rviz_config`
`mkdir config`
`mkdir urdf`
`mkdir worlds`

*simple Urdf : 
`<?xml version="1.0"?>
<robot name="mira">
    <link name="base_link">
        <visual>
        <origin rpy="0 0 0" xyz="0 0 0"/>
        <geometry>
            <cylinder radius="0.06" length="0.09"/>
        </geometry>
        </visual>
    </link>
  
    <link name="roll_M1_link">
        <visual>
            <origin rpy="0 0 0" xyz="0 0 0"/>
            <geometry>
                <cylinder radius="0.06" length="0.09"/>
            </geometry>
        </visual>
    </link>
    
    <joint name="roll_joint" type="revolute">
        <parent link="base_link"/>
        <child link="roll_M1_link"/>
        <origin xyz="0.0023 0 -0.0005" rpy="0 0 0"/>
        <limit lower="-0.2" upper="0.2" effort="0.1" velocity="0.005"/>
        <axis xyz="1 0 0"/>
    </joint>
  
</robot>
`
*All of the measurements in URDF are in the International Unit System. Therefore, meters for distance, radians for angles, and kilograms for weight.
There are three basic geometry shapes that can be used: box, cylinder, and sphere.
`<cylinder radius="0.06" length="0.09"/>
<box size="0.0005 0.0005 0.0005"/> x-length,y-legth and z-length
<sphere radius="0.06"/>
`

*The main elements to define in a joint are:

Type: there are these types: revolute, continuous, prismatic, fixed, floating, and planar. You can learn more here: http://wiki.ros.org/urdf/XML/joint The joint selection will depend on how the physical model of your robot moves.
Parent and Child: Here is where you set who is connected to your link.
Origin: All of the coordinates and rpy are referenced to the Parent axis, not the child axis.
Limit: This is a very important element, especially when you have to control a robot movement.
Axis: Here you define around which Parent's AXIS the Child link will revolve. This, of course, depends on the type of joint; some of them don't have axis tags because they are irrelevant, such as the fixed joint.
