Got such question, found it's small yet elegant...
# Q:
```
Mary loves binary strings.
Given a binary string S, she defines the beauty of the string as the bitwise XOR of decimal representations of all substrings of S.
Find the beauty of string S. Since the answer can be huge, print it modulo 998244353.
Example, for '1011', substrs are '1, 0, 1, 1, 10, 101, 1011, 01, 011, 11', so final xor result is 12.
```
# Solution
* We know, for final xor result of such str '1011', n=len(str)=4
  * It must be from a binary value of **4bits**, here it's **bin:1100 == dec: 12**
  * So we just need to know '**how many 1s in each bit'? If even, then such bit is 0, else 1.**, this example, final count array (from bit0) is **count :[]int = [8, 4, 1, 1]**
* So how to know such number of 1s for each bit?
  * we know the final count array shall be _int count[4]_
  * also only the '1' determine final answer, so it's '**for each found 1, check which bit it can be at, from all the substrs containing it**'
  * now let's check s[i=2] == '1'
    * first it can be at bit 0, all possible substrs as '**1**, 0**1**, 10**1**', (note the bold is the 1 we're checking), simply, this digit + all left ones, so in total **k=i+1** substrings/occurences, we have **count[0] = i+1 = 3**
    * also it can be at bit 1, substrs as '**1**1, 0**1**1, 10**1**1', simply the bit0 substrs + 1 digit from right side, also in total, **count[1] = i+1**
    * go on and on, suppose last one is count[m] = i+1, such m is decided by '_is there still digits available at right side, to make such digit go left?_', thus we have the final one as **count[n-i-1] = count[1] = i+1**
    * specially, 'why such 1 cannot be at bit2'? the answer is 'no such substr containing such 1 can make it'..., if you suppose '01' for this, such '01' is at bit0+bit1, no way for this 1 at bit2...
* So in conclusion, we have this: **if s[i] == '1'; then count[0]...,count[n-i-1] = i+1;**
* Simply remember this as:
* _'how many digits on left of such 1 digit determine the value; how many digits on right of it determines the largest index for such value'_ we can ensure this for every char in such string.
* Then we have this:
``` go
    // binary string, 
    s := "1011"
    n := len(s)
    // arr for final count of '1' existing on each bit
    c := make([]int, n)

    for i := 0; i < n; i++ {
        if s[i] == '1' {
            // means c[0] ... c[n-i-1] must be i+1
            for j := 0; j <= n-i-1; j++ {
                c[j] += i+1
            }
        }
    }
    // so for s[0]: we got count[] as {1, 1, 1, 1}
    //    for s[1]:    count [] unchanged
    // for s[2],  now have count[] as {4, 4, 1, 1}
    // for s[3],           count[] as {8, 4, 1, 0}
```
* one more problem is current code is not linear, we can improve it as
    * for each s[i]=='1'; c[0]...c[n-i-1] += i+1; so the last one is **c[n-i-1]=i+1**, this is unique for each s[i] and **will not overlap with others** (such as s[0] has c[3]=1, s[2], s[3] values will not touch c[3])
    * then we can just store only **the last one in c[] for each s[x] check**, this will keep check logic linear, only single loop
    * now we can do another loop to **add back for c[], because each c[i] must have also the value of c[i+1]...c[n-1]**, still linear yet got our result.
* improved code as:
``` go
    // binary string, 
    s := "1011"
    n := len(s)
    // arr for final count of '1' existing on each bit
    c := make([]int, n)

    for i := 0; i < n; i++ {
        if s[i] == '1' {
            // means c[0] ... c[n-i-1] must be i+1, here keep only the last one
            // not overlapping for each check
            c[n-i-1] = i+1
        }
    }
    // now each c[i]=x means all left ones must have such value too, so
    // one more loop to add back
    for i := n-2; i>=0; i--{
        c[i] += c[i+1]
    }
    
    // now we have final count arr c[], calc the final value
        // gen output
    ans, power := uint64(0), uint64(1)
    for i := 0; i < n; i++ {
        if c[i]%2 != 0 {
            ans += power
        }

        power *= 2
    }
    ans %= MOD
    fmt.Printf("bin str: %s\n", s)
    fmt.Println("count arr:")
    fmt.Println(c)
    fmt.Printf("final ans: %d\n", ans)
```
As it shows, a small xor question, and really elegant!