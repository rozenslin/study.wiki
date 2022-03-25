A lot of tricky algo. questions are expected to be fixed by the way of 'Trade-time-with-space'.

For example, do get the tricky operation result from an int array, either:
- use less space, but brute force the logic with much time
- use some more space to do some auxiliary calc, to get the final result in linear time.

# Example
**This question is shown in AWS OA as: 'max parcel imbalance value'**
```
Given and int array, for all its possible continuous subarrays, each has a min and a max value, thus a max-min value,
now we want the sum of all such max-min values.
```
# Solution
## First, ignore the brute force one...
## Now split the question as 'how about just the sum of min of the subarrays'
- For each item in arr, aka a[i]
  - we can find all subarrays that contains it and has it as min
  - if total number of such subarr is f[i]
  - then sum up all the f[i]*a[i] will get the value we want
- Now split this more as:
  - The subarrays must be either 'the one starts with the item continuously left of i', or 'the ones starts withs such i'
  - So we add two new aux. array for it, left[] and right[]
  - left[i] means the number of items left of i and bigger than a[i], and continuously, thus right[i] means right side bigger ones
  - specially, to calc the value of left[i], we need to use a stack as:
``` go 
    type Item struct {
       value int // value of arr[] item
       count int // count of left-starting subarrays that contains such item as min
    }

    s := new(Stack)
    for i := 0; i < len(array); i++ {
       // each item has at least 1 (self) subarry
       count := 1
       for !s.empty() && s.top.value > arr[i] {
           // found bigger left ones, and continuous, pop out, and add the count, till we found smaller or ends
           // Note all popped ones are continuously on the left,
           // such as for '3, 2, 1' when checking for '1', first '2' popped, count added, then 3...
           count += s.top.count
           s.pop()
       }
       // now add this into the stack for next item to check
       item := &Item{arr[i], count}
       s.push(item)
    }
```
  - Now in total, X == a[i]*left[i]*right[i], specially, only one side shall include the >= ones, to avoid dup
## Use same way, we can get the 'sum of the max of all continuous subarrays'
## Back to original questions
- 'sum of max-min of all' is just same as 'sum of all max' - 'sum of all min', you got it!
- codes will be like 
``` go
    func get_sum_max_minus_min_for_all_subarrays([]int arr) int {
        n := len(arr)

        s1 := new(Stack)
        s2 := new(Stack)

        // num of contiuous items left and > arr[i]
        lmin := make([]int, n)
        // num of contiuous items right and >= arr[i]
        rmin := make([]int, n)
        // num of contiuous items left and < arr[i]
        lmax := make([]int, n)
        // num of contiuous items left and <= arr[i]
        rmax := make([]int, n)

        for i := 0,n-1 {
            // generate lmin[] with help of s1 stack
            // generate lmax[] with help of s2 stack
        }

        for i := n-1,0 {
            // generate rmin[] with help of s1 stack
            // generate rmax[] with help of s2 stack
        }

        result := 0
        for i := 0,n-1 {
            result += arr[i]*lmax[i]*rmax[i] - arr[i]*lmin[i]*rmin[i]
        }

        return result
    }
```
## So, with help of 4 new arrays and 2 stacks, we can get result in
## **linear time as O(3n) == O(N)**
