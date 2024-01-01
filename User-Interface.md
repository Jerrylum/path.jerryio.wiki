# User Interface

PATH.JERRYIO has a user interface and layout similar to many other path editors and path planning tools. The editor is divided into three sections: the left section contains the application menu and path tree, the middle section contains the path editor, and the right section contains all the config panels.

![Layouts](img/user-interface-architecture-panels-of-the-classis-layout.png)

## Panels

PATH.JERRYIO comes with a simple and intuitive user interface. The user interface is divided into three sections and each section contains one or more panels. A panel is a container for displaying editor and configuration information. Sometimes, a panel can be expanded or collapsed by clicking on the panel header:

- **Field Canvas** - The main canvas for drawing the paths.
- **General Config Accordion** - The panel for general configurations, for example, which format to use, unit of length, point density, etc.
- **Path Config Accordion** - The panel for path configurations, for example, minimum and maximum speed, etc.
- **Menu Accordion** - The panel for menu items.
- **Path Tree** - A hierarchical representation of the paths and controls in the editor. The path tree can be used to select and edit paths and controls.
- **Speed Graph** - A graphical representation of the speed profile of the selected path. The speed graph can be used to edit the speed profile by adding speed keyframes on the graph.

## Layouts

PATH.JERRYIO has multiple layouts that can be selected from the application menu, including the classic layout, the exclusive layout, and the mobile layout. Not all the layouts are available on all window sizes. The most suitable layout will be selected automatically based on the window size of the browser.

The classic layout is the default layout. The exclusive layout is a layout that is designed for users who have a large screen. The exclusive layout is similar to the classic layout, but it has a larger path editor, and all other panels are hidden by default. The mobile layout is a layout that is designed for mobile devices.

![Layouts](img/user-interface-architecture-panels-of-the-exclusive-layout.png)

In the exclusive layout, all panels are hidden by default and can be opened by clicking on the panel icons from the left or right sidebar. All the panels are floating on top of the path editor and listed on the left side or right side, similar to the classic layout.

Although the mobile layout is designed for mobile devices, all the layouts support touch screens and trackpads.

## General Config Accordion

The General Config Accordion contains all the general configurations for the editor, including all the default settings and additional settings from the format you are using:

![General Config Accordion](img/user-interface-general-config-accordion.png)

