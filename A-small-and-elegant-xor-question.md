Got such question, found it's small yet elegant...
# Q:
```
Mary loves binary strings.
Given a binary string S, she defines the beauty of the string as the bitwise XOR of decimal representations of all substrings of S.
Find the beauty of string S. Since the answer can be huge, print it modulo 998244353.
Example, for '101', substrs are '1, 0, 1, 10, 101, 01', so final xor result is 6.
```
# Solution
## The way is, for final xor result, we need to know '**how many 1s in each bit'? If even, then such bit is 0, else 1.**
## Then we can calc the final value from it.
## So how to know such 1s number?
### 