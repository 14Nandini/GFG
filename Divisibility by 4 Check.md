## 01. Divisibility by 4 Check

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/check-if-divisible-by-43813/1?source=explore)

### Problem Description

**Task:** Given a number in form of a string s. Check whether it is divisible by 4 or not.Examples :Input: s = "1124"

#### Examples

##### Example 1

- **Output:**
```text
true
```
- **Explanation:** The last two digits of "1124" are 24. Since 24 is divisible by 4, the given number is also divisible by 4. Hence, the output is true.

##### Example 2

- **Input:**
```text
s = "7"
```
- **Output:**
```text
false
```
- **Explanation:** As 7 % 4 = 3, the number is not divisible by 4. Hence, the output is false.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(1)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-29 11:35:47
- **Status:** Correct
- **Marks:** 1

```java
class Solution {
    boolean divisibleBy4(String s) {
        // code here
        int n = s.length();
        if(n == 1)
            return (s.charAt(0)-'0')%4 == 0;
        String last = s.substring(n-2);
        return Integer.parseInt(last) % 4 == 0;
    }
}
```

*Generated on: 12/29/2026, 11:36:17 AM*