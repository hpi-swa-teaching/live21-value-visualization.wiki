## Abstract

The Correlation display is a tool that is supposed to help with recognizing correlations between different [watches](https://github.com/hpi-swa-teaching/live21-value-visualization/wiki/RVVWatch) by drawing a line chart representing each watch's data.

## Screenshot

[[/images/correlation_display.png | alt=a screenshot of the RVVCorrelationDisplay]]

## Usage
- To open it, open a workspace and run ```RVVCorrelationDisplay open```
- [Apply a watch to a block](https://github.com/hpi-swa-teaching/live21-value-visualization/wiki/RVVWatch#usage). When it receives data, a line chart is automatically appended to the ```RVVCorrelationDisplay```. 
- When a line chart in the ```RVVCorrelationDisplay``` is clicked, the corresponding watch is moved to the front.

## Insights
- The correlation display only shows a watch's data, if the watch itself is in the world.
- The watches only report their data to the default ```RVVCorrelationDisplay```.
- Important messages are: ```RVVCorrelationDisplay>>reportValue:ForWatch:```, ```RVVCorrelationDisplay>>watchOutOfWorld```, and ```mouseDown:```
