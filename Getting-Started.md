This document will walk you through a basic Dataspin Analytics SDK integration. It is divided into the following sections:

* Download and Installation
    + Installing the Unity plugin
    + Dataspin Analytics SDK and the Unity
* Basic Requests and handling responses


***

##Download and Installation

Download `Dataspin.unitypackage` here:

[Dataspin-Unity-Plugin.unitypackage](https://github.com/Precel/Dataspin_2.0-Unity-Plugin/archive/master.zip)

By downloading Dataspin Analytics SDK, you agree to our Developer Terms of Use.

###Installing the Unity plugin

If you've downloaded the entire Dataspin Analytics SDK Unity plugin via a direct download or via github, you'll see the following directory structure:

![Dataspin Unitypackage](http://i62.tinypic.com/2s9973k.png)

When you import that package, make sure every item is checked before you click "Import" on the bottom right.

`Note: If you don't need examples you can remove/don't import following folders:`
+ /uGUI/
+ /Plugins/UI/
+ /Dataspin/Example/

***

###Dataspin Analytics SDK and the Unity

After these files have been imported into your project, you need to drag and drop `Dataspin/DataspinManager.prefab` into the Hierarchy of your game's first scene in the Unity IDE as shown in the image below:

![Dataspin Project View](http://i57.tinypic.com/2lvl9gi.png)

Select DataspinManager prefab in Hierarchy, take a look at the Inspector, and set the parameters on the prefab for the `DataspinManager.cs` script. 