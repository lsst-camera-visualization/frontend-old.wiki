These are the guidelines for code development in the lsst_visualization/frontend repository.

# Table Of Contents
+ [Branches](#branches)
+ [LSST Frontend](#lsst-frontend)
+ [Terminal](#terminal)
  + [box.js](#boxjs)
  + [chart.js](#chartjs)
  + [cmd.js](#cmdjs)
  + [lsst.js](#lsstjs)
  + [region.js](#regionjs)
  + [settings.js](#settingsjs)
  + [state.js](#statejs)
  + [ui.js](#uijs)
  + [utility.js](#utilityjs)
  + [viewer.js](#viewerjs)
+ [Toolbar](#toolbar)

***

# Branches
This section describes the structure of our GitHub branch system.

## Development (default branch) 
This is our main development branch. All finished issues and hotfixes will merged with this branch. This code will be visible on [this web address](http://lsst.cs.illinois.edu:8080/static/index.html).  

**THIS IS NOT A STABLE BRANCH.**
However, this is the most updated branch, and will have all newest features. The main use for this branch will be to test the new features and find bugs. All bugs, feature requests, ideas for design changes, or anything else should be reported [here](https://github.com/lsst-camera-visualization/frontend/issues/new).

## Stable
This branch is our most stable branch. This code will be visible on [this web address](http://lsst.cs.illinois.edu/static/index.html). Being the stable branch does not mean it is bug free, or can't be changed. Any bugs or changes should be reported [here](https://github.com/lsst-camera-visualization/frontend/issues/new).

## Issues
Any branches directly related to an issue should be branched off from the development branch. 
These branches should be created with the following name scheme:  
&nbsp;&nbsp;&nbsp;&nbsp;i/Issue#_SmallDescription  
&nbsp;&nbsp;&nbsp;&nbsp;(ie i/79_DefFontSize)

## Hotfixes
Any branches not directly related to an issue should be branched off from the development branch. 
These branches should be created with the following name scheme:  
&nbsp;&nbsp;&nbsp;&nbsp;h/Description  
&nbsp;&nbsp;&nbsp;&nbsp;(ie h/TerminalSyntaxError)

***

# LSST Frontend
This section describes the code structure of our frontend code.

### box.js

### chart.js

### cmd.js
This file contains all of the command callback functions, as well as terminal initialization.  
All of the possible commands loaded by the terminal are defined in command.json. Each command's callback function must have the same name as the command name. Each command callback is a part of the `cmds` object, which maps command names to callback functions (for instance, cmds['average_pixel'] corresponds to the command 'average_pixel'.

### lsst.js

### region.js

### settings.js

### state.js

### ui.js

### utility.js

### viewer.js


***

# Terminal
This section describes the code structure for our terminal (jQuery) plugin.

***

# Toolbar
This section describes the code structure for our toolbar plugin.