Got such question, found it's small yet elegant...
# Q:
```
Mary loves binary strings.
Given a binary string S, she defines the beauty of the string as the bitwise XOR of decimal representations of all substrings of S.
Find the beauty of string S. Since the answer can be huge, print it modulo 998244353.
Example, for '101', substrs are '1, 0, 1, 10, 101, 01', so final xor result is 6.
```
# Solution
* The way is, for final xor result, we need to know '**how many 1s in each bit'? If even, then such bit is 0, else 1.**
* Then we can calc the final value from it.
* So how to know such 1s number?
  * take s := '101', the final 'bit value array', must be as '**count[3]**', as n=len(s) == 3
  * check s[i=0] == '1'
    * then it can be at bit of 0, 1, ... n-i-1, so **count[0], count[1],... count[n-i-1] must have k = i+1 **
    * the limit of n-i-1 is checked by this: '_so far as there is digit remaining or right side of s[i]_' (1 at 0bit, 10 for 1 at 1bit, 101 for 1 at 2bit..., so final one is n-i-1=2)
    * the value **k* is checked by this: _'how many digits on left of s[i]'_
 * now check s[i=1] == '0', so will not affect result, ignored
 * then s[i=2] == '1', we know count[0]...count[n-2-2=0], so only **count[0] must have k' = i+1=3**
    * here the k' is checked by 'two digits on left of s[2]'
* Then we have this:
``` go
    s := "101"
    c := make([]int, n)

    for i := 0; i < n; i++ {
        if s[i] == '1' {
            // means c[0] ... c[n-i-1] must be i+1
            for j := 0; j <= n-i-1; j++ {
                c[j] = i+1
            }
        }
    }
```