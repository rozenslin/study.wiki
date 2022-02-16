# Problem
KMP is a classic algorithm for the problem like this:
```
Given a text T, len = m, and a pattern P, len = n, now find all the matches of P in T.
```
Running example as:
```
text:		ADAABAACAADAABAABA
pattern:	AABA
lps: 	[0]: 0, [1]: 1, [2]: 0, [3]: 1,

pattern matches at: 	5, 14, 17
```

# Solution
Again, the naive way, the time will be **O(n*m)**

## KMP improvement
In KMP, the main improvement is: anytime when we need to '**restart the matching' either the current P[i] != T[j] or P ending already reached**,
we don't need to always start from P[0], instead based on our knowledge of P, we can directly start **from P[x > 0]**, like such example:
```
index   0123456
T:	AABAABA
P:	AABA
```
- we got first match of P in T ending at T[3]
- now we need to try new match, instead of 'normal back and one step forward', aka, start from P[0], as P[0] vs T[1]
- we can 'drift right' more directly starting from P[1] vs T[4], since from P content, we already know this
-- starting from P[0] vs T[1] will not match, same as P[0] vs T[2], ...
-- starting from P[0] vs T[3], we know now it must be P[0] == T[3]
-- thus we can directly start from P[1] vs T[4], we **don't need to start T from T[1], neither P from P[0]**
- we will prove this later, now simply, for rematch case, for** current T[i], it does not need to go back, we just need to know the next starting point P[x]**
- we store such 'starting point' of each pos/state in an array lps[n], so now we have to search logic as
``` go
   n := P.size()
   m := T.size()
   for j:=0, i:=0; i < m; i++ {
       if T[i] == P[j] {
           j++
           if j == n {
               // we have a match, store it
               add i into match result
               // now reset j to quicket start point
               j = lps[n-1]
           }
       } else if j != 0 {
               // now reset j to quicket start point
               j = lps[j-1]
               // need to check such i again
               i--
       }
   }
```