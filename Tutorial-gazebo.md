Control arms in gazebo:

(In different terminals and use it in order)


`roslaunch rrbot_gazebo rrbot_world.launch`


`roslaunch rrbot_control rrbot_control.launch`


`rostopic pub -1 /rrbot/left/arm_1_joint_position_controller/command std_msgs/Float64 "data: 1.5"`

For more info:
http://gazebosim.org/tutorials/?tut=ros_control