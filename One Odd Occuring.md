## 01. One Odd Occuring

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/find-the-odd-occurence4820/1)

### Problem Description

**Task:** Given an array of arr[] positive integers where all numbers occur even number of times except one number which occurs odd number of times. Return that number.Examples:Input:arr[] = [1, 2, 3, 2, 3, 1, 3]

#### Examples

##### Example 1

- **Output:**
```text
3
```
- **Explanation:** 3 occurs three times.

##### Example 2

- **Input:**
```text
arr[] = [5, 7, 2, 7, 5, 2, 5]
```
- **Output:**
```text
5
```
- **Explanation:** 5 occurs three times.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (2)

#### Solution 1 (Java)

- **Submitted:** 2026-11-29 19:56:47
- **Status:** Correct
- **Marks:** 0

```java
class Solution {
    // Method to find the element with odd occurrence in given array
    int getOddOccurrence(int[] arr) {
        // code here

        HashMap<Integer,Integer> hm = new HashMap<>();
        for(int a : arr){
            hm.put(a, hm.getOrDefault(a,0)+1);
        }
        for(Map.Entry<Integer, Integer> entry: hm.entrySet())
        {
            if(entry.getValue() % 2 != 0) return entry.getKey();
        }

        return -1;
    }
}
```

#### Solution 2 (Java)

- **Submitted:** 2026-09-01 20:25:01
- **Status:** Correct
- **Marks:** 1

```java
class Solution {
    // Method to find the element with odd occurrence in given array
    int getOddOccurrence(int[] arr) {
        // code here

        HashMap<Integer,Integer> hm = new HashMap<>();
        for(int a : arr){
            hm.put(a, hm.getOrDefault(a,0)+1);
        }
        for(Map.Entry<Integer, Integer> entry: hm.entrySet())
        {
            if(entry.getValue() % 2 != 0) return entry.getKey();
        }

        return -1;
    }
}
```

*Generated on: 11/29/2026, 7:57:19 PM*