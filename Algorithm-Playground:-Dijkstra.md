# Problem
Dijkstra is a typical one for the problem of:
``` 
'In a map of several cities, find the shortest path from A to B'
```
# Basic idea
The basic idea of Dijkstra is: 
**if the path A->D is the shortest, and B->D is part of it, then B->D must also be the shorted (from B->D).**

So the way is reversal:
- start from A, find connected nodes with shortest dist
- then go on from those nodes, and find their shorted dist to A
- till we reach D, and have also the shortest dist and path to A

# Basic logic
Now we have
- one list of all cities/nodes/vertices
- one list of all roads/edges btwn the connected nodes/cities, including their distances

Then
- for each node, mark the 'distance' var as the 'shortest known distance to init node'
- A.dist == 0 of course, all others has INT_MAX as def
- in each run
  - check the nodes list and pop out the node that has smallest dist var (as 'cur')
  - check the roads list and find its connected nodes, update each one (as 'node') as:
    - check the value of road.dist + cur.dist,
    - if such value < node.dist, update the later with it, also set node.prev = cur, to save the path info for 'shortest path'
    - else do not update, it means that node already checked and has shorter dist/path than current one
    - this node.dist is **'the so far known shortest dist from 'node' to init node thru the cur node'**
- go on till the all nodes in list checked, with each node has .dist value set

Now we can get the shorted dist/path for each node to init node.