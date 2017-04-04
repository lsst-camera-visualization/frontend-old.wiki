# LSST Camera Visualization User's Guide

Help for developers is [here](https://github.com/lsst-camera-visualization/frontend/wiki/Development).

--------

# Table Of Contents
+ [Introduction](#introduction)
+ [User Input](#user-input)
  + [terminal window](#terminal_window)
  + [Firefly toolbar](#firefly_toolbar)
+ [Information Boxes](#information-boxes)  
  + [clear_box](#clear_box)
  + [create_box](#create_box)
  + [default_box](#default_box)
  + [delete_box](#delete_box)
  + [hide_box](#hide_box)
  + [show_box](#show_box)
+ [Viewers and image display](#viewers-and-image-display)  
  + [create_viewer](#create_viewer)
  + [default_viewer](#default_viewer)
  + [delete_viewer](#delete_viewer)
  + [load_image](#load_image)
+ [update_viewer commands](#update_viewer-commands)
  + [uv_freq](#uv_freq)
  + [uv_load_new](#uv_load_new)
  + [uv_pause](#uv_pause)
  + [uv_resume](#uv_resume)
  + [uv_start](#uv_start)
  + [uv_update](#uv_update)
+ [boundary commands](#boundary-commands)  
  + [hide_boundary](#hide_boundary)  
  + [show_boundary](#show_boundary)
+ [Region Selection](#region-selection)  
  + [Circles](#circles)
  + [Rectangles](#rectangles)
    + [Selection by Coordinates](#selection-by-coordinates)
    + [Selection Through Firefly](#selection-through-firefly)
    + [Hardware Region Name](#hardware-region-name)
+ [Analysis Functions](#analysis-functions)  
  + [average_pixel](#average_pixel)  
  + [hot_pixel](#hot_pixel)  
  + [noise](#noise)
+ [data_display commands](#data_display-commands) 
    + [graph_pixel](#graph_pixel) 
    + [graph_noise](#graph_noise) 
    + [graph_proj](#graph_proj) 
    + [read_mouse](#read_mouse)

--------

# Introduction 

Launch the application by pointing your browser at the appropriate URL.  For the UIUC installation go [here](http://lsst.cs.illinois.edu:8080/static/index.html).  Three boxes will open automatically:<br>
&nbsp;&nbsp;&nbsp;&nbsp;![Image not found](https://github.com/lsst-camera-visualization/frontend/blob/development/images/Startup.jpg)

* An image viewer (named `ffview` by default).  A default Firefly image will automatically be displayed.
* An output box (named `ffbox` by default).  Most command results will appear here.
* A "terminal" (command line interface).

--------

# User Input
There are two ways to enter visualization commands: 
* Via the terminal command line
* Via the Firefly tool bar.
All commands that act on image regions can be entered either way.  Other commands are accessible only via the terminal.

* During command entry, the user may tab through a parameter entry field, and the default value, if there is one, will be used.<br>
Unless changed by the `default_viewer` command, the default viewer is `ffview`.<br>
Unless changed by the `default_box` command, the default box is `ffbox`.<br>
  + If there is only one viewer or box, tabbing will automatically select it.<br>
  + Other, command specific, default parameter values may be added as appropriate (and documented with the command description below).

For every command, if an invalid parameter is entered (*e.g.*, a nonexistent viewer or output box), an error message will be issued.

--------

### terminal_window

All terminal commands use the following syntax:  

`Command parameter1 parameter2 parameter3`  

* Parameters are separated by one or more spaces. 
* Parameters may not contain spaces, except as described below.  Parameters may contain numbers or letters, and are not case sensitive (*e.g.*, "Box" is equivalent to "box").
* If a parameter requires more than one piece of data, wrap the parameter in parentheses, and separate each datum by a space (See [rectangle region selection](Home#rectangles) for example usage).

Terminal window settings ("anchor", "draggable", "always on top", and "Font size") are accessible by clicking the gear icon above the top-right corner of the terminal.  These settings are saved and will persist across sessions.

Previous commands can be recalled via the up-arrow and edited, if desired.

--------

### firefly_toolbar

The Firefly toolbar is activated by clicking on the toolbar selection icon in the upper right of the viewer window.  
&nbsp;&nbsp;![Image not found](https://github.com/lsst-camera-visualization/frontend/blob/development/images/FF_toolbar_activation.jpeg
)
![Image not found](https://github.com/lsst-camera-visualization/frontend/blob/development/images/FF_toolbar.jpeg
)<br>
The tool of interest here is the region selection tool (See [Rectangles](Home#rectangles)).  If one draws a region, the Firefly extended toolbar is activated.  
&nbsp;&nbsp;![Image not found](https://github.com/lsst-camera-visualization/frontend/blob/development/images/FF_secondary_toolbar.jpeg)<br>
The extended toolbar contains some Firefly tools (*e.g.*, zoom to selection) and a `Choose command` button. Clicking this button pops up a list of the visualization commands that can operate on the selected region, with  parameter entry boxes:<br>
&nbsp;&nbsp;![Image not found](https://github.com/lsst-camera-visualization/frontend/blob/development/images/Parameter_entry_window.jpeg)

The command that will be passed to the back end is identical to one entered on the command line.  

===========

# Information Boxes
Boxes display the results from most commands.  Some commands (*e.g.*, [`hot_pixel`](#hot_pixel)) display their results directly in the image viewer.

### clear_box
Clears all information from a box.  

##### Syntax:
&nbsp;&nbsp;`clear_box box_id`

##### Parameters:
_box\_id_  
&nbsp;**Type:** String  
&nbsp;&nbsp;**Description:** The name of the box to clear.  

##### Example Usage:
&nbsp;&nbsp;`clear_box box2`

========

### create_box
Creates a new box for displaying information.  

##### Syntax:
&nbsp;&nbsp;`create_box box_id`

##### Parameters:
_box\_id_  
&nbsp;&nbsp;**Type:** String  
&nbsp;&nbsp;**Description:** The name of the new box.  

##### Example Usage:
`create_box box2`

========

### default_box 
Sets an existing information box to be the default.  

##### Syntax:
&nbsp;&nbsp;`default_box box_id`

##### Parameters:
_box\_id_  
&nbsp;&nbsp;**Type:** String  
&nbsp;&nbsp;**Description:** The name of the box to make the default.  

##### Example Usage:
&nbsp;&nbsp;`default_box box2`

========

### delete_box  
Deletes an existing information box.  
This command can also be executed by clicking on the `X` icon above the box's top-right corner. 

##### Syntax:
&nbsp;&nbsp;`delete_box box_id`

##### Parameters:
_box\_id_  
&nbsp;&nbsp;**Type:** String  
&nbsp;&nbsp;**Description:** The name of the box to delete.  

##### Example Usage:
&nbsp;&nbsp;`delete_box box2`

========

### hide_box

Minimizes (hides) an existing box.  
If the box is already hidden, the command will do nothing.    
This command can also be executed by clicking on the `minimize` icon above the box's top-right corner.

##### Syntax:
&nbsp;&nbsp;`hide_box box_id`

##### Parameters:
_box\_id_  
&nbsp;&nbsp;**Type:** String  
&nbsp;&nbsp;**Description:** The name of the box to hide.

##### Example Usage:
&nbsp;&nbsp;`hide_box box2`

========

### show_box
Maximizes a hidden box (*i.e.*, one that was minimized from [hide_box](Home#hide_box)), or pulls a box to the front of the window (if it's behind other elements).  
If the box is not hidden, the command will do nothing.    
This command can also be executed by clicking on the `maximize` icon above the box's top-right corner.

##### Syntax:
&nbsp;&nbsp;`show_box box_id`

##### Parameters:
_box\_id_  
&nbsp;&nbsp;**Type:** String  
&nbsp;&nbsp;**Description:** The name of the box to unhide.

##### Example Usage:
&nbsp;&nbsp;`show_box box2`

==========

# Viewers and Image Display

### create_viewer
Creates a new viewer for displaying images.  

##### Syntax:
`create_viewer viewer_id`

##### Parameters:
_viewer\_id_  
&nbsp;&nbsp;**Type:** String  
&nbsp;&nbsp;**Description:** The name of the new viewer.  

##### Example Usage:
`create_viewer viewer2`

========

### delete_viewer
Deletes an existing viewer.    

##### Syntax:
&nbsp;&nbsp;`delete_viewer viewer_id`

##### Parameters:
_viewer\_id_  
&nbsp;&nbsp;**Type:** String  
&nbsp;&nbsp;**Description:** The name of the viewer to delete.  

##### Example Usage:
&nbsp;&nbsp;`delete_viewer viewer1`

========

### default_viewer
Set the named viewer as the default.    

##### Syntax:
&nbsp;&nbsp;`default_viewer viewer_id`

##### Parameters:
_viewer\_id_  
&nbsp;&nbsp;**Type:** String  
&nbsp;&nbsp;**Description:** The name of the default viewer.

##### Example Usage:
&nbsp;&nbsp;`default_viewer viewer2`

========

### load_image
displays an image in the specified viewer.    

##### Syntax:
`load_image viewer_id Image_URI`

##### Parameters:
_viewer\_id_  
&nbsp;&nbsp;**Type:** String  
&nbsp;&nbsp;**Description:** The name of the viewer to to use.  

_image\_URI_  
&nbsp;&nbsp;**Type:** String  
&nbsp;&nbsp;**Description:** At this time, only URLs are accepted.  

##### Example Usage:
&nbsp;&nbsp;`load_image viewer2 http://junk.slac.edu/bogus.fits`

========

## update_viewer-commands

The following commands can be used to control the automatic retrieval of images from the Rest Server.  
+ [uv_freq](#uv_freq)
+ [uv_start](#uv_start)
+ [uv_pause](#uv_pause)
+ [uv_resume](#uv_resume)
+ [uv_update](#uv_update)
+ [uv_load_new](#uv_load_new)

========

### uv_freq
Changes the frequency of checking for new images from the Rest Server.  

##### Syntax:
&nbsp;&nbsp;`uv_freq viewer_id time_in_ms`  

##### Parameters:
_viewer\_id_  
&nbsp;&nbsp;**Type:** String  
&nbsp;&nbsp;**Description:** Which viewer to use.      

_time\_in\_ms_  
&nbsp;&nbsp;**Type:** Number  
&nbsp;&nbsp;**Description:** The interval (in milliseconds) between checking for new images.

##### Example Usage:
&nbsp;&nbsp;`uv_freq viewer1 5000`

========

### uv_start
Begins the update viewer cycle for a viewer.  This command is an alias for [uv_resume](#uv_resume).  

##### Syntax:
&nbsp;&nbsp;`uv_start viewer_id`  

##### Parameters:
_viewer\_id_  
&nbsp;&nbsp;**Type:** String  
&nbsp;&nbsp;**Description:** Which viewer to start.  

##### Example Usage:
&nbsp;&nbsp;`uv_start viewer1`

========

### uv_pause
Pauses the automatic retrieval of images from the Rest Server.  

This command can also be issued using the `pause` button displayed at the bottom of the viewer window when the viewer is in the `resume` state.

##### Syntax:
&nbsp;&nbsp;`uv_pause viewer_id`  

##### Parameters:
_viewer\_id_  
&nbsp;&nbsp;**Type:** String  
&nbsp;&nbsp;**Description:** Which viewer to pause.  

##### Example Usage:
&nbsp;&nbsp;`uv_pause viewer2`

========

### uv_resume
Resumes the automatic retrieval of images from the Rest Server.  

This command can also be issued using the `resume` button, which is displayed at the bottom of the viewer window when the viewer is in the `paused` state.

##### Syntax:
&nbsp;&nbsp;`uv_resume viewer_id`  

##### Parameters:
_viewer\_id_  
&nbsp;&nbsp;**Type:** String  
&nbsp;&nbsp;**Description:** Which viewer to use.    

##### Example Usage:
&nbsp;&nbsp;`uv_resume viewer2`

========

### uv_update
Updates the viewer immediately, bypassing the  [`uv_freq`](#uv_freq) interval.  

This command will not interrupt the update timer interval.  See [`uv_freq`](#uv_freq).

##### Syntax:
&nbsp;&nbsp;`uv_update viewer_id`  

##### Parameters:
_viewer\_id_  
&nbsp;&nbsp;**Type:** String  
&nbsp;&nbsp;**Description:** Which viewer to use.      

##### Example Usage:
&nbsp;&nbsp;`uv_update viewer1`

========

### uv_load_new
If the viewer exists, if it is in a `paused` state, and if there is a new image, the specified viewer will display it.  
Otherwise, the command will issue an error message.

** Not yet implemented:**  This command can also be issued using the `load_new` button, located at the bottom of the viewer window.

##### Syntax:
&nbsp;&nbsp;`uv_load_new viewer_id`  

##### Parameters:
_viewer\_id_  
&nbsp;&nbsp;**Type:** String  
&nbsp;&nbsp;**Description:** Which viewer to use.  

##### Example Usage:
&nbsp;&nbsp;`uv_load_new viewer1`

========

## boundary commands  

### show_boundary

Show the amplifiers boundaries of the CCD currently displaying.  See also, `hide_boundary`.  

##### Syntax:
&nbsp;&nbsp;`show_boundary viewer_id`

##### Parameters:
_viewer\_id_  
&nbsp;&nbsp;**Type:** String  
&nbsp;&nbsp;**Description:** Which viewer to analyze.    

##### Example Usage:

&nbsp;&nbsp;`show_boundary viewer2`

========

### hide_boundary

Hide the amplifiers boundaries of the CCD currently displaying.  

##### Syntax:
`hide_boundary viewer_id`

##### Parameters:
_viewer\_id_  
&nbsp;&nbsp;**Type:** String  
&nbsp;&nbsp;**Description:** Which viewer to analyze.  

##### Example Usage:
&nbsp;&nbsp;`hide_boundary viewer2`

========

# Region Selection
Several operations depend on a region to do their calculations, as such, there are two ways to specify a region, as a circle or a rectangle. In both cases, since each requires more than one piece of information, you must wrap the region data in parentheses (See example usage of each).

### Circles
&nbsp;&nbsp;**NOT YET IMPLEMENTED**
Circles will be specified with an origin coordinate and a radius, all in units of image pixels. The origin (0,0) is the lower left pixel of the image.

##### Syntax:
&nbsp;&nbsp;`circ originX originY radius`  

##### Example Usage:
&nbsp;&nbsp;`average_pixel box1 viewer2 (circ 500 550 350)`

========

### Rectangles

#### Selection by Coordinates

Rectangles can be specified with the top, left, bottom, and right coordinates, in units of image pixels. The origin (0,0) is the lower left pixel of the image.  

##### Syntax:
&nbsp;&nbsp;`rect top left bottom right`  

##### Example Usage:
&nbsp;&nbsp;`average_pixel box1 viewer1 (rect 1000 100 50 1000)`
&nbsp;&nbsp;The parentheses are required, because this is a single, multicomponent command parameter.

========

#### Selection Through Firefly
Instead of manually typing in the coordinates, a region can be selected through the Firefly viewer.  

Steps:
  1. Open the extended toolbar in the viewer.  See [Firefly Toolbar](Home#firefly_toolbar).
  2. Select the region selection tool in the extended toolbar.
  3. Draw the region directly on the image, resizing as necessary.<br>
You may now use that region either by: <br>
&nbsp;&nbsp;° Clicking on `Choose Command ...` in the Firefly extended toolbar, or<br>
&nbsp;&nbsp;° Clicking the `Execute command over selected region` button at the bottom of the viewer window<br>
&nbsp;&nbsp;&nbsp;&nbsp;![Image not found](https://github.com/lsst-camera-visualization/frontend/blob/development/images/Execute_command.jpeg
)<br>
&nbsp;&nbsp;&nbsp;&nbsp;and using the command line, specifying the region with the keyword `sel`.  

##### Example command line usage:
&nbsp;&nbsp;`average_pixel box1 ffview sel`  

========

#### Selection by Hardware Region Name

Instead of manually typing in coordinates, the user can specify a hardware region by either of two methods:
  1. Use `read_mouse` to display the names of the hardware regions in the display.<br>
Each amplifier has four hardware regions: "Amp _yx_ data" (no embedded spaces), "Amp _yx_ prescan", "Amp _yx_ postscan", and "Amp _yx_ overscan", where "_yx_" is the amplifier location on the CCD: `00` through `17`.<br>
`shift-clicking` in any of these regions will select it.  `shift-double-clicking` in any of them will select all four (_i.e._, the entire amplifier as a single region).<br>
Any command that takes a region parameter can then use the selected hardware region by entering "sel" as the region parameter.  The currently selected region is shown in the viewer below the image display.
  2. If you already know the name of the desired region, type it on the command line.

##### Example Usage:
&nbsp;&nbsp;`average_pixel box1 ffview Amp01prescan`  
&nbsp;&nbsp;`average_pixel box1 ffview Amp12`  
&nbsp;&nbsp;`graph_pixel   box1 ffview sel`  

========

# Analysis Functions

### average_pixel
Calculates the average pixel value for the region.  

##### Syntax:
&nbsp;&nbsp;`average_pixel box_id viewer_id region`

##### Parameters:
_box\_id_  
&nbsp;&nbsp;**Type:** String  
&nbsp;&nbsp;**Description:** Where to display the result.  

_viewer\_id_  
&nbsp;&nbsp;**Type:** String  
&nbsp;&nbsp;**Description:** Which viewer to analyze.     

_region_  
&nbsp;&nbsp;**Type:** [Region](Home#region-selection)  
&nbsp;&nbsp;**Description:** The region of interest.  

##### Example Usage:
&nbsp;&nbsp;`average_pixel box1 viewer2 (rect 1000 100 50 1000)`

========

### hot_pixel
Marks the pixels above the specified threshold within the specified region.  

##### Syntax:
`hot_pixel viewer_id threshold region`

##### Parameters:
_viewer\_id_  
&nbsp;&nbsp;**Type:** String  
&nbsp;&nbsp;**Description:** Which viewer to analyze.      

_threshold_  
&nbsp;&nbsp;**Type:** Number  
&nbsp;&nbsp;**Description:** The threshold for the pixel to be considered 'hot'.

_region_  
&nbsp;&nbsp;**Type:** [Region](Home#region-selection)  
&nbsp;&nbsp;**Description:** The region to analyze.  

##### Example Usage:
&nbsp;&nbsp;`hot_pixel viewer1 150 (rect 1000 100 50 1000)`

##### Remarks:
* At this time, only 500 pixel locations are displayed. Displaying thousands of hot pixels made debugging difficult.  
* The viewer draws a DS9 "point" (actually a small circle) at each hot pixel location. Performance (but not visual clarity) is acceptable when there are thousands of hot pixels.

========

### noise
Display the pixel noise (square root of the second moment) for the region.  

##### Syntax:
&nbsp;&nbsp;`noise box_id viewer_id region`

##### Parameters:
_box\_id_  
&nbsp;&nbsp;**Type:** String  
&nbsp;&nbsp;**Description:** Where to display the result.  

_viewer\_id_  
&nbsp;&nbsp;**Type:** String  
&nbsp;&nbsp;**Description:** Which viewer to analyze.      

_region_  
&nbsp;&nbsp;**Type:** [Region](Home#region-selection)  
&nbsp;&nbsp;**Description:** The region of interest.  

##### Example Usage:
&nbsp;&nbsp;`noise box1 viewer2 (rect 1000 100 50 1000)`

========

## data_display commands
Graphical and other displays of data (histograms, scatterplots, _etc._).

========
### graph_pixel

Make a histogram of pixel value frequency (for pixel values between `min` and `max`) within a specified region. 
Pixel values outside the `min/max` range are displayed in underflow and overflow bins.
`graph` is implemented using a FireFly function, so the histogram appears in a FireFly popup window, not a user-created box.

##### Syntax:
&nbsp;&nbsp;`graph_pixel viewer_id region nbins min max [log]`  

##### Parameters:
_viewer\_id_  
&nbsp;&nbsp;**Type:** String  
&nbsp;&nbsp;**Description:** Which viewer to analyze.    

_region_  
&nbsp;&nbsp;**Type:** [Region](Home#region-selection)  
&nbsp;&nbsp;**Description:** The image region of interest.  

_nbins_  
&nbsp;&nbsp;**Type:** Number  
&nbsp;&nbsp;**Description:** The number of histogram bins.  

_min_  
&nbsp;&nbsp;**Type:** Number  
&nbsp;&nbsp;**Description:** The minimum pixel value to be included in the plot.  

_max_  
&nbsp;&nbsp;**Type:** Number  
&nbsp;&nbsp;**Description:** The maximum pixel value to be included in the plot.  

_log_ (optional)  
&nbsp;&nbsp;**Type:** String  
&nbsp;&nbsp;**Description:** Choose logarithmic display of the vertical axis. If it is omitted, the display is linear.

##### Example Usage:
&nbsp;&nbsp;`graph_pixel viewer2 (rect 100 100 200 250) 50 0 65535 log`

========
### graph_noise

Make a histogram of pixel noise (square root of the second moment) in the 48 (three per amplifier) overscan regions of a CCD.
`graph` is implemented using a FireFly function, so the histogram appears in a FireFly window, not a user-created box.

##### Syntax:
&nbsp;&nbsp;`graph_noise viewer_id`  

&nbsp;&nbsp;**Remark:** At this time, the command assumes a one-CCD image.  For raft-scale images, more parameters will be needed.

##### Parameters:
_viewer\_id_  
&nbsp;&nbsp;**Type:** String  
&nbsp;&nbsp;**Description:** Which viewer to analyze.    

##### Example Usage:
&nbsp;&nbsp;`graph_noise ffview`

========
### graph_proj

&nbsp;&nbsp;**Remark:** This will become `graph_rows` and  `graph_columns`.

Make a histogram of the average pixel value for each set of rows in a specified region. 
`graph_proj` is implemented using a FireFly function, so the histogram appears in a FireFly window, not a user-created box.

##### Syntax:  
&nbsp;&nbsp;`graph_proj viewer_id region nrowsperbin min max`  

##### Parameters:
_viewer\_id_  
&nbsp;&nbsp;**Type:** String  
&nbsp;&nbsp;**Description:** Which viewer to analyze.    

_region_  
&nbsp;&nbsp;**Type:** [Region](Home#region-selection)  
&nbsp;&nbsp;**Description:** The image region of interest.  

_nrowsperbin_ 
&nbsp;&nbsp;**Type:** Number  
&nbsp;&nbsp;**Description:** The number of pixel rows per histogram bins.  

_min_ 
&nbsp;&nbsp;**Type:** Number  
&nbsp;&nbsp;**Description:** The first row to analyze.  

_max_ 
&nbsp;&nbsp;**Type:** Number  
&nbsp;&nbsp;**Description:** The last row to analyze.  

##### Example Usage:
&nbsp;&nbsp;`graph_proj ffview (rect 100 100 200 250) 2 200 300`

========
### read_mouse

Display, in the specified viewer window (below the image), the (x,y) coordinates of the cursor and the name of the hardware region the cursor is in as it moves within the image.  
**Note:** `read_mouse` automatically invokes `show_boundary`.  
**Note:** Region names can be used as region parameters in command entry.  See [Hardware Region Name](#hardware-region-name) for more detail.

Planned enhancement: 
* Display the CCD number (for raft-scale images).

##### Syntax:
&nbsp;&nbsp;`read_mouse viewer_id`  

##### Parameters:
_viewer\_id_  
&nbsp;&nbsp;**Type:** String  
&nbsp;&nbsp;**Description:** Which viewer to analyze.  

##### Example Usage:
&nbsp;&nbsp;`read_mouse viewer3`