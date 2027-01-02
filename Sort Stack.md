## 01. Sort Stack

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/sort-a-stack/1?source=explore)

### Problem Description

**Task:** Given a stack of integers st[]. Sort the stack in ascending order (smallest element at the bottom and largest at the top).Examples:Input: st[] = [41, 3, 32, 2, 11]Output: [41, 32, 11, 3, 2]Explanation: After sorting, the smallest element (2) is at the bottom and the largest element (41) is at the top.Input: st[] = [3, 2, 1]Output: [3, 2, 1]Explanation: The stack is already sorted in ascending order.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n^2)
- **Expected Auxiliary Space Complexity:** O(n)

### Accepted Solutions (2)

#### Solution 1 (Java)

- **Submitted:** 2027-01-02 14:06:43
- **Status:** Correct
- **Marks:** 0

```java
class Solution {
    public void sortStack(Stack<Integer> st) {
        Stack<Integer> temp = new Stack<>();
        if(st.isEmpty()) return;   
        temp.push(st.pop());
        while(!st.isEmpty()){
            int x = st.pop();
            while(!temp.isEmpty() && temp.peek() < x){
                st.push(temp.pop());
            }
            temp.push(x);
        }
        while(!temp.isEmpty()){
            st.push(temp.pop());
        }
    }
}
```

#### Solution 2 (Java)

- **Submitted:** 2026-03-17 20:17:04
- **Status:** Correct
- **Marks:** 4

```java
class Solution {
    public void sortStack(Stack<Integer> st) {
        Stack<Integer> temp = new Stack<>();
        if(st.isEmpty()) return;   
        temp.push(st.pop());
        while(!st.isEmpty()){
            int x = st.pop();
            while(!temp.isEmpty() && temp.peek() < x){
                st.push(temp.pop());
            }
            temp.push(x);
        }
        while(!temp.isEmpty()){
            st.push(temp.pop());
        }
    }
}
```

*Generated on: 1/2/2027, 2:07:14 PM*