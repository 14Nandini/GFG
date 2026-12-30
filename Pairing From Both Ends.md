## 01. Pairing From Both Ends

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/pairing-elements/1?source=explore)

### Problem Description

**Task:** Given an array arr[], form pairs by pairing the first element with the last element, the second element with the second last element, and so on. If the array has an odd number of elements, pair the middle element with itself. Return all the formed pairs in the order they are created.Examples:Input: arr[] = [1, 2, 3, 4, 5]Output: [[1, 5], [2, 4], [3, 3]]Explanation: 1 is paired with 5, 2 with 4, and the middle element 3 with itself.Input: arr[] = [4, 2, 3, 1]Output: [[4, 1], [2, 3]]Explanation: 4 is paired with 1 and 2 is paired with 3.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-30 14:51:47
- **Status:** Correct
- **Marks:** 1

```java
class Solution {
    public ArrayList<ArrayList<Integer>> arrayOfPairs(int[] arr) {
        // code here
        ArrayList<ArrayList<Integer>> res = new ArrayList<>();
        int l = 0, r = arr.length-1;
        while(l <= r){
            ArrayList<Integer> al = new ArrayList<>();
            al.add(arr[l]);
            al.add(arr[r]);
            res.add(al);
            l++;
            r--;
        }
        return res;
    }
}
```

*Generated on: 12/30/2026, 2:53:56 PM*