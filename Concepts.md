# Concepts

## Bézier Spline and Path

PATH.JERRYIO is using bézier spline to form a path. It consists of multiple segments, which are multiple bézier curves connected together, sharing endpoints.

In PATH.JERRYIO, each bézier curve is either a cubic bézier curve or a simple bézier curve. A bézier curve is defined by its control points. A cubic bézier curve has 4 control points, which makes it a "curve". A simple bézier curve has only 2 control points, which makes it a "straight line".

All the control points(purple circle) can be called "Control", but the shared endpoints(big purple circle) of the segments are called "End Control" in order to distinguish them. Only end control points have heading attributes to indicate the target heading of the robot when the robot is at that point.

![Bézier Spline and Path](img/bezier-spline-and-paths-concept.png)

In the above example, there is a path with 2 segments. The first segment is a cubic bézier curve, and the second segment is a simple bézier curve. There are 5 control points in total, and 3 end control points.

- **Path** - A path is a collection of segments. In PATH.JERRYIO, all paths are bézier splines.
- **Segment** - A segment is a bézier curve. It is defined by its control points. In PATH.JERRYIO, a segment can be a cubic bézier curve with 4 control points, or a simple bézier curve with 2 control points.
- **Control Point** - A control point is a point that defines a segment. It is a purple circle in the editor. A control point can be a shared endpoint of multiple segments (a.k.a End Control Point) or a non-shared point in a cubic bézier curve.
- **End Control Point** - An end control point is a control point that is a shared endpoint of multiple segments. It is a big purple circle in the editor. An end control point has a heading attribute to indicate the target heading of the robot when the robot is at that point.
- **Point/Waypoint** - After the path is generated, the path will be sampled into points. A point is a point on the path. It is a green circle in the editor. A point is defined by its position, heading, and speed. The position and heading are calculated from the bézier spline. The speed is calculated from the bent rate. The point density determines the spacing between two points on the path. The point density is based on the unit of length setting. For example, if the unit of length is set to centimeter, then a value of 2 means 2 centimeters. TODO

If you want to know more about bézier curve and spline, please check out these videos by Freya Holmér:
[The Beauty of Bézier Curves](https://youtu.be/aVwxzDHniEw) and [The Continuity of Splines](https://youtu.be/jvPPXbo87ds)

## Field and Coordinate System

PATH.JERRYIO is using the same coordinate system as the VEX V5 GPS (Game Positioning System) Sensor. The field is a 2D plane, Y Axis increases by north, X Axis increases by east, heading in degree starting from north (Y+ Axis) and increasing clockwise. The origin is the center of the field, even if it is a VRC field or a VIQC field.

![Field and Coordinate System](img/field-and-coordinate-concept.png)

A VRC field is 12 feet by 12 feet and each tile is 2 feet by 2 feet. On the other hand, A VIQC field does not have a fixed size. Recently, the VIQC field is 8 feet by 6 feet and each tile is 1 foot by 1 foot. The origin for both fields is the center of the field.

## Format

TODO

## Bent Rate and Speed Calculation

**Speed Keyframe** TODO

**Bent rate** is 2-dimensional curvature measured in rad/mm. Curvature represents how bent the curve is at any given point. If the curve is a straight line, curvature is 0 and bent rate is 0. The larger the curvature, the more tightly bent the curve is. Bent rate is an absolute value. It starts from 0 and goes to ∞.

Bent rate is used to limit the target speed of the robot when the robot is making a turn. If the robot is going straight, it should be able to go at full speed. However, if the robot is making a turn, it has to slow down to make the turn. The tighter the turn, the slower the robot has to go. Bent rate is used to calculate the target speed of the robot when the robot is making a turn.

**Bent Rate Applicable Range** is the range of bent rate values for which bent rate is used to limit the target speed. It is the window for which ben rate is used to limit the target speed. If the bent rate is outside of the Bent Rate Applicable Range, the target speed will be set to the maximum speed.

TODO
