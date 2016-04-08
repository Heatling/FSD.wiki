#Branch explanation:

### Master:
The current accepted best solution

### CompleteBottomUpRings:
Implementation of the original RINGS algorithm with complete descendent counting in stead of only direct children counting when calculating k.

### GreaterThanOneMinusF:
Implementation of a variant of the RINGS algorithm, where finding k is done as follows:
sum(children of first k folders)/sum(total number of children) >= 1- f(k)


The only change from the original algorithm is ">= f(k)" has been changed to ">=1-f(k)"

### WithoutEdges:
Edge drawing is removed except for leaf nodes. Now when a leaf is encountered, the edge to it is drawn in stead of a circle.
To distinguish between files and empty folders, an edge can be used for files and a circle for the folder.


This can be expanded, such that in stead of an actual edge, a thumbnail is used.

### ColoringSwitchingPureColors:
Uses the colors red, green, blue exclusively, switching between them to mark depth.

### ColoringAverageTopDown:
Uses a gradial color change with depth to mark the depth of a node. Primary color can be switched.

### FileHaveOneChild:
Tags with the type 'file' will return 1 for their number of children. This means that files have been given a higher value than folders.