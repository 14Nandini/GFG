## 01. Word Lengths

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/count-the-characters-in-each-word-in-a-given-sentence3451/1?source=explore)

### Problem Description

**Task:** Given a sentence s consisting of words formed using English letters and separated by a single space, return an array containing the length of each word in the order they appear in the sentence.Examples:Input: s = "the quick brown fox"

#### Examples

##### Example 1

- **Output:**
```text
3 5 5 3
```
- **Explanation:** The words are "the", "quick", "brown", and "fox", whose lengths are 3, 5, 5, and 3 respectively.

##### Example 2

- **Input:**
```text
s = "geeks for geeks"
```
- **Output:**
```text
5 3 5
```
- **Explanation:** The words are "geeks", "for", and "geeks", whose lengths are 5, 3, and 5 respectively.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(|s|)
- **Expected Auxiliary Space Complexity:** O(|s|)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-09 07:03:12
- **Status:** Correct
- **Marks:** 0

```java
class Solution {
    ArrayList<Integer> wordLengths(String s) {
        // code here
        ArrayList<Integer>res = new ArrayList<>();
        int sum = 0;
        for(int i = 0;i<s.length();i++)
        {
            if(s.charAt(i)!=' ')
            {
                sum++;
            }
            else
            {
                res.add(sum);
                sum = 0;
            }
        }
        res.add(sum);
        return res;
    }
}
```

*Generated on: 12/9/2026, 7:04:22 AM*