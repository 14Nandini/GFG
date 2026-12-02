## 01. //Python solution

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/average-count-array2215/1)

### Problem Description

**Task:** Given an integer array arr[] and an integer x. Do the following steps for for each index i (0-based), Calculate the floor value of the average of arr[i] and x: avg = floor((arr[i] + x) / 2). Count how many times this calculated value occurs in the original array arr[]. Store this count at index i of a new array result[].Return the array result[].Examples:Input: arr[] = [2, 4, 8, 6, 2], x = 2

#### Examples

##### Example 1

- **Output:**
```text
[0, 1, 1, 1, 0, 1] Explanation: The calculated average values are: [6, 4, 2, 3, 1, 3]
```
- **Explanation:** For each element, arr[0] = 2: floor((2 + 2) / 2) = 2. Value 2 appears 2 times. arr[1] = 4: floor((4 + 2) / 2) = 3. Value 3 does not appear,. arr[2] = 8: floor((8 + 2) / 2) = 5. Value 5 does not appear. arr[3] = 6: floor((6 + 2) / 2) = 4. Value 4 appears once. arr[4] = 2: floor((2 + 2) / 2) = 2. Value 2 appears 2 times.Input : arr[] = [9, 5, 2, 4, 0, 3], x = 3 Their frequencies in arr[] are: [0, 1, 1, 1, 0, 1]

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(n)

### Accepted Solutions (2)

#### Solution 1 (Java)

- **Submitted:** 2026-12-02 19:42:37
- **Status:** Correct
- **Marks:** 0

```java
class Solution {
    public int[] countArray(int[] arr, int x) {
        // code here
        HashMap<Integer, Integer> hm = new HashMap<>();
        for(int a : arr){
            hm.put(a,hm.getOrDefault(a, 0) + 1);
        }
        int n = arr.length;
        int[] res = new int[n];
        for(int i = 0; i < n; i++){
            int t = (int)(Math.floor((arr[i] + x) / 2));
            if(hm.containsKey(t)) res[i] = hm.get(t);
            else res[i] = 0;
        }
        return res;
        
    }
}
```

#### Solution 2 (Java)

- **Submitted:** 2026-12-02 19:42:29
- **Status:** Correct
- **Marks:** 1

```java
class Solution {
    public int[] countArray(int[] arr, int x) {
        // code here
        HashMap<Integer, Integer> hm = new HashMap<>();
        for(int a : arr){
            hm.put(a,hm.getOrDefault(a, 0) + 1);
        }
        int n = arr.length;
        int[] res = new int[n];
        for(int i = 0; i < n; i++){
            int t = (int)(Math.floor((arr[i] + x) / 2));
            if(hm.containsKey(t)) res[i] = hm.get(t);
            else res[i] = 0;
        }
        return res;
        
    }
}
```

*Generated on: 12/2/2026, 7:43:17 PM*