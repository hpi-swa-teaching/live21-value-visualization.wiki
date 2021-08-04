A visualization's core functionality is centered around a few methods. At first, it assumes, that values are reported using the ```reportValue:``` message. Then, it makes a snapshot of that method in order to avoid reference-copying issues using ```makeSnapshotOf:```. After that, ```updateVisualization``` is called, where the visualization gets drawn based on all reported values. 

In order to create a new visualization, this flow must be adapted to the visualization's needs. On top of that, there are a few methods that need to be adapted in order to make it work with the ```RVVWatch```.

So to create a new visualization, apart from programming it, the following steps are needed to make it work in the context of this project:

1. Create a class that inherits from ```RVVVisualization```.
2. Override methods of the core functionality
   1. On the instance side, override the method ```updateVisualization```. It get called, when a new value was reported to the visualization. Here you should build the visualization.
   2. If you need to modify the receiving of new values, override ```reportValue:``` to fit your needs. However, it should still use ```makeSnapshotOf:``` when storing the reported value into the data collection.
   3. If you need to adapt the incoming data in order to use it in your visualization, override the instance method ```makeSnapshotOf:``` that return data that is usable for the visualization.
3. Override methods that are used by the ```RVVWatch```
   1. On the class side of your visualization, override the method ```canHandle:``` that receives an object and checks whether the visualization can use said object.
   2. On the class side of your visualization, override the method ```visualizationName``` that returns a string that defines how the visualization will be listed when selecting one from the ```RVVWatch```. Make sure, it is not the same as of another visualization.