- **Format** - The format of the path file. The format can be changed at any time, and the editor can automatically convert the path file to the new format.
- **Unit of Length** - The unit of length used in the editor. All the input fields and information related to coordinates and distances are presented in this unit. The default unit of length is based on the format you are using. For example, the path.jerryio format uses centimeters by default, and the LemLib format uses inches. The unit of length can be changed at any time, and the editor can update all the input fields to adapt to the new unit of length. However, it doesn't affect how the output path file is generated.
- **Point Density** - The spacing between two waypoints on the path. The point density is based on the unit of length setting. For example, if the unit of length is set to centimeter, then a value of 2 means 2 centimeters. It is a [computable input field](#computable-input-field).
- **Robot Size** - The size of the robot visualized in the editor and based on the unit of length setting. The input fields are [computable input fields](#computable-input-field).
- **Robot Visible** - Whether the robot is visible in the editor. After setting this to true, the robot will be visible in the editor when hovering the mouse over the selected path, which allows you to see the robot's position and orientation along the path.
- **Holonomic Drive** - Whether the robot is holonomic. If the robot is holonomic, it can move in any direction without changing its orientation. If the robot is not holonomic, it can only move in the direction it is facing. This is used for robot visualization in the editor only. When this is set to true, the heading of the robot will be referenced to the heading attribute of the end controls in the current segment.

https://github.com/Jerrylum/path.jerryio/assets/12783829/afd3857f-fcf2-4bcd-87ec-d71026199dfb

- **Field Layer** - The field image used in the editor. It can be customized by uploading a new image. See more details in the [Asset Manager](#asset-manager) section.

## Control Accordion

The Control Accordion allows you to inspect and enter the x and y coordinates of the control points. It is only available when exactly one control point is selected. When multiple control points are selected, the input fields are disabled.

![Control Accordion](img/user-interface-control-accordion.png)

In addition, when an end control point is selected, the heading of the end control point can be edited. The heading is the direction in degree.

All input fields in the control accordion are [computable input fields](#computable-input-field). The units are based on the unit of length setting.

## Path Config Accordion

The Path Config Accordion contains all the path configurations, including the minimum and maximum speed, the bent rate applicable range, and additional settings from the format you are using. To learn more about the speed and bent rate, please check out the [Concepts > Bent Rate and Speed Calculation](./Concepts#bent-rate-and-speed-calculation) section.

![Path Config Accordion](img/user-interface-path-config-accordion.png)

## Menu

The menu provides access to all the features of the editor. It is divided into four sections: File, Edit, View, and Help.

![User Interface Menu](img/user-interface-menu.png)

### Open

**Open** opens an existing path file on your computer. After opening the path file, you can use **Save** next time to save the path to the same file.

### Save / Save As

**Save As** brings up a file explorer allowing you to choose the location and name of the path file to save to. Once the file is saved using **Save As**, you can use **Save** next time to save the path to the same file without bringing up the file explorer again.

> :warning: **Save As** and **Save** are not supported on Firefox. They are replaced by **Download As** and **Download**.

### Download / Download As

**Download As** downloads the path file to your computer and prompts you to choose the name of the file every time. **Download** downloads the path file and only prompts you to choose the name of the file the first time. **Download** is different from **Save** as it creates a new file every time.

## Path Tree Accordion

The Path Tree Accordion is a hierarchical representation of the paths and controls in the editor.

![Path Tree Accordion](img/user-interface-path-tree.png)

The path tree can be used to select and edit paths and controls. When a path is selected, the path will be highlighted in the path editor.

![Hovering path in a path tree](img/user-interface-path-tree-hovering-path.png)

![Hovering controls in a path tree](img/user-interface-path-tree-hovering-controls.png)

![Dragging controls in a path tree](img/user-interface-path-tree-dragging.png)


## Computable Input Field

A computable input field is an input field that supports basic math operations and units. It is commonly used in the editor for inputting the point density, robot size, coordinates, and more.

It is very important to understand how the computable input field works: After you press enter, the input field will try to parse the input as a math expression. If the input is a valid math expression, the input field will evaluate the expression and display the result. Otherwise, the input field will display the input as it is.

For example, if the unit of length is set to centimeters and a control point is selected, the x coordinate input field will display the x coordinate of the control point in centimeters. Then:
- If you enter a value of `2` into the input field, the x coordinate of the control point will be updated to `2` centimeter.
- If you enter a value of `2in` into the input field, the x coordinate of the control point will be updated to `5.08` centimeter.
- If you enter a value of `2+3in` into the input field, the x coordinate of the control point will be updated to `7.08` centimeter. In this example, `2` doesn't have a unit, so it defaults to centimeters. `3in` has a unit of inch, so it is converted to centimeters.

The following operations are supported:

| Operation      | Symbol |
| -------------- | ------ |
| Addition       | +      |
| Subtraction    | -      |
| Multiplication | \*     |
| Division       | /      |

The following units are supported:

| Unit        | Symbol |
| ----------- | ------ |
| Millimeters | mm     |
| Centimeters | cm     |
| Meters      | m      |
| Inches      | in     |
| Feet        | ft     |
| Tiles       | t      |

Furthermore, brackets are also supported. For example, `2 * (3+4)` is a valid input. The spacing between the numbers and the operators is optional. For example, `2*(3+4)` is also a valid input.

A computable input field also supports up arrow and down arrow to increment or decrement the value by 1. The increment or decrement amount is based on the unit of length setting.

## Asset Manager
