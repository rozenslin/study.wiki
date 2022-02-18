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
```
* so the key part is the partition, as
``` go
   partition(int[] arr, int low, int high) int {
      // select a pivot, here the ending one
      pivot := arr[high]
      // now go thru the arr[low: high-1], use 'i' as the 'largest smaller item index'
      i := low-1 
      // anytime we found item <= pivot, smaller number (=i-low+1) increments, thus just i++,
      // and we must ensure arr[low, i] be all smaller ones,
      // so simply, just swap (the found, arr[i])
      for j:= 0; j < high; j++ {
          if arr[j] <= pivot {
             i++
             // swap shall check if i==j, do nothing
             swap(arr[i], arr[j])
          }
      }
      // now we have (i-low) items of smaller ones, and all there
      // last step is add pivot one as next one after this and before 'bigger ones'
      i++
      swap(arr[i], arr[high])
      // now i is the index of the pivot one
      return i
   }
```
* the tricky part is that 'i', explained in comments, just remember (i-low+1) is the number of found smaller ones
## timecost, averagely, O(nLOGn)