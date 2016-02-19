lsst-commands


We here propose the following structure for the commands of LSST Hardware Diagnostic commands. The commands are separated by the following section.

--------

## Introduction

Currently the system is comprised of the following part.

+ box → viewing system
+ selection → viewing
+ utilities → functions that we implemented

General notation used

+ the specification will use code block style `command` indicates the command
and `<param>` as parameters. It will also use the following quotation style for further explanation

   > quatation
+ for a `command`, each parameter is separated by space. This has not been settled yet. However, it worth further discussion.
+ inside the commands, we use `<parameter>` indicates the parameter for this commands. For commands that has specific type requirement, `<param: number>` will specify the commands.

--------



## box viewing

###### `create_box <box-id>`
   + Usage:

   > create a new box with the box-id, the box will append to the box list on the right handside of the screen. The title of the box will be the same as the box id
   + parameters:

   > `<box-id>` : used as a refecrence to the box, other commands might take parameter with `<box-id>`
   + noting

   > if the box of the same name already exists, the new box will not be created

   > since the parameter is seperated by space, the box-id shall not contains whitespace.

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
