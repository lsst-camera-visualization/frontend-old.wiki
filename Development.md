These are the guidelines for code development in the lsst_visualization/frontend repository.

# Table Of Contents
+ [Branches](#branches)
+ [LSST Frontend](#lsst-frontend)
  + [Namespaces](#namespaces)
    + [LSST](#lsst)
    + [LSST.UI](#lsstui)
  + [Files](#files)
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
+ [Terminal](#terminal)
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

***

## Namespaces
This section describes the namespaces used in the LSST frontend.

### LSST
This is our top level namespace. It contains our global `state` variable, which keeps track of various pieces of information. See lsst.js for the definition of LSST.state.

### LSST.UI
This namespace contains anything related to the user interface of the frontend. This includes boxes, viewers, charts, and regions.

***

## Files
This section describes each files' purpose in the LSST frontend.

### box.js
This file contains code related to our UI boxes.  

The classes defined in this file are:
  - **LSST.UI.BoxText**: Helper class to easily display (label, value) data.
  - **LSST.UI.BoxUI**: Helper class that controls the HTML/CSS UI of each box.
  - **LSST.UI.Box**: The main interface to a box. Inherits from `LSST.UI.UIElement`.

Box API:
  - **LSST.UI.Box()**
    - Description: Creates a box and adds it to the main display.
    - Parameters:
      - options [Object]: Describes the box to create.
        - name [String]: The name of this box.
    - Return: The newly created box.
  - **LSST.UI.Box.clear()**
    - Description: Clears the text from this box, and calls the onClear callbacks.
    - Parameters: None.
    - Return: None.
  - **LSST.UI.Box.destroy()**
    - Description: Destroys this box and removes it from the web page.
    - Parameters: None.
    - Return: None.
  - **LSST.UI.Box.onClear()**
    - Description: Adds a one-time callback function to be called when the box is cleared.
    - Parameters:
      - f (Function): The callback function.
    - Return: None.
  - **LSST.UI.Box.maximize()**
    - Description: Maximizes this box.
    - Parameters: None.
    - Return: None.
  - **LSST.UI.Box.minimize()**
    - Description: Minimizes this box.
    - Parameters: None.
    - Return: None.
  - **LSST.UI.Box.setText()**
    - Description: Sets the text of this box.
    - Parameters:
      - textArray [Array]: An array of text entries to display. Each element is displayed on a new line, and can be of type LSST.UI.BoxText, String, or Number.  
There are also special strings, surrounded with colons (':'). The possible special strings are: 
          - line-_type_ (ie :line-solid:)
    - Return: None.
  - **LSST.UI.Box.Deserialize()** (*Static*)
    - Description: Deserializes a byte stream (returned from LSST.UI.Box.Serialize) into a new box.
    - Parameters:
      - s [String]: The byte stream to deserialize.
    - Return: The newly created box.
  - **LSST.UI.Box.Serialize()** (*Static*)
    - Description: Serializes a box to a byte stream.
    - Parameters:
      - box [LSST.UI.Box]: The box to serialize.
    - Return: The serialized byte stream.

***

### chart.js
This file contains code related to our UI charts. The supported charts are: histograms.

The classes defined in this file are:
  - **LSST.UI.Histogram**: The main interface to a histogram. Inherits from `LSST.UI.UIElement`.

Histogram API:
  - **LSST.UI.Histogram.destroy()**
    - Description: Destroys this histogram and removes it from the web page.
    - Parameters: None.
    - Returns: None.
  - **LSST.UI.Histogram.FromJSONFile()**
    - Description: Creates a histogram from a JSON file description.
    - Parameters:
      - file [String]: The filename of the JSON description.
    - Returns: The newly created histogram.
  - **LSST.UI.Histogram.FromJSONString()**
    - Description: Creates a histogram from a JSON formatted string.
    - Parameters:
      - data [String]: The JSON formatted string describing this histogram.
    - Returns: The newly created histogram.
  - **LSST.UI.Histogram.FromObject()**
    - Description: Creates a histogram from a object descriptor.
    - Parameters:
      - desc [Object]: An object describing the histogram.
        - title [String]: The title of the histogram (not required).
        - data [Object]: The data to display in the histogram. See [this firefly histogram example](view-source:http://lsst-camera.slac.stanford.edu/firefly/demo/ffapi-highlevel-charttest.html) on how to format this
    - Returns: The newly created histogram.
  

***

### cmd.js
This file contains all of the command callback functions, as well as terminal initialization.  

All of the possible commands loaded by the terminal are defined in command.json. Each command's callback function must have the same name as the command name. Each command callback is a part of the `cmds` object, which maps command names to callback functions (for instance, cmds['average_pixel'] corresponds to the command 'average_pixel').

***

### lsst.js

***

### region.js

***

### settings.js

***

### state.js

***

### ui.js

***

### utility.js

***

### viewer.js


***

# Terminal
This section describes the code structure for our terminal (jQuery) plugin.

***

# Toolbar
This section describes the code structure for our toolbar plugin.