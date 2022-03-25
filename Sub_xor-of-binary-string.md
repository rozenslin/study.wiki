# Question is like:
```
// Mary loves binary strings.
// Given a binary string S, she defines the beauty of the string as the bitwise XOR of decimal representations of all substrings of S.
// Find the beauty of string S. Since the answer can be huge, print it modulo 998244353.
// e.q, for s "101", the xor of all substring numbers will be 6
```

# So we need:
- to get the result of an array of same size,  say the int count[n]
- count[i] holds the number of '1's that is at the i-th bit of the final xor of all substring numbers

# How to get such count[]?
## The logic is like
- 