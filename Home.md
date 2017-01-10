# LSST Camera Visualization User's Guide

Help for developers is [here](https://github.com/lsst-camera-visualization/frontend/wiki/Development).

--------

# Table Of Contents

+ [User Input](#user-input)
  + [terminal window](#terminal_window)
  + [Firefly toolbar](#firefly_toolbar)
+ [Information Boxes](#information-boxes)  
  + [clear_box](#clear_box)
  + [create_box](#create_box)
  + [delete_box](#delete_box)
  + [default_box](#default_box)
  + [hide_box](#hide_box)
  + [show_box](#show_box)
+ [Viewers and image display](#viewers-and-image-display)
  + [boundary commands](#boundary-commands)  
    + [hide_boundary](#hide_boundary)  
    + [show_boundary](#show_boundary)  
  + [create_viewer](#create_viewer)
  + [delete_viewer](#delete_viewer)
  + [default_viewer](#default_viewer)
  + [load_image](#load_image)
+ [Area Selection](#area-selection)  
  + [Circles](#circles)
  + [Rectangles](#rectangles)
  + [Selection Through Firefly](#selection-through-firefly)
+ [Utility Functions](#utility-functions)  
  + [average_pixel](#average_pixel)  
  + [hot_pixel](#hot_pixel)  
  + [noise](#noise)  
  + [update_viewer commands](#update_viewer-commands)
    + [uv_freq](#uv_freq)
    + [uv_load_new](#uv_load_new)
    + [uv_pause](#uv_pause)
    + [uv_resume](#uv_resume)
    + [uv_start](#uv_start)
    + [uv_update](#uv_update)
+ [data_display commands](#data_display-commands) 
    + [graph](#graph) 
    + [read_mouse](#read_mouse)

--------

# User Input
There are two ways to enter visualization commands: 
* Via the terminal window command line
* Via the Firefly tool bar.
All commands that act on image regions can be entered either way.  Other commands are accessible only via the terminal.

--------

### terminal_window

All terminal commands use the following syntax:  

`Command parameter1 parameter2 parameter3`  

* Parameters are separated by one or more spaces. 
* Parameters may not contain spaces, except as described below.  Parameters may contain numbers or letters, and are case sensitive (*e.g.*, "Box" is equivalent to "box").
* If a parameter requires more than one piece of data, wrap the parameter in parentheses, and separate each datum by a space (See [rectangle area selection](Home#rectangles) for example usage).
* During command entry, the user may tab through a parameter entry field, and the default value will be used.
 * Unless changed by the `default_viewer` command, the default viewer is `ffview`.
 * Unless changed by the `default_box` command, the default box is `ffbox`.

Terminal window settings ("anchor", "draggable", "always on top", and "Font size") are accessible by clicking the gear icon above the top-right corner of the terminal.  These settings are saved and will persist across sessions.

--------

### firefly_toolbar

If one selects an image region using the Firefly toolbar, a secondary toolbar appears.  It contains some Firefly commands (*e.g.*, zoom to selection) and a "Choose command ..." button. Clicking this button pops up a list of visualization commands.  
* Choosing a command produces a parameter entry window.  The executed command is identical to one entered on the command line.  
* If the user chooses `selected` from the command list, the selected region is passed to the terminal window, where one can specify the desired region on the command line by entering `selected` as the region parameter.

--------

# Information Boxes
We will use boxes as the main method to display information from the various commands to the user. Following are all of the box manipulation commands.

### clear_box
Clears all information from a box.  
If the box does not exist, the command will issue an error message.

##### Syntax:
`clear_box box_id`

##### Parameters:
_box\_id_  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Type:** String  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Description:** The name of the box to clear.  

========

### create_box
Creates a new box for displaying information.  
If a box with this name already exists, the command will issue an error message.

##### Syntax:
`create_box box_id`

##### Parameters:
_box\_id_  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Type:** String  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Description:** The name of the new box.  

========

### delete_box  
Deletes an existing information box.  
If the box does not exist, the command will issue an error message.   
This command can also be executed by clicking on the `X` icon above the box's top-right corner. 

##### Syntax:
`delete_box box_id`

##### Parameters:
_box\_id_  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Type:** String  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Description:** The name of the box to delete.  

========

### default_box 
Sets an existing information box to be the default.  
If the box does not exist, the command will return an error message.

##### Syntax:
`default_box box_id`

##### Parameters:
_box\_id_  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Type:** String  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Description:** The name of the box to make the default.  

========

### hide_box

Minimizes (hides) an existing box.  
If the box is already hidden, the command will do nothing.    
This command can also be executed by clicking on the `minimize` icon above the box's top-right corner.

##### Syntax:
`hide_box box_id`

##### Parameters:
_box\_id_  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Type:** String  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Description:** The name of the box to hide.

========

### show_box
Maximizes a hidden box (*i.e.*, one that was minimized from [hide_box](Home#hide_box)), or pulls a box to the front of the window (if it's behind other elements).  
If the box is not hidden, the command will do nothing.    
If the box does not exist, the command will do issue an error message.
This command can also be executed by clicking on the `maximize` icon above the box's top-right corner.

##### Syntax:
`show_box box_id`

##### Parameters:
_box\_id_  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Type:** String  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Description:** The name of the box to unhide.

========

# Viewers and Image Display

========

### boundary commands

The following commands can be used to display hardware boundaries.  
+ [hide_boundary](Home#hide_boundary)  
+ [show_boundary](Home#show_boundary)  

----------

### show_boundary

Show the amplifiers boundaries of the CCD currently displaying.  See also, `hide_boundary`.  
If the viewer does not exist, the command will issue an error message.

##### Syntax:
`show_boundary viewer_id`

##### Parameters:
_viewer\_id_  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Type:** String  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Description:** Indicates which viewer to analyze.    

##### Example Usage:

`show_boundary ffview`

--------

### hide_boundary

Hide the amplifiers boundaries of the CCD currently displaying.  
If the viewer does not exist, this command will issue an error message.  

##### Syntax:
`hide_boundary viewer_id`

##### Parameters:
_viewer\_id_  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Type:** String  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Description:** Indicates which viewer to analyze.  

##### Example Usage:
`hide_boundary ffview`

========

### create_viewer
Creates a new viewer for displaying images.  

##### Syntax:
`create_viewer viewer_id`

##### Parameters:
_viewer\_id_  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Type:** String  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Description:** The name of the new viewer.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Remark:** If a viewer already exists with this name, this command will issue an error message.

========

### delete_viewer
Deletes an existing viewer.    
If the viewer does not exist, this command will issue an error message.  

##### Syntax:
`delete_viewer viewer_id`

##### Parameters:
_viewer\_id_  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Type:** String  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Description:** The name of the viewer to delete.  

========

### default_viewer
Set the named viewer as the default.    
If the viewer does not exist, this command will return an error message.  

##### Syntax:
`default_viewer viewer_id`

##### Parameters:
_viewer\_id_  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Type:** String  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Description:** The name of the default viewer.

========

### load_image
displays an image in the specified viewer.    
If the viewer does not exist, the command will issue an error message.    
If the image does not exist, the command will issue an error message.  

##### Syntax:
`load_image viewer_id Image_URI`

##### Parameters:
_viewer\_id_  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Type:** String  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Description:** The name of the viewer to to use.  

_image\_URI_  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Type:** String  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Description:** At this time, only URLs are accepted.  

--------

# Area Selection
Several operations depend on a region to do their calculations, as such, there are two ways to specify an area, as a circle or a rectangle. In both cases, since each requires more than one piece of information, you must wrap the region data in parentheses (See example usage of each).

### Circles
!!! NOT YET IMPLEMENTED !!!
Circles will be specified with an origin coordinate and a radius, all in units of image pixels. The origin (0,0) is the lower left pixel of the image.

##### Syntax:
`circ originX originY radius`  

_Example Usage:_ `average_pixel box1 ffview (circ 500 550 350)`

========

### Rectangles
Rectangles will be specified with the top, left, bottom, and right coordinates, in units of image pixels. The origin (0,0) is the lower left pixel of the image.  

##### Syntax:
`rect top left bottom right`  

_Example Usage:_ `average_pixel box1 ffview (rect 1000 100 50 1000)`

========

### Selection Through Firefly
Instead of manually typing in the coordinates, we allow for a region to be selected through the Firefly viewer.  

Steps:
  1. Open the extended toolbar in the viewer.
  2. Enable the area selection tool in the extended toolbar.
  3. Select the region directly on the image, and resize (if necessary).
  4. Click the 'Select Region' button in the viewer toolbar.
  5. You can reference the region by using the keyword `selected` as the region parameter on the command line.  

_Example Usage:_  `average_pixel box1 ffview selected`  

--------

# Utility Functions
For analysis purposes, we provide several utility functions.

### average_pixel
Calculates the average pixel value for the region.  
If the viewer does not exist, the command will issue an error message.  
If the box does not exist, the command will issue an error message.  

##### Syntax:
`average_pixel box_id viewer_id region`

##### Parameters:
_box\_id_  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Type:** String  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Description:** Indicates in which box to display the result.  

_viewer\_id_  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Type:** String  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Description:** Indicates which viewer to analyze.     

_region_  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Type:** [Region](Home#area-selection)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Description:** Indicates the region of interest.  

##### Example Usage:
`average_pixel box1 ffview (rect 1000 100 50 1000)`

========

### noise
Display the pixel noise (square root of the second moment) for the region.  
If the viewer does not exist, the command will issue an error message.  
If the box does not exist, the command will issue an error message.  

##### Syntax:
`noise box_id viewer_id region`

##### Parameters:
_box\_id_  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Type:** String  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Description:** Where to display the result.  

_viewer\_id_  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Type:** String  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Description:** Which viewer to analyze.      

_region_  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Type:** [Region](Home#area-selection)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Description:** Indicates the region of interest.  

##### Example Usage:
`noise box1 ffview (rect 1000 100 50 1000)`

========

### hot_pixel
Marks the pixels above the specified threshold within the specified region.  
If the viewer does not exist, the command will issue an error message.  

##### Syntax:
`hot_pixel viewer_id threshold region`

##### Parameters:
_viewer\_id_  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Type:** String  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Description:** Indicates which viewer to analyze.      

_threshold_  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Type:** Number  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Description:** Indicates the threshold for the pixel to be considered 'hot'.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Remark:** For now the value of this parameter is ignored.  

_region_  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Type:** [Region](Home#area-selection)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Description:** The region to analyze.  

##### Example Usage:
`hot_pixel ffview 150 (rect 1000 100 50 1000)`

##### Remarks:
* At this time, only 500 pixel locations are displayed. Displaying thousands of hot pixels made debugging difficult.  
* The viewer draws a DS9 "point" (actually a small circle) at each hot pixel location. Performance (but not visual clarity) is acceptable when there are thousands of hot pixels.

========

### update_viewer commands
The following commands can be used to modify the retrieval of images from the Rest Server.  
+ [uv_freq](#uv_freq)
+ [uv_load_new](#uv_load_new)
+ [uv_pause](#uv_pause)
+ [uv_resume](#uv_resume)
+ [uv_start](#uv_start)
+ [uv_update](#uv_update)

--------

### uv_freq
Changes the frequency of checking for new images from the Rest Server.  
If the viewer does not exist, the command will issue an error message.

##### Syntax:
`uv_freq viewer_id time_in_millis`  

##### Parameters:
_viewer\_id_  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Type:** String  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Description:** Indicates which viewer to analyze.      

_time\_in\_millis_  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Type:** Number  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Description:** The interval (in milliseconds) between checking for new images.

##### Example Usage:
`uv_freq 10000`

========

### uv_load_new
If there is a new image to display, the specified viewer will display it.
This will happen even if the viewer is currently in a paused state.  
If the viewer does not exist, the command will issue an error message.

##### Syntax:
`uv_load_new viewer_id`  

##### Parameters:
_viewer\_id_  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Type:** String  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Description:** Which viewer to use.  

##### Example Usage:
`uv_load_new ffview`

##### Remarks:
* This command also has a button associated with it, which is displayed underneath the viewer.  
* If there is no new image to retrieve, or the viewer is currently in a resumed state, calling this command will issue an error message.

========

### uv_pause
Pauses the automatic retrieval of images from the Rest Server.

##### Syntax:
`uv_pause viewer_id`  

##### Parameters:
_viewer\_id_  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Type:** String  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Description:** Indicates which viewer to analyze.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Remark:** If the viewer does not exist, this command will issue an error message.    
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Remark:** Unless changed by the `default_viewer` command, the default viewer is named "ffview".  

##### Example Usage:
`uv_pause ffview`

##### Remarks:
* This command also has a button associated with it, which is displayed underneath the viewer.  

========

### uv_resume
Resumes the automatic retrieval of images from the Rest Server.

##### Syntax:
`uv_resume viewer_id`  

##### Parameters:
_viewer\_id_  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Type:** String  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Description:** Indicates which viewer to analyze.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Remark:** If the viewer does not exist, this command will issue an error message.    
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Remark:** Unless changed by the `default_viewer` command, the default viewer is named "ffview".  

##### Example Usage:
`uv_resume ffview`

##### Remarks:
* This command also has a button associated with it, which is displayed underneath the viewer.

========

### uv_start
Begins the update viewer cycle for a viewer.  This command is an alias for `uv_resume`.

##### Syntax:
`uv_start viewer_id`  

##### Parameters:
_viewer\_id_  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Type:** String  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Description:** Indicates which viewer to begin.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Remark:** If the viewer does not exist, this command will issue an error message.    
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Remark:** Unless changed by the `default_viewer` command, the default viewer is named "ffview".  

##### Example Usage:
`uv_start ffview`

========

### uv_update
Updates the viewer immediately, bypassing the uv_freq interval.

##### Syntax:
`uv_update viewer_id`  

##### Parameters:
_viewer\_id_  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Type:** String  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Description:** Indicates which viewer to analyze.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Remark:** If the viewer does not exist, this command will issue an error message.    
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Remark:** Unless changed by the `default_viewer` command, the default viewer is named "ffview".  

##### Example Usage:
`uv_update ffview`

##### Remarks:
* Using this command will not interrupt the timer interval.  See `uv_freq`.

========

### data_display commands
Graphical and other displays of data (histograms, scatterplots, _etc._).

========
### graph

**This command should be renamed to "hist" or "histogram".**

Make a histogram of pixel value frequency (for pixel values between `min` and `max`) within a specified region. 
Pixel values outside the `min/max` range are displayed in underflow and overflow bins.
`graph` is implemented as a FireFly function, so the histogram appears in a FireFly window, not a user-created box.

##### Syntax:
`graph viewer_id region nbins min max`  

##### Parameters:
_viewer\_id_  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Type:** String  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Description:** Indicates which viewer to analyze.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Remark:** If the viewer does not exist, this command will issue an error message.    
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Remark:** Unless changed by the `default_viewer` command, the default viewer is named "ffview".  

_region_  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Type:** [Region](Home#area-selection)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Description:** Indicates the image region of interest.  

_nbins_  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Type:** Number  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Description:** The number of histogram bins.  

_min_  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Type:** Number  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Description:** The minimum pixel value to be included in the plot.  

_max_  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Type:** Number  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Description:** The maximum pixel value to be included in the plot.  

##### Example Usage:
`graph ffview (rect 100 100 200 250) 50 0 65535`

========
### read_mouse

Display the (x,y) coordinates of the cursor as it moves in the the image.  
Display the name of the amplifier segment the cursor is in.
Planned enhancements: 
* Display (if appropriate) the data/overscan region.
* Display the CCD number (within the raft).

##### Syntax:
`read_mouse viewer_id box_id`  

##### Parameters:
_viewer\_id_  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Type:** String  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Description:** Indicates which viewer to analyze.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Remark:** If the viewer does not exist, this command will issue an error message.    
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Remark:** Unless changed by the `default_viewer` command, the default viewer is named "ffview".  

_box\_id_  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Type:** String  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Description:** The name of the box to clear.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Remark:** If the box does not exist, this command will issue an error message.

##### Example Usage:
`read_mouse ffview box1`