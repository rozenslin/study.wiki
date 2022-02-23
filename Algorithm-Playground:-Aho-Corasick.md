Aho-Corasick is a special algorithm for the 'multiple string patterns match in long text' problem
# Full code at [aho.cpp](https://github.com/rozenslin/study/blob/main/cpp/aho.cpp) or [aho.go](https://github.com/rozenslin/study/blob/main/gopher/src/rozen/aho/aho.go)
Running example as:
```
patterns: in, no, tin, tina, tino, sting,
text: stinoin
pattern : in occurs at: 3, 6,
pattern : no occurs at: 4,
pattern : tin occurs at: 3,
pattern : tino occurs at: 4,
```
Background knowledge of 'automata' (helpful but not requisite to understand such algorithm) : [Cambridge book - Automata](https://www.cambridge.org/core/books/abs/finitestate-techniques/ahocorasick-algorithm/A12DB330C6EED71290F8F32A10207AF9)
# The Problem
* given a list of patterns (P1, P2, ... Pk), with total length = **n**
* now search and list all matches of patterns in the input string T which has length = **m**, with small timecost, running result as prev. shows.

# Possible solutions
* naive way, directly foreach the P1, P2, ... Pk against the foreach of T, so the time will be **O(n*m)**
* better way, [KMP](https://github.com/rozenslin/study/wiki/Algorithm-Playground:-KMP) which is linear for one matches one, so the time will be **O(k*m + n)**
* this way, Aho-Corasick, will be even better, to have total timecost as **O(n+m+z)**, here z is the number of matches, so this costs only linear time even for very long T (big m)

# The approach
The keypoint of the algorithm is to **create an automaton(finite state machine) thru building a trie from the patterns**, then the search will be just a linear **O(m+)** cost

Here will not cover the math. stuff of 'automaton', just understand it as the 'algorithm robot', it has some data structure built from patterns, and upon **any given input, it will have unique finite results**

## First, design the nodes/states for all the chars from patterns
It has diff solution, here we use the linked nodes like:
``` C
struct Node {
   // map to hold all child nodes info, element as {char of child Node, address of child Node}
   map[char]Node* child,
   // see later
   Node* suffix := nil
   Node* output := nil
   // whether this node is pattern ending
   int index := -1
}
```
## Now build the trie from the patterns
Time cost is **O(n)**, basic logic is:
``` go
root := new Node

foreach [i, str] in patterns {
    // note each pattern starts from the root!!
    cur := root
    foreach ch in str {
       // if found such char in trie, follow it
       if cur.child[ch].exists {
          cur = cur.child[ch]
          continue
       }
       // else create a new node and add it
       node := new Node
       cur.child[ch] = node
       cur = node
    }
    // setup index to indicate ending
    cur.index = i
}
```
## Now with the bare trie, what will be the timecost for search match
* The current trie graph is like (simpler example of patterns 'in, tin, tina, string'):
![](https://github.com/rozenslin/study/blob/main/images/aho1.png)
* It shall be like:
``` shell
         foreach the T over the trie;
              output the matched nodes
              break if hit path end or found not matched nodes
         then restart foreach again for T[1:], then again for T[2:], ...
```
* so the worst case is like one longest path/pattern always matches;
* thus time will be Lmax * (m-Lmax) = **O(Lmax * m)** (suppose m >> Lmax)
## How can we improve this by 'avoid restart from root again'
* The situation is, when current path ends/fails, we don't need to always restart from root, since some already got checked
* So we can just jump to the 'longest suffix/substring' of current one, this is called the 'suffix link' in the Node
* The logic of 'decide the suffix link of current node' is:
  * It must be current.(parent node).suffix.(child node) if that node has same char as current one's, or
  * It is current.(parent node).suffix.suffix...(child node) till that node has same char, or
  * Current char cannot be found in any place, so the suffix is root (has to restart from root)
  * **Keypoint is to find the longest suffix of current node, we shall check the longest suffix of parent node, if not check suffix's suffix which is the second longest one, then again and again, until we found that path or not even till root**
  * The graph now as:
![](https://github.com/rozenslin/study/blob/main/images/aho2.png)
  * The logic is like (we need to do breadth-first-search for all nodes, thus thru a FIFO queue to traverse and handle all them):
``` go
    q := new queue
    root.suffix = root
    foreach [k, node] root.child {
        node.suffix = root
        q.push(node)
    }

    while q.size() != 0 {
        cur := q.front()
        q.pop()

        foreach [ch, node] in cur.child {
            // note each child shall check from parent/parent.suffix
            tmp := cur.suffix
            while tmp != root && tmp.child[ch].not exists {
                tmp = tmp.suffix
            }

            if tmp.child[ch].exists {
                node.suffix = tmp.child[ch]
            } else {
                node.suffix = root
            }
            q.push(node)
        }
    }
```
## Another problem
Even with suffix, we still have another problem of
* When traversing the trie and hitting one match, it's possible such pattern have other patterns as substring, this means those patterns are already matched here too
* Without this, we have to start from root for other pattern means the suffix trick does not help at all
* So we need to fix this by one more link in Node, the 'output', this will store the info of 'all other patterns also matched at such step'
* The logic will be
  * The output link of current node must be its suffix link if that suffix is pattern ending, or
  * It shall be that suffix.output, thus either nil or nonnil output link
* The graph now as:
![](https://github.com/rozenslin/study/blob/main/images/aho3.png)
* Back to the prev BFS codes, it shall be like
``` go
    ...
    while q.size() != 0 {
        // get the front node
        cur := q.front()
        q.pop()

        // set the suffix for its children
        foreach [ch, node] in cur.child {
            ...
            q.push(node)
        }

        // set the output itself
        if cur.suffix.index >= 0 {
            cur.output = cur.suffix
        } else {
            cur.output = cur.suffix.output
        }

    }
```
## Conclusion of such trie
* In total, the time cost is O(2n), so the scale is still O(n)
* In terms, we have created the **automaton**, with
  * The 'State' is each Node
  * It has 3 functions:
    * goto: by the node.child, to follow and go on if keeping finding matched chars/Nodes/States
    * suffix/failure: by node.suffix, to jump when current path fails/ends
    * output: by node.output, to output all found matches/States
  * Thus with any input, the traverse time will be just linear **O(m+)**, and the output/States will be **finite**, thus an automaton.

# Here we can do the search
Basically, the linear search logic will be just
* Start from root, if can find next char of T in current.child, 
  * goto that child node
  * if that node is pattern ending, this is a match
  * if that node has output link not nil, need to go that link, add it as a match, then go on for that link's output link for all reached matches
  * then go on for next char
* If next char not find in current.child, 
  * set current as its suffix
  * if still not in its child, go on till reaching root or found in its child
  * if still not found, the go on for next char
  * if found in the end, go on but check current char again
* The codes like:
``` go
   cur := trie root
   foreach [i, ch] in text {
       // if found, follow the child
       if cur.child[ch].exists {
           cur = cur.child[ch]
           if cur.index >= 0 {
              add 'cur.index and i' into match result // this will show pattern[cur.index] occurs at pos i of T
           }
           tmp := cur.output
           while tmp != nil {
               add 'tmp.index and i' into match result 
           }
           continue
       }
        
       // if not found, follow the suffix
       cur = cur.suffix
       while cur != root && cur.child[ch].not exists {
           cur = cur.suffix
       }

       if cur.child[ch].exists {
         --i // need to check current char again in new node
       }
   }
```
## Time conclusion: 
* build trie: O(n), 
* add suffix and output links: O(n), 
* search O (m + z), here z is the number of matches, aka, the jump/check times from the output links, 
* so in total for scalability, we achieved:
## **O(n + m + z)!**
# Improvement for smaller mem usage: 
We can actually use C code to **implement the 3 automaton functions by simply 3 arrays**
``` C
goto:    g[node no.][char] = child node no. // this will show current node number, and the array of (child char and child node address)
failure: f[node no.] = suffix link node no. // this will show suffix link, which node's suffix is which node
output:  o[node no.] = output link node no. // similar, 
```
But it's tricky, and not clearly as the Node.links way.
# Improvement for 'incremental' patterns
As introduced by mathematician Bertrand Meyer, there is also an improvement to, instead of having patterns specified, add new patterns into trie for matching, not covered in such article...