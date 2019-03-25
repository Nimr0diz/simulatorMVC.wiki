# Dispatcher Utils
This module suppose to contain all the tools and utils the dispatcher use.

## calculate_new_angle
This method calculates the angle the robot should get to depends on its current location and its target location
### args
+ `p_src` (`Point`) - current location
+ `p_dst` (`Point`) - target location
### return
`target_angle` (`float`) - angle in radians

## get_rotation_frames
This method generate the robots separate frames from its current angle and its final angle
### args
+ `old_angle` (`float`) - current angle, in radians
+ `new_angle` (`float`) - target angle, in radians
+ `position` (`Point`) - current location
+ `rotation_speed` (`int`) - in radians per frame
### return
`frames` (`list`) - list of frames with robots current location and angle.
