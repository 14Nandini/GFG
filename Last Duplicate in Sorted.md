## 01. Last Duplicate in Sorted

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/last-duplicate-element-in-a-sorted-array5539/1?source=explore)

### Problem Description

**Task:** Given a sorted array arr[] that may contain duplicate elements. Your task is to find the index of the last occurrence of any duplicate element and return the index along with the value of that element. If no duplicate element is found, return [-1, -1].Examples :Input: arr[] = [1, 5, 5, 6, 6, 7]Output: [4, 6]Explanation: Last duplicate element is 6 having index 4.Input: arr[] = [1, 2, 3, 4, 5]

#### Examples

##### Example 1

- **Output:**
```text
[-1, -1]Explanation: No duplicate elements are present in the array.
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-17 14:21:12
- **Status:** Correct
- **Marks:** 1

```java
class Solution {
    public int[] dupLastIndex(int[] arr) {
        // Complete the function
        int[] res = new int[2];
        res[0] = -1;
        res[1] = -1;
        ArrayList<Integer> al = new ArrayList<>();
        for(int i = arr.length - 1; i >= 0; i--){
            if(al.contains(arr[i])){
                res[0] = i+1;
                res[1] = arr[i];
                break;
            }
            else{
                al.add(arr[i]);
            }
        }
        return res;
    }
}
```

*Generated on: 12/17/2026, 2:21:46 PM*