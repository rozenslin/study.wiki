# Problem
Dijkstra is a typical one for the problem of:
``` 
'In a map of several cities, find the shortest path from A to B'
```
# Basic idea
The basic idea of Dijkstra is: 
**if the path A->D is the shortest, and B->D is part of it, then B->D must also be the shorted (from B->D).**
So the way is reversal:
- start from A, update the connected nodes with shorted dist value to A, by the road info
- then go on for unvisted node, udpate their connected nodes same way
- thus go on and on we can always ensure we find the shortest path so far, till the end point D

# Basic logic
Now we have
- one list/map of all cities/nodes/vertices
- one list of all roads/edges btwn the connected nodes/cities, including their distances
Then
- for each node, mark the 'distance' var is the 'shortest distance to init node'
- initNode.dist == 0 of course, all others has INT_MAX value as def
- in each run
-- check and get the node that has smallest dist var from nodes list, and pop out it.
-- check all roads and find current's connected nodes, update each one as:
--- check the value of road.dist + cur.dist,
--- if such value < connected_node.dist, update the later with it
--- this will be **'the so far known shorted dist from such connected node to init node thru the current node'**
--- also setup a ptr to current node, to save the path info for 'shorted path'
- go on till the all nodes in list checked, with each node has .dist value as shorted dist to init one

Now we can get the shorted dist/path for each node to init node.