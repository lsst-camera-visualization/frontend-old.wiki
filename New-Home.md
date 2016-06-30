LSST Camera Visualization commands

We propose the following structure for the commands of LSST Hardware Diagnostic commands. The commands are separated by the following sections.

--------

# Table Of Contents

+ [User Input](New-Home#user-input)
+ [Information Boxes](New-Home#information-boxes)  
+ [Area Selection](New-Home#area-selection)  
+ [Utility Functions](New-Home#utility-functions)  

--------

## User Input
The primary method of user input will be through a terminal window. All commands will use the following syntax:  

`Command param1 param2 param3`  

Where every parameter is separated by one or more spaces. As a result no parameters, names or otherwise, can contain spaces.

_Example Usage:_
`average_pixel box1 ffview rect 200 250 1000 1300`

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
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Remarks:** Names cannot contain spaces, but may contain letters or numbers. The name is case insensitive.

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

### clear_box

--------

## Area Selection

--------

## Utility Functions