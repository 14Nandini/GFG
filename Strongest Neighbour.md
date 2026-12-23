## 01. Strongest Neighbour

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/strongest-neighbour/1?source=explore)

### Problem Description

**Task:** You are given an array arr[] consisting of positive integers. Return the maximum of all adjacent pairs in the array.

#### Examples

##### Example 1

- **Input:**
```text
arr[] = [1, 2, 2, 3, 4, 5]
```
- **Output:**
```text
[2, 2, 3, 4, 5]
```
- **Explanation:** Maximum of arr[0] and arr[1] is 2, that of arr[1] and arr[2] is 2, ... and so on.

##### Example 2

- **Input:**
```text
arr[] = [5, 5]
```
- **Output:**
```text
[5]
```
- **Explanation:** We only have two elements so max of 5 and 5 is 5 only.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-23 10:36:56
- **Status:** Correct
- **Marks:** 1

```java
class Solution {
    public ArrayList<Integer> maxAdj(int[] arr) {
        // code here
        ArrayList<Integer> res = new ArrayList<Integer>();
        for(int i = 0; i < arr.length - 1; i++){
            if(arr[i] > arr[i+1]) res.add(arr[i]);
            else res.add(arr[i+1]);
        }
        return res;
    }
};
```

*Generated on: 12/23/2026, 10:37:30 AM*