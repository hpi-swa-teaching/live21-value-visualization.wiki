## Abstract
Watches are containers, containing one visualization at a time, which can be chosen at run-time. They are designed to work together with the watches from the [Sandblocks project](https://github.com/tom95/sandblocks). As such, they get the values reported via ```reportValue:``` and pass them to their visualization.

## Screenshots

[[/images/watches.png | alt=screenshot of five RVVWatches within a SystemBrowser]]

## Setup
1. Follow the installation guide from the [README](https://github.com/hpi-swa-teaching/live21-value-visualization#readme)
2. In a workspace run ```SBWatch watchViewClass: RVVWatch```

## Usage
After the setup steps, you can 
- apply a watch to a selected block with ```ctrl + shift + w```
- switch the visualization by right-clicking the watch and selecting a new visualization from the menu

## Insights
- Which visualizations are choosable is determined by two factors:
   1. The visualization must be a (transitive) subclass of RVVVisualization
   2. If there were already reported values, the method ```canHandle:``` returns true for one of them