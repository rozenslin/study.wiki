The problem is, even we know clearly how to use queue and stack to do the work.
How to smell 'we shall use stack/queue for the new questions'?
Shall be like this:
* First you need a list of items to foreach and process
* Also you cannot process them in linear way
* If you have to process them in FIFO, then queue, like BFS
* If it's LIFO, then stack, like DFS...

Then question like this, how to smell it as 'stack'...:
```
given a string contains only chars from '{}[]()', output the result as true/false, 
if each open one has matched just after it, true; all else, false
such as '{}[]': true, '}{}' false, '{[}]' false
```
