Aho-Corasick is a special algorithm for the 'multiple string patterns match in long text' problem
# The Problem
* given a list of patterns (P1, P2, ... Pk), with total length = **n**
* now search and list all matches of patterns in the input string T which has length = **m**, with small timecost
For example:
``` shell 
  given patterns: in, no, tin, tina, tino, sting,
  input text: stinoin
  then the match result will be like:
  pattern : in occurs at: 3, 6, (of text)
  pattern : no occurs at: 4,
  pattern : tin occurs at: 3,
  pattern : tino occurs at: 4,
```
# Possible solutions
* naive way, directly foreach the P1, P2, ... Pk against the foreach of T, so the time will be **O(n*m)**
* better way, KMP which is linear for one matches one, so the time will be **O(k*m + n)**
* this way, Aho-Corasick, will be better, to have total timecost as **O(n+m+z)**, here z is the number of matches, so this cost only linear time even for very long T (big m)

# The approach
The keypoint of the algorithm is to **create a automaton(finite state machine) thru building a trie from the patterns**, then the search will be just a linear **O(m+)** cost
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
cur := root 
foreach [i, str] in patterns {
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
### It shall be like:
``` shell
         foreach the T over the trie;
              output the matched nodes
              break if hit path end or found not matched nodes
         then restart foreach again for T[1:], then again for T[2:], ...
```
### so the worst case is like one longest path/pattern always matches;
### thus time will be Lmax * (m-Lmax) = **O(Lmax * m)** (suppose m >> Lmax)