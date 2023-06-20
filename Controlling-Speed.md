# Controlling Speed

Path.jerryio provides a speed graph to show the output speed of the selected path, located underneath the field. Each point on the graph corresponds with a point on the field.

[[/assets/speed-control.png]]

## Setting Max/Min Speed

By default, the only speed control there is minimum and maximum speed. This will cause the robot to move at the same speed throughout the whole path.

## Bent Rate

Bent rate is represented by the gray lines on the speed diagram. By default this does not effect the output speed. Bent rate changes based on the curvature of the path, making the robot slower during sharper curves. In order to get the robot's speed to change based on the bent rate, you will need to create a keyframe.

[[/assets/speed-control-bent-rate.png]]

## Creating Key frames

Creating key frames on the speed graph allows you to change the speed manually. Keyframes cannot cause the speed to go over the minimum or maximum speed. By default, the speed will linearly interpolate between key frames. You can find the commands for interacting with keyframes [here](Keybindings).

## Toggling Keyframes

You can toggle keyframes to change their mode. The two modes are:

linear interpolation between key frames:

[[/assets/speed-control-normal-mode.png]]

linear interpolation interrupted by bent rate curves:

[[/assets/speed-control-bent-rate-mode.png]]
