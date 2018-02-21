First of all, you need the "arm_dancing" package*. Just write in console:  

roslaunch  arm_description display.launch model:=`rospack find arm_description`/urdf/arm_description.urdf gui:=true

You will see a shapeless arm, so you need to write in console the type of dancing that you want:

0) full stop app;
1) stop dance;
2) cross dance;
3) circle dance;
4) awesome dance.

Now you would be able to see the perfect simulation.
----------------------------------------------------------------------------------------------------------
*You need to change arm_dancing package if it is the old version. Just add the following lines and only declare one arm
config1.left_topic="left_arm/joint_states";
config1.right_topic="right_arm/joint_states";