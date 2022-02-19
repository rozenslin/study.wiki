Well, all kinds of sort.
# Problem
```
Given an int array[], get it sorted.
```
# Quicksort
## major steps
* nothing, just the codes
``` go
   // do quick sort for array part [low:high]
   qs(int[] arr, int low, int high) {
       // recur ends here
       if low >= high
          return

       // get partition result/index, now left of pi <= arr[pi], right >= arr[pi]
       pi := partition(arr, low, high)
       // do recur call for the parts
       qs(arr, low, pi-1)
       qs(arr, pi+1, high)
   }

   // so the key part is the partition, as
   partition(int[] arr, int low, int high) int {
      // select a pivot, here the ending one
      pivot := arr[high]
      // now go thru the arr[low: high-1], use 'i' as the 'largest smaller item index', 
      // thus x == (i-low+1) == number of found smaller ones, and we have to put them at arr[low:i]
      // anytime we found item <= pivot, x increments, thus just i++,
      // and we must put the new found one to arr[new i]
      // so simply, just swap (it, arr[i])
      i := low-1 
      
      for j:= 0; j < high; j++ {
          if arr[j] <= pivot {
             i++
             // swap shall check if i==j, do nothing
             swap(arr[i], arr[j])
          }
      }
      // now we have all smaller ones in arr[low, i],
      // last step is add pivot one as next one after this and before 'bigger ones'
      i++
      swap(arr[i], arr[high])
      // now i is the partition index
      return i
   }
```
* the tricky part is that 'i' in partition

Explained in comments, just remember (i-low+1) is the number of found smaller ones, and all ones into arr[low, i]
## timecost: averagely, **O(nLOGn)**
Graph try:
```mermaid
graph TD;
    A-->B;
    A-->C;
    B-->D;
    C-->D;
```
[![](https://mermaid.ink/img/pako:eNpNjkEKgzAURK8is9YLRCjUpidol9l8zLcGTCLpz0LEu_cXLHRWD-YNzI4xe4bBq9A6N0_bu9Rorl13Gf74dvKgbHu0iFwiBa_L_ds4yMyRHYyi54nqIg4uHarW1ZPw3QfJBWai5c0tqEp-bGmEkVL5J9lAeiSe1vEBLLExbg)](https://mermaid.live/edit#pako:eNpNjkEKgzAURK8is9YLRCjUpidol9l8zLcGTCLpz0LEu_cXLHRWD-YNzI4xe4bBq9A6N0_bu9Rorl13Gf74dvKgbHu0iFwiBa_L_ds4yMyRHYyi54nqIg4uHarW1ZPw3QfJBWai5c0tqEp-bGmEkVL5J9lAeiSe1vEBLLExbg)