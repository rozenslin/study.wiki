Let's figure out 'how do we know it's good time to do recursion'!

Let me recall:

**Any time when you need to: 1. split the current data into small pieces 2. do same operations upon each piece 3. stop at some point and gather result to top caller**

Then recursion is the answer!

Tricks:

* split the data
* ensure same operation/func done upon each of them
* a way to record the final result, shared array and/or shared index
Concerns: