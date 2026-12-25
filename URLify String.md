## 01. URLify String

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/urlify-a-given-string--141625/1)

### Problem Description

**Task:** Given a string s, replace all the spaces in the string with '%20'.Examples:Input: s = "i love programming"Output: "i%20love%20programming"

#### Examples

##### Example 1

- **Output:**
```text
"Mr%20Benedict%20Cumberbatch"
```
- **Explanation:** The 2 spaces are replaced by '%20'

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (2)

#### Solution 1 (Java)

- **Submitted:** 2026-12-25 20:22:56
- **Status:** Correct
- **Marks:** 0

```java
class Solution {
    String URLify(String s) {
        return s.replaceAll("\\s+","%20");
    }
}
```

#### Solution 2 (Java)

- **Submitted:** 2025-10-04 15:45:52
- **Status:** Correct
- **Marks:** 1

```java
class Solution {
    String URLify(String s) {
        return s.replaceAll("\\s+","%20");
    }
}
```

*Generated on: 12/25/2026, 8:23:26 PM*