## 01. Count Distinct Vowels in String

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/count-distinct-vowels-in-string/1)

### Problem Description

**Task:** Given a string s, count the total distinct vowels in the string. Examples:Input: s = geeksforgeeks

#### Examples

##### Example 1

- **Output:**
```text
1Explanation: It has only 1 distinct vowel "o".
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-03 13:13:31
- **Status:** Correct
- **Marks:** 1

```java
class Solution {
    public int countVowels(String s) {
        // code here
        HashMap<Character, Integer> hm = new HashMap<>();
        String vowels = "aeiou";
        for(char ch : s.toCharArray()){
            if(vowels.indexOf(ch) != -1){
                hm.put(ch, hm.getOrDefault(ch, 0) + 1);
            }
        }
        return hm.size();
    }
}
```

*Generated on: 12/3/2026, 1:14:06 PM*