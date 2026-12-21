## 01. Deque Special Deletions

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/deque-deletion/1?source=explore)

### Problem Description

**Task:** Given a Deque deq containing non-negative integers. Complete below functions depending type of query as mentioned and provided to you (indexing starts from 0):1. eraseAt(x): this function should remove the element from specified position x in deque.2. eraseInRange(start, end): this function should remove the elements in range start (inclusive), end (exclusive) specified in the argument of the function. If start is equal to end then simply return.3. eraseAll(): remove all the elements from the deque.Examples:Input: deq = [1 2 4 5 6], query = [1 2]

#### Examples

##### Example 1

- **Output:**
```text
Empty
```
- **Explanation:** Here the query is of type 3 so we remove all the elements of dequeue.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (2)

#### Solution 1 (Java)

- **Submitted:** 2026-12-21 10:35:30
- **Status:** Correct
- **Marks:** 0

```java
class Solution {
    public void eraseAt(ArrayDeque<Integer> deq, int x) {
        // code here
        List<Integer> list = new ArrayList<>(deq);
        list.remove(x);
        deq.clear();
        deq.addAll(list);
        
    }

    public void eraseInRange(ArrayDeque<Integer> deq, int start, int end) {
        // code here
        List<Integer> list = new ArrayList<>(deq);
        for(int i = end - 1; i >= start; i--){
            list.remove(i);
        }
        deq.clear();
        deq.addAll(list);
    }

        
    public void eraseAll(ArrayDeque<Integer> deq) {
        // code here
        deq.clear();
    }
}
```

#### Solution 2 (Java)

- **Submitted:** 2026-10-03 15:57:00
- **Status:** Correct
- **Marks:** 2

```java
class Solution {
    public void eraseAt(ArrayDeque<Integer> deq, int x) {
        // code here
        List<Integer> list = new ArrayList<>(deq);
        list.remove(x);
        deq.clear();
        deq.addAll(list);
        
    }

    public void eraseInRange(ArrayDeque<Integer> deq, int start, int end) {
        // code here
        List<Integer> list = new ArrayList<>(deq);
        for(int i = end - 1; i >= start; i--){
            list.remove(i);
        }
        deq.clear();
        deq.addAll(list);
    }

        
    public void eraseAll(ArrayDeque<Integer> deq) {
        // code here
        deq.clear();
    }
}
```

*Generated on: 12/21/2026, 10:36:04 AM*