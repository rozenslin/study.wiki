Let's figure out 'how do we know it's good time to do recursion'!

Let me recall:

**Any time when you need to: 1. split the current data into small pieces 2. do same operations upon each piece 3. stop at some point and gather result to top caller**

Then recursion is the answer!

Tricks:
* split the data
* ensure same operation/func be done upon each of them
* a condition for stop/return point
* a way to record the final result, shared array and/or shared index

Concerns:
* recursion is linear time... so everyone is happy now...
* for recursion, diff calling of same func is upon diff data itme, at diff time, so in a word, **no race!**, no worry!
* TBD: theoretically, every recursion way == the iteration way... really?

Examples:
* a question like this, given string s := 'a1B2', output str arr as {"a1b2, a1B2, A1B2, A1b2"} (permutation of the letters)
  * thinking: foreach the char to check/alter/generate a string: 1. foreach char: split 2. check and alter for all: same func upon 3. when hit end, gen the final str: end point, so we have a recursion:
``` go
// here the func is upon substr of current str
// it also has the endpoint when i==len-1
// so the ans is shared, i is for level-flag
func dfs(arr []rune, ans *[]string, i int) {
    if i < len(arr) {
        dfs(arr, ans, i+1)

        ch := arr[i]
        // if letter add altered case
        if IsLetter(ch) {
            arr[i] = func (c rune) rune {
                if IsUpper(c) {
                    return ToLower(c)
                } else {
                    return ToUpper(c)
                }
            } (ch)

            dfs(arr, ans, i+1)
        }
    } else {
        // complete one string, add it
        *ans = append(*ans, string(arr))
    }
}
```