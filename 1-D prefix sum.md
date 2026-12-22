## 01. 1-D prefix sum

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/1-d-prefix-sum/1?source=explore)

### Problem Description

**Task:** Given an array arr[], the goal is to compute its prefix sum array. The prefix sum array, prefixSum[], should be of the same length as arr[], where each element prefixSum[i] represents the sum of all elements from the start of the array up to index i, i.e., prefixSum[i] = arr[0] + arr[1] + .... + arr[i].Examples:Input: arr[] = [10, 20, 10, 5, 15]Output: [10, 30, 40, 45, 60]Explanation: For each index i, add all the elements from 0 to i:prefixSum[0] = 10, prefixSum[1] = 10 + 20 = 30, prefixSum[2] = 10 + 20 + 10 = 40 and so on.Input: arr[] = [30, 10, 10, 5, 50]Output: [30, 40, 50, 55, 105]Explanation: For each index i, add all the elements from 0 to i:prefixSum[0] = 30, prefixSum[1] = 30 + 10 = 40, prefixSum[2] = 30 + 10 + 10 = 50 and so on.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(n)

### Accepted Solutions (3)

#### Solution 1 (Java)

- **Submitted:** 2026-12-22 15:54:49
- **Status:** Correct
- **Marks:** 0

```java
class Solution {
    public ArrayList<Integer> prefSum(int[] arr) {
        // code here
        ArrayList<Integer> res = new ArrayList<>();
        res.add(arr[0]);
        for(int i = 1; i < arr.length; i++){
            int sum = res.get(i-1) + arr[i];
            res.add(sum);
        }
        return res;
    }
}
```

#### Solution 2 (Java)

- **Submitted:** 2026-10-10 11:25:32
- **Status:** Correct
- **Marks:** 0

```java
class Solution {
    public ArrayList<Integer> prefSum(int[] arr) {
        // code here
        ArrayList<Integer> res = new ArrayList<>();
        res.add(arr[0]);
        for(int i = 1; i < arr.length; i++){
            int sum = res.get(i-1) + arr[i];
            res.add(sum);
        }
        return res;
    }
}
```

#### Solution 3 (Java)

- **Submitted:** 2026-10-04 14:17:07
- **Status:** Correct
- **Marks:** 2

```java
class Solution {
    public ArrayList<Integer> prefSum(int[] arr) {
        // code here
        ArrayList<Integer> res = new ArrayList<>();
        res.add(arr[0]);
        for(int i = 1; i < arr.length; i++){
            int sum = res.get(i-1) + arr[i];
            res.add(sum);
        }
        return res;
    }
}
```

*Generated on: 12/22/2026, 3:55:25 PM*