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
- **Speed Graph** - A graphical representation of the speed profile of the selected path. The speed graph can be used to edit the speed profile by adding speed keyframe on the graph.

## Layouts

PATH.JERRYIO has multiple layouts that can be selected from the application menu, including the classic layout, the exclusive layout, and the mobile layout. Not all the layouts are available on all window sizes. The most suitable layout will be selected automatically based on the window size of the browser.

The classic layout is the default layout. The exclusive layout is a layout that is designed for users who have a large screen. The exclusive layout is similar to the classic layout, but it has a larger path editor, and all other panels are hidden by default. The mobile layout is a layout that is designed for mobile devices.

![Layouts](img/user-interface-architecture-panels-of-the-exclusive-layout.png)

In the exclusive layout, all panels are hidden by default and can be opened by clicking on the panel icons from the left or right sidebar. All the panels are floating on top of the path editor and listed on the left side or right side, similar to the classic layout.

Although the mobile layout is designed for mobile devices, all the layouts support touch screens and trackpad.

## General Config Accordion

The general config accordion contains all the general configurations for the editor, including all the default settings and custom settings from the format you are using:

![General Config Accordion](img/user-interface-general-config-accordion.png)

- **Format** - The format of the path file. The format can be changed at any time, and the editor can automatically convert the path file to the new format.
- **Unit of Length** - The unit of length used in the editor. All the input fields in the editor are based on this unit. The unit used in the output path file is not related to this setting.
- **Point Density** - The spacing between two waypoints on the path. The point density is based on the unit of length setting. For example, if the unit of length is set to centimeter, then a value of 2 means 2 centimeters.
- **Robot Size** - The size of the robot visualized in the editor. The size is based on the unit of length setting.
- **Robot Visible** - Whether the robot is visible in the editor. After setting this to true, the robot will be visible in the editor when hovering the mouse over the selected path, which allows you to see the robot's position and orientation along the path.
- **Holonomic Drive** - Whether the robot is holonomic. If the robot is holonomic, it can move in any direction without changing its orientation. If the robot is not holonomic, it can only move in the direction it is facing. This is used for robot visualization in the editor only. When this is set to true, the heading of the robot will be referenced to the heading attribute of the end controls in the current segment.

https://github.com/Jerrylum/path.jerryio/assets/12783829/afd3857f-fcf2-4bcd-87ec-d71026199dfb
- **Field Layer** - The field image used in the editor. It can be customized by uploading a new image. See more details in the [Asset Manager](#asset-manager) section.

## Asset Manager

