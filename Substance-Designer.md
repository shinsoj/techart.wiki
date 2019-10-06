Basics from Allegorithmic:

* [Substance Designer UI Basics](https://academy.allegorithmic.com/courses/substance-designer-ui-basics/)
* [Substance Designer Getting Started](https://www.youtube.com/playlist?list=PLB0wXHrWAmCwLRTzdb-RxadGk_xBBQKar)


> Substance Designer can be unstable if the paging file (virtual memory) is set with a value too low. It is advised to let the OS handling these settings.

## Getting Started
Create a new material - **Ctrl+N**

**Explorer** - a list of opened projects, you can double-click or drag'n'drop your SBS files here from a folder to open it, the top level (cube) is the substance itself, it can include several graphs and folders with resources or 3d files, if you use substance for baking highpolies. To edit the graph itself, double-click on its name.

**Library** - all nodes in the library, just drag'n'drop the node onto your graph.

Press **Tab** or **Space** to find and add a node by its name.

Pan with **mouse middle button**.

Reset zoom - **Z**.

Fit the view - **F**.

Toggle texture repetition in _2d View_ - **Space**

## Information types
There are two types of information you work with - **color and grayscale**, so there are different nodes for manipulations with color and grayscale.

There are three types of inputs - color (orange), grayscale (gray) and the one that takes either of them (half gray, half orange input).

There are ways to convert one to another - **Gradient map** (to convert to color) and **Grayscale Conversion**. 

The _dot on the input_ tells you that it's the main one, the others will influence it in some way.

## Flow
Duplicate Selection (instantly places the copy at the middle of the viewport) - **Ctrl + D**

Duplicate without links - **Shift + Ctrl + D**

The link (the path going from the output of one node to the input of the other) can be dragged from one output \ input to another by **holding shift** and clicking on the input / output, the link is captured by the mouse.

To _copy the link_ **hold Ctrl** and press on the input.

Switch links - **X**.

To _dock_ one node to another select it and press **D**, you can dock only nodes with none or one input.

## Node size
There are three options of the size (two, if node has no input).

If size of a node is Relative to parent, it takes the size set in graph's Base parameters (this is actually the parent for the nodes, the Parent size parameter is parent for the graph) and multiplies or divides it with a constant you set in the node base parameters, which means that if Parent size = 256, graph Output size = Parent x2 = 512, then node size set to Related to Parent = 512. 

If size of a node is Relative to input, it takes the size of the node that is linked to it's main input and multiplies or divides it with a constant you set in the node base parameters.

If size of a node is Absolute, then you independently set it's resolution.

## Some options
Sometimes you need to disable the tiling, for example in Transformation node, go to Base Parameters, press on the method selection button and choose Absolute, then set the tiling mode to "No Tiling".

