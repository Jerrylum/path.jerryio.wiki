On the side panel to the left of the field there are various input boxes for controlling points.

<img src="assets/input-boxes.png" width="200">

The units of these boxes are controlled by the units specified by the unit of length box, and the default is set by the path format. For example the path.jerryio format uses centimeters by default, and the LemLib format uses inches.

In addition to basic input, these boxes also support various operations.

For example, you could type
```
22+23
```
into one of the boxes, and it would update to a value of 45.

You can also specify units. If you specify no units, the value defaults to the set unit.

For example, if the units are set to inches:
```
22+3in
```
Results in:
```
29.62
```

The following operations are supported:

| Operation | Symbol |
|------|--------|
| Addition | + |
| Subtraction | - |
| Multiplication | * |
| Division | / |


The following units are supported:

| Unit | Symbol |
|------|--------|
|Millimeters| mm |
|Centimeters| cm |
|Meters| m |
|Inches| in |
|Feet| ft |
|Tiles| t |
