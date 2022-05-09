# What's btree
Binary tree is a common data struct to do sort/search/store work.
(No interest for the types/defs here for the btrees)
# Operations for btrees
## Build, build the btree from an int array, it's all about recursion...
* normal inorder left<root<right building
  * when hitting new node, create it and add into the tree; else if < root; add to left; else add to right; update the node in any case
  * code like
``` go
// btree, with in-order as left < root <= right
func btree(arr []int) *Node {
    // create root
    root := insert(nil, arr[0])
    for _, v := range arr[1:] {
        // insert from root
        insert(root, v)
    }

    return root
}
func insert(node *Node, v int) *Node {
    // new node
    if node == nil {
        return add_node(v)
    }

    if v < node.val {
        // less, to left
        node.left = insert(node.left, v)
    } else {
        // or to right
        node.right = insert(node.right, v)
    }

    // updated node
    return node
}
```