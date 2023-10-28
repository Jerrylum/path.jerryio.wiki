# Custom Field Images

PATH.JERRYIO has support for setting custom field backgrounds with custom sizes. This allows the software to be used with other fields from other robotics competitions, like FRC or FTC.


To change the field image go to the left side of the screen and select the field you want.

![change image](./assets/change-image.png)

The default options are a field for the current VRC game, and a blank field. If you want to create your own field, select the custom option. 
![custom image](./assets/custom-image.png)

Not all fields for all competitions have the same size. PATH.JERRYIO lets you compensate for this by letting you input a height for your field, in millimeters. This should be the real-world size of the field. The width of the field will then be calculated for you.

PATH.JERRYIO will use the real-world dimensions of your image in order to preserve the distance between points. As you switch between images, PATH.JERRYIO will automatically adjust the position of your points based on the dimensions of each image.

PATH.JERRYIO will also remember if a path file was created on a custom field. If you export a path and open it again in an instance of PATH.JERRYIO that doesn't have the custom image, PATH.JERRYIO will request that you install it.

![custom image required](./assets/custom-image-required.png)
