## 01. I did solve this in just 1 minute! haha i love my work!

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/remove-all-characters-other-than-alphabets4923/1?source=explore)

### Problem Description

**Task:** Given a string s, remove all characters except lowercase and uppercase alphabets (a-z and A-Z) and return the resulting string.If no alphabetic characters remain after removal, return an empty string.Examples:Input: s = "$Gee*k;s..fo, r'Ge^eks?"

#### Examples

##### Example 1

- **Output:**
```text
"GeeksforGeeks"
```
- **Explanation:** All characters other than alphabets are removed from the string "$Gee*k;s..fo, r'Ge^eks?", resulting in "GeeksforGeeks".

##### Example 2

- **Input:**
```text
s = "{{{}} > *& ^%*)"
```
- **Output:**
```text
""
```
- **Explanation:** The string "{{{}} > *& ^%*)" does not contain any alphabetic characters, so after removing all non-alphabet characters, the resulting string is empty.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(n)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-15 15:29:44
- **Status:** Correct
- **Marks:** 1

```java
class Solution {
    public String removeChars(String s) {
        // code here
        String res = s.replaceAll("[^a-zA-Z]", "");
        return res;
    }
};
```

*Generated on: 12/15/2026, 3:30:11 PM*