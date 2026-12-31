## 01. Occurrences of Consecutive 3 Numbers

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/special-integers/1?source=explore)

### Problem Description

**Task:** Given an integer array arr[], count the number of distinct special integers. An integer x is called a special integer if x - 1, x, and x + 1 are all present in the array. Return the number of distinct special integers.

#### Examples

##### Example 1

- **Input:**
```text
arr[] = [1, 2, 3, 3, 4]Output: 2Explanation: The special integers in this arr are 2 and 3.
```

##### Example 2

- **Input:**
```text
arr[] = [2, 3, 5, 7]Output: 0Explanation: There is no special integer in this arr.
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(n)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-31 14:53:28
- **Status:** Correct
- **Marks:** 1

```java
class Solution {
    public int specialIntegers(int[] arr) {
        // code here
        HashSet<Integer> hs = new HashSet<>();
        for(int a : arr) hs.add(a);
        int count = 0;
        for(int a : hs){
            if(hs.contains(a+1) && hs.contains(a-1)) count++;
        }
        return count;
    }
}
```

*Generated on: 12/31/2026, 2:54:01 PM*