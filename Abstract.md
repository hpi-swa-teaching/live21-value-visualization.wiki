## Motivation

Live Programming is intended to make programming more accessible and to improve the program comprehension. This is done by means of immediate feedback on the dynamic behavior of a program. Behind these two points is the one core question, which all programmers ask themselves at some time: In which state is my system actually at the moment? We usually have a few tools for that:

## State of the art

Usually, when trying to understand a system's behavior, programmers have three tools: printf, a debugger and watches.

Printf is useful to get an overview of the incoming data including their order. However, printf also has the disadvantage that with a single printf statement only one variable can be displayed. If one wants to observe several variables at the same time, it needs several printf, which must be labeled then again, so that one still knows in which context the output was produced. This quickly becomes confusing. In addition, the output values are visually far from their generation, which does not facilitate understanding either.

A debugger, on the other hand, is good for looking at a precise context. At a certain point in time, all variables and available objects can be viewed. However, since a debugger also involves interrupting the control flow, they are not suitable for getting an overview over time.

Watches try to combine both worlds. They are located directly in the method, showing the live changes of the values. But they also have disadvantages. For example, they usually only show a concrete value and past values are lost. Thus, it is no longer possible in retrospect to understand how the system behaved.

## Problem

Each of the three ways of gaining understanding has its advantages and disadvantages, as well as specific areas of application. However, all these approaches have one thing in common: they only display the data that they can capture. Actual understanding, however, comes only with the interpretation of the data by programmers.

Especially in the domain of numbers, however, there is already a tool to simplify the interpretation of data: Diagrams. The question, then, is to what extent diagrams or other visualizations can be used within the source code to simplify the interpretation of the data generated during a system's runtime.

## Constraints

One way to use visualizations within the context of source code is to put them into watches. This however comes with a few challenges to resolve:
1. How do you deal with limited space?
2. How do you deal with other types of data than numbers?

## Our Approach

We performed an analysis of programmers' needs using a persona to find useful approaches for visualizations. The persona can be found in the [wiki](https://github.com/hpi-swa-teaching/live21-value-visualization/wiki/Persona).

We then examined various existing visualizations to see to what extent they can be used well at small scales. For some, like the [Line chart](https://en.wikipedia.org/wiki/Line_chart) and the [Sparkline](https://en.wikipedia.org/wiki/Sparkline), this is definitely possible.

After that, we sketched various ideas on how to visualize data of certain types. All [sketches](https://github.com/hpi-swa-teaching/live21-value-visualization/wiki/Idea-sketches) as well as [storyboards](https://github.com/hpi-swa-teaching/live21-value-visualization/wiki/Storyboards) are also in the wiki.

We then prototyped some of the visualization ideas. For easy integration into [Sandblocks](https://github.com/tom95/sandblocks), we also developed the [RVVWatch](https://github.com/hpi-swa-teaching/live21-value-visualization/wiki/RVVWatch), which can be placed on a sandblock and displays a user-selected runtime-switchable visualization of the data.

To simplify the detection of correlations in (number-based) data, we also developed the [RVVCorrelationDisplay](https://github.com/hpi-swa-teaching/live21-value-visualization/wiki/RVVCorrelationDisplay). It displays the data of all watches in the world as a line chart. To find the watch belonging to a line chart, we also implemented that the corresponding window is brought to the front when clicking on a line chart.

## Discussion and Limitations

While working on the project, we encountered an underlying problem: In the end, visualizations are good mainly when they are tailored to their data, both in their type and semantics. The type is easy to check, but semantics are more difficult.

For example, a point as a structure can have several meanings. On the one hand, a coordinate in a two-dimensional space can be meant. Then a good visualization is the representation in a two-dimensional space. However, if it is a velocity vector, this is not useful. Here the length of the vector is perhaps rather interesting. This could be displayed in a line chart.

However, since the visualizations are supposed to help recognize the semantics in the first place, the semantics cannot be known beforehand and thus not be used to program visualizations. We have not found a definitive solution to this problem. Instead, we rather try to work around it by offering diverse visualizations from which users can then choose which representation helps them the most.

But even our visualizations have their limits. Above all, we have settled on the domain of numbers for the time being, because this provides a convenient start into the matter. So it remains to deal with other data types, especially nested containers.

## Future Work

In general, it can be said that probably a good way to approach the problem of unknowable semantics is to find a good default and otherwise keep as much configurable as possible. 

This includes to develop a heuristic, which derives from a log, which would be currently a good visualization. In the log would have to be written at least, for which method, on which block in which visualization was used. In addition, the type of incoming data should also be considered.

Configurability could be achieved by outsourcing the preparation of the data, as is currently done in the ```RVVisualization>>makeSnapshotOf:``` method to be adaptable at runtime. One way to do this would be to hook up [Vivide](https://github.com/hpi-swa/vivide). You would put a ```VIPane``` in the ```RVVWatch``` and put a Vivide-script in front of the ```RVVisualization``` which does the reshaping of the data.
