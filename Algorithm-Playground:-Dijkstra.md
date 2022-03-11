# Problem
Dijkstra is a typical one for the problem of:
``` 
'In a map of several cities, find the shortest path from A to B'
```

Codes in [dij.go](https://github.com/rozenslin/study/blob/main/gopher/src/rozen/dij/dij.go)
# Basic idea
## The basic idea of Dijkstra is: 
**if the path A->D is the shortest, and B->D is part of it, then B->D must also be the shortest (from B->D).**

## So the way is reversal:
- start from A, find connected nodes with shortest dist
- then go on from those nodes, and find their shortest dist to A
- till we reach D, and have also the shortest dist and path to A

# Basic logic
## Now we have
- one list of all cities/nodes/vertices, **size = V**
- one list of all roads/edges btwn the connected nodes/cities, including their distances, **size = E**

## Then the process
- for each node, mark the 'node.dist' var as the **'so far known shortest distance to init node'**
- A.dist == 0 of course, all others has INT_MAX as def
- in each run
  - **I** check the nodes list and pop out the node that has smallest dist var (as 'cur')
  - **II** check the roads list and find its connected nodes, update each one (as 'node') as:
    - check the value of road.dist + cur.dist,
    - if such value < node.dist, update the later with it, also set node.prev = cur, to save the path info for 'shortest path'
    - else do not update, it means that node already checked and has shorter dist/path than current one
- go on till the all nodes in list checked, with each node has .dist value set
## Codes as
``` go
do_dij:
   pq := add_nodes_into_min_prior_queue(nodes) {
       // min prior by node.dist, means shortest dist val to init one
       // init node.dist = 0, others = INT_MAX
   }

   while pq.size() {
         node := pop_out_from_min_prior_queue(pq)
         connected_nodes := get_connected_nodes(node, roads)
         foreach n := connected_nodes {
                 road := get_road(roads, node, n)
                 if node.dist + road.dist < n.dist {
                    // update with shortest known dist from 'n' to init one, store the path info by prev ptr
                    n.dist = node.dist + road.dist
                    n.prev = node
                 }
         }
   }
```
## Now we can get the shortest dist/path for each node to init node.
``` go
print_path('x'):
    node := get_node('x', nodes)
    while node.prev != nil {
        print "current node is node.id, dist to init node is: node.dist"
        node = node.prev
    }
```

# Time
- suppose in real case, **E >> V**
- the prev step **I**, if using the 'minimum priority queue', will have time cost as **LogV**
- the prev step **II**, with worst case of 'each V must check all E', will have time cost as **E**
## So overall, we have time as **O(ELogV)**
