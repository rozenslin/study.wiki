# Problem
KMP is a classic algorithm for the problem like this:
```
Given a text T, len = m, and a pattern P, len = n, now find all the matches of P in T.
```
## Full codes at **[kmp.cpp](https://github.com/rozenslin/study/blob/main/cpp/kmp.cpp)** or [kmp.go](https://github.com/rozenslin/study/blob/main/gopher/src/rozen/kmp/kmp.go)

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
  * starting from P[0] vs T[1] will not match, same as P[0] vs T[2], ...
  * starting from P[0] vs T[3], we know now it must be P[0] == T[3]
  * thus we can directly start from P[1] vs T[4], we **don't need to start T from T[1], neither P from P[0]**
- we will prove this later, now simply, for rematch case, for** current T[i], it does not need to go back, we just need to know the next starting point P[x]**
- we store such 'starting point' of each pos/state in an array lps[n], so now we have to search logic as
``` go
KMP_search:
   n := P.size()
   m := T.size()
   for j:=0, i:=0; i < m; i++ {
       if T[i] == P[j] {
           j++
           if j == n {
               // we have a match, store it
               add i into match result
               // now reset j to quickest start point
               j = lps[n-1]
           }
       } else if j != 0 {
               // now reset j to quickest start point
               j = lps[j-1]
               // need to check such i again
               i--
       }
       // j == 0 aka P[0] already not matched, so no hope for such i
   }
```
- by this, we can do the search in just **O(m)**, now we need to prove this and create the lps[]
# Prove the method
I found it will be much easier to prove in the math style instead of the brain-exploding 'real run case', so just like this:
## First to prove for KMP_search logic
```
for subpattern P[0:j-1], len = j;
if lps[j-1] =x, then it must be 
  P[0:x-1] == P[j-x:j-1]
```
- suppose now the index to be matched in T is i and in P is j, aka **T[i] vs P[j]**
- if now we need to reset j, either after finished match of failed match
- as shown before we store/mark the jump target/index as **lps[j-1] = x**, note lps[j-1] means the '_next jump index for the subpattern P[0:j-1] (aka, for len = j) when P[j] not/is-new matches_', now
- if we can start directly from **P[x] vs T[i]**, it must be
  * I. before such step, last step, we already have **T[...:i-1] == P[0:j-1]**
  * II. (we need to 'drift right') now for such step we must also have **T[...:i-1] == P[0:x-1]**
  * simple drawing like:
![](https://github.com/rozenslin/study/blob/main/images/kmp.png)
  * reason is simple, if either not, we cannot start from **P[x] vs T[i]**
  * III. from I. II., since x <= j, we know **P[0:x-1] must be suffix of P[0:j-1]**
  * IV. thus it must be **P[0:x-1] == P[j-x:j-1]**
- So we have **P[0:x-1] == P[j-x:j-1]**, this is same for both cases, e.g., for 'start after finished a match', here **j will be just n**
- Here we got the way of **getting such x**, now we know **in such subpattern P[0:j-1], x is, the longest prefix before x matches the suffix**, hence the term of **longest prefix and suffix, aka lps, the array name**
## Second to prove and calc for build_lps logic
Now we prove the **lps way will work, and how to get such lps array for total P string**.

Then we need a way to calc such lps, the easier way is thru iteration.
We need to prove this way:
```
   suppose we have initial value of lps[0] and lps[1] set;
   we can always get lps[i+1] from the existing lps[i], lps[i-1]... values
```
- suppose we have lps[i] = x, now to get lps[i+1], we may
  * in the best case, **lps[i+1] = x+1** (and no more, or else the prefix size > suffix thus never matches)
  * to confirm this, 
    * from lps[i] = x, we have **P[0:x-1] == P[i+1-x:i]**
    * from lps[i+1] = x+1, we have **P[0:x-1**:x] == **P[i+1-x:i**:i+1], let's mark them as **alpha vs beta**
    * so it's determined by **whether P[x] ?= P[i+1]**, aka, by **P[lps[i+1]-1] ?= p[i+1]**
  * now for that condition:
    * if equal, then great, we have lps[i+1] set, just go on
    * if not, **alpha is P[0:x-1:x], beta is P[i+1-x:i:i+1], and beta actually is P[0:x-1:i+1]**
    * so we need to locate a substring of alpha, with index as y, **such y will get us P[0:y-1] == P[...:x-1] to enable us to start from P[y] vs P[i+1] directly**
    * as we already know, this is exactly the same case as **getting lps[x]**
    * so the next best case must be lps[i+1] = lps[x] + 1, considering current lps[i+1] value, it's **lps[i+1] = lps[lps[i+1]-1] + 1**
    * again, this is true or not is decided by current **P[lps[i+1]-1] ?= p[i+1]**
 * so we can iterates until we reaches lps[i+1] == lps[i], thus cannot move on, then lps[i+1] must be 0.
- the proved logic will be as:
```go
build_lps:
    lps := new [P.size()]int
    // starts with 0, aka, for len=1, no way to jump, has to restart from P[0]
    lps[0] = 0
    for i:=0; i < P.size()-1; i++ {
        // best case will be
        lps[i+1] = lps[i] + 1
        // checked by P[x] ?= P[i+1]
        for lps[i+1] && P[lps[i+1]-1] != P[i+1] {
            // next best case lps[x]+1
            next := lps[lps[i+1]-1] + 1
            // if already checked, no hope, just to 0
            if lps[i+1] == next {
                lps[i+1] = 0
            } else {
                lps[i+1] = next
            }
        }
    }
```
# Conclusion
Based on the proved methods/logic, we now have the KMP search codes contains mostly just:
```go
   call build_lps from P
   call KMP_search from  P, lps, T
```
Now we can do such one vs one pattern match in total linear time as
## **O(n+m)!**
## Want automaton for this?
Similar to Aho-Corasick, this can also be deemed and done thru automaton, taking the lps[] into a finite state machine, but that will be overkill..
## Limits
This only works fine for one vs one match, for the multi K patterns vs one text, KMP will need **O(K*m + n)**, so that's for [Aho-Corasick](https://github.com/rozenslin/study/wiki/Algorithm-Playground:-Aho-Corasick)
