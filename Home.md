lsst-commands


We here propose the following structure for the commands of LSST Hardware Diagnostic commands. The commands are separated by the following section.

--------

## Introduction

### Currently the system contains the following parts:

+ Box       → A window on the user's display for viewing images, results of calculations, and other information.
+ Selection → A region of an image that has been selected for analysis or processing.
+ Utilities → Functions that the user can invoke.

### Notation and syntax:

+ Command specification will use code style: `Command` indicates the command and `<param>` its parameter(s). Parameters are separated by spaces, so parameter names may not contain spaces.  Purpose, function, and other description will use blockquote style.  A command specification will therefore look something like this:

###### `Command` `<param1>` `<param2>` …
> This wonderful command solves all our problems.
+ `param1`: What the first parameter means.
+ `param2`: What the second parameter means.

> More discussion.
+ Command syntax may require further discussion.
+ If a parameter has a specific type requirement, use this notation: `<param:number>`.


--------


## Box manipulation

###### `create_box <box-id:text>`
> Creates a new box.  The box will be appended to the box list on the right side of the display. 

> `<box-id:text>` : The name of the box (no spaces).  The name may be used, where appropriate, as a command parameter.  
The name of the box will also be displayed at the top of its window.

> If the box with the specified name already exists, the new box will not be created, and **an error message should be displayed.**


###### `delete_box <box-id>`
   + Usage:

   > delete the box with the <box-id>
   + parameters:

   > `<box-id>` : reference box to be deleted.
   + noting:

   > if the box does not exists, it will do nothing

   > this command is different from hide box, where this commands totally destroy every infomation contained inside the box and the operation is not recoverable.

###### `hide_box <box-id>`
   + Usage:

   > hide the box with the <box-id>
   + parameters:

   > `<box-id>` the referenced box to be deleted.
   + noting:

   > if the box does not exists, it will do nothing

   > this command is different from the delete box. You could show this box by `show_box` command, if you do not need the box anymore, use `delete_box` command.

###### `show_box <box-id>`
   + Usage:

   > show the box with `<box-id>`
   + parameters:

   > <box-id> the referenced box to be visiable again.
   + noting:

   > if the box does not exists, it will do nothing.

   > the commands is the inverse operation of `hide_box`

--------

## selection

### brief

*selection* itself is not command. However, since a lot of analysis involves region specification (for example, compute the `average_value` of a certain region or `second_moment` of certain region), it could be beneficial to standardise how we are going to specify regions.

Thus, if some commands has the parameter `<region>`, it means a series of operation or commands as described below or specified otherwise.

Currently the following regions are what we want to support.

+ rectangle
+ circle

### communication back and forth

Since a lot of the computation will be done in the backend, here are some proposed example of communication scheme. We will use one attribute “region” as an indication.

+ rectangle
```json
{"region": {
   "type": "rectangle",
   "top": 10,
   "bottom": 100,
   "left": 10,
   "right": 100
   }
}
```

+ circle

```json
{"region":{
   "type": "circle",
   "rx": 100,
   "ry": 100,
   "r": 10
   }
}
```

### sub-command


###### `rect <view-id> <top> <bottom> <left> <right>`
   + Usage:

   > specifies the region by four parameters.
   + Parameters:

   > <view-id> : the reference id for firefly view, the default view is called *ffview*

   > <top> : integer, the top boundary in pixel coordinates

   > <bottom> : integer, the bottom boundary in pixel coordinates

   > <left> : integer, the left boundary in pixel coordinates

   > <right> : integer, the right boundary in pixel coordinates
   + noting:

   > This methods right now does not do any out-of-bound check at the moment. Use carefully.

###### `rect <view-id> select`
   + Usage

   > specifies the rectangle region by dragging the mouse and select region.
   + parameters:

   > <view-id> : the reference id for firefly view, the default view is called *ffview*
   + noting

   > The methods will then ask you to use mouse to drag an rectangle area of the region. It will then process the area after that.

###### `circle <view-id> <center-x> <center-y> <radius>`
   + Usage:

   > specifies the region by three parameters.
   + parameters:

   > <view-id> : the reference id for firefly view, the default view is called *ffview*

   > <center-x> : integer, the center x-coordiantes in pixel coordinates.

   > <center-y> : integer, the center y-coordiantes in pixel coordinates.
   + noting:

   > This methods right now does not do any out-of-bound check at the moment. Use carefully.

###### `circle <view-id> select`
   + Usage

   > specifies the rectangle region by dragging the mouse and select region.
   + parameters:

   > <view-id> : the reference id for firefly view, the default view is called *ffview*
   + noting

   > The methods will then ask you to use mouse to drag an circle area of the region. It will then process the area after that.




--------

## utilities

The following section will specifies the commands that is needed for communication.

Since the commands will also go through backend, each command will also contains a proposed communication scheme based on json example.

### hot_pixel

**Command syntax:** `hot_pixel ffview <threshold> rect <xmin ymin xmax ymax>`

> `ffview` is intended to specify the Firefly image window.  For now, it is a placeholder.

> `<threshold>` is the threshold for a pixel to be counted as "hot".

> `rect` denotes that what follows is a rectangular region of interest, specified by the x-y pixel coordinates of diagonally opposite corners.  if `rect` is omitted (and the `x-y` coordinates), the entire image is processed.

**Behavior:**

> The back end code calls a numpy function that returns a list of pixels that equal or exceed `threshold`.

> At this time, (3/24/15) `threshold` is ignored, and the criterion is set to the maximum pixel value, because we are looking at an image with no noise (no "hot" pixels).

> At this time, (3/24/15) only 500 pixel locations are returned to the front end.  Display of thousands of hot pixels maked debugging difficult.

> The front end code draws a DS9 "point" (actually a small circle) at each hot pixel location.  Performance (but not visual clarity) is OK when there are thousands of hot pixels.

### average_pixel

**Command syntax:** `average_pixel <box_name> ffview <xmin ymin xmax ymax>`

> `<box_name>` directs the command output to the specified display box, which must have already been created with the `create_box` command.

> `ffview` is intended to specify the Firefly image identifier.  For now, it is a placeholder.

> `<xmin ymin xmax ymax>` specifies diagonally opposite corners of a rectangular region.  **This command syntax will be updated to be the same as other commands.**

**Behavior:**

> The back end code calculates the average pixel value in the region of interest and returns it to the client.

> The front end code displays the return value in `<box_name>`.