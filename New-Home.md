LSST Camera Visualization commands

We propose the following structure for the commands of LSST Hardware Diagnostic commands. The commands are separated by the following sections.

--------

# Table Of Contents

+ [User Input](New-Home#user-input)
+ [Information Boxes](New-Home#information-boxes)  
  + [create_box](New-Home#create_box)
  + [delete_box](New-Home#delete_box)
  + [show_box](New-Home#show_box)
  + [hide_box](New-Home#hide_box)
  + [clear_box](New-Home#clear_box)
+ [Area Selection](New-Home#area-selection)  
  + [Rectangles](New-Home#rectangles)
  + [Circles](New-Home#circles)
+ [Utility Functions](New-Home#utility-functions)  

--------

## User Input
The primary method of user input will be through a terminal window. All commands will use the following syntax:  

`Command param1 param2 param3`  

Where every parameter is separated by one or more spaces. If the parameter requires more than one piece of data, wrap the parameter in parentheses, and separate each datum by a space (See [rectangle area selection](New-Home#rectangles) for example usage).

--------

## Information Boxes
We will use boxes as the main method to display information from various commands to the user. Following are all of the box manipulation commands.

### create_box
Creates a new box for displaying information.  

##### Syntax:
`create_box box_id`

##### Parameters:
_box\_id_  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Type:** String  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Description:** The name of the new box. This will be used as a handle to the box for other commands.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Remarks:** Names cannot contain spaces, but may contain letters or numbers. The name is case insensitive. If a box already exists with this name, this command will do nothing.

========

### delete_box
Deletes an existing information box.  

##### Syntax:
`delete_box box_id`

##### Parameters:
_box\_id_  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Type:** String  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Description:** The name of the box to delete.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Remarks:** If the box does not exist, this command will do nothing.

========

### show_box
Shows a hidden information box.  

##### Syntax:
`show_box box_id`

##### Parameters:
_box\_id_  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Type:** String  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Description:** The name of the box to unhide.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Remarks:** If the box is not hidden, this command will do nothing.

========

### hide_box
Hides an information box.  

##### Syntax:
`hide_box box_id`

##### Parameters:
_box\_id_  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Type:** String  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Description:** The name of the box to hide.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Remarks:** If the box is already hidden, this command will do nothing.

========

### clear_box
Clears all information from a box.  

##### Syntax:
`clear_box box_id`

##### Parameters:
_box\_id_  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Type:** String  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Description:** The name of the box to clear.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Remarks:** If the box does not exist, this command will do nothing.

--------

## Area Selection
Several operations depend on a region to do their calculations, as such, there are two ways to specify an area.

### Rectangles
Rectangles will be specified with the top, left, bottom, and right coordinates, in units of image pixels. The origin (0,0) is the lower left pixel of the image.  

##### Syntax:
`rect top left bottom right`  

_Example Usage:_ `average_pixel box1 ffview (rect 1000 100 50 1000)`

========

### Circles
!!! NOT YET IMPLEMENTED !!!
Circles will be specified with an origin coordinate and a radius, all in units of image pixels. The origin (0,0) is the lower left pixel of the image.

##### Syntax:
`circ originX originY radius`  

_Example Usage:_ `average_pixel box1 ffview (circ 500 550 350)`

--------

## Utility Functions