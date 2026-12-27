## 01. Concatenate and Reverse

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/java-strings-set-15112/1?source=explore)

### Problem Description

**Task:** Given two strings s1 and s2, join s1 and s2 into one string, reverse it, and return the reversed string.Examples:Input: s1 = "Geeks", s2 = "forGeeks"

#### Examples

##### Example 1

- **Output:**
```text
"skeeGrofskeeG"
```
- **Explanation:** Joining s1 and s2 to get "GeeksforGeeks" then reversing it to "skeeGrofskeeG".

##### Example 2

- **Input:**
```text
s1 = "Practice", s2 = "Geeks"
```
- **Output:**
```text
"skeeGecitcarP"
```
- **Explanation:** Joining s1 and s2 to get "PracticeGeeks" then reversing it to"skeeGecitcarP".

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(|s1| + |s2|)
- **Expected Auxiliary Space Complexity:** O(|s1| + |s2|)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-27 11:50:32
- **Status:** Correct
- **Marks:** 1

```java
class Solution {
    public String concatReverse(String s1, String s2) {
        // code here
        String str = s1.concat(s2);
        return new StringBuilder(str).reverse().toString();
    }
}
```

*Generated on: 12/27/2026, 11:51:08 AM*