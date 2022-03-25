A lot of tricky algo. questions are expected to be fixed by the way of 'Trade-time-with-space'.
For example, do get the tricky operation result from an int array, either:
- use less space, but brute force the logic with much time
- use some more space to do some auxiliary calc, to get the final result in linear time.

#Example
```
Given and int array, for all its possible continuous subarrays, each has a min and a max value, thus a max-min value,
now we want the sum of all such max-min values.
This question is shown in AWS OA as: 'max parcel imbalance value'
```
# Solution
## First, ignore the brute force one...
## Now split the question as 'how about just the sum of min of the subarrays'
### It can be figured out as
#### 