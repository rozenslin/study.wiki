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
* complete btree, means building btree in the order of 'root->left->right' order
  * this means for any arr[i] its left and right node must be arr[2*i+1] and arr[2*i+2] if existing
  * so the insert logic is as:
``` go
func insert(arr []int, node *Node, i int) *Node {
    if i < len(arr) {
        t := new_node(arr[i])

        t.left = insert(arr, t.left,  2*i+1)
        t.right = insert(arr, t.right, 2*i+2)

        // new node
        return t
    }

    // no new node, hit end
    return node
}
```
## Traverse, 3 types, all recursion...
* inorder: left->root->right
   * code as:
``` go
func inorder(node *Node, arr []int, i *int) {
    if node != nil {
        inorder(node.left, arr, i)
        arr[*i] = node.val
        *i++
        inorder(node.right, arr, i)
    }
}
```
* similarly, preorder is root->left->right, postorder is left->right->post
* special case of 'inorder traverse till specific node with value==x'
   * the logic is to get the path from root to that node, we need a FIFO queue to store the nodes found, code as
``` go
// traverse nodes till specified one
func traverse(node *Node, v int, q *list.List) *Node {
    if node != nil {
        left := traverse(node.left, v, q)
        if left != nil {
            q.PushBack(node)
            return left
        }
        if node.val == v {
            q.PushBack(node)
            return node
        }
        right := traverse(node.right, v, q)
        if right != nil {
            q.PushBack(node)
            return right
        }
    }

    return nil
}
```