# Remove Duplicates from Sorted List

- **LeetCode:** [Remove Duplicates from Sorted List](https://leetcode.com/problems/remove-duplicates-from-sorted-list/)
- **Topic:** Linked List, Two Pointers
- **Language:** Java
- **Status:** Solved

---

## 1. My Intuition

Since the linked list is already sorted, duplicate values will always appear next to each other.

We can traverse the list and compare the current node with the next node.

If both values are equal, remove the next node. Otherwise, move to the next node.

---

## 2. My Approach

1. Handle edge cases where the list is empty or contains only one node.
2. Initialize a pointer `curr` at the head.
3. Traverse the list while the current node and its next node exist.
4. Compare `curr.val` with `curr.next.val`.
5. If both values are equal, skip the next node using:

   `curr.next = curr.next.next`

6. Otherwise, move the current pointer forward.
7. Return the original head.

---

## 3. Where I Got Stuck / My Mistake

No mistakes. Solved independently.

---

## 4. What Clicked

- A sorted linked list places duplicates next to each other.
- We can remove a duplicate by changing the next pointer.
- When deleting a duplicate, we should not move the current pointer because there may be more occurrences of the same value.
- When values are different, move the current pointer forward.

---

## 5. Final Submitted Code

```java
class Solution {
    public ListNode deleteDuplicates(ListNode head) {
        if (head == null || head.next == null) return head;

        ListNode curr = head;

        while (curr != null && curr.next != null) {
            if (curr.val == curr.next.val) {
                curr.next = curr.next.next;
            } else {
                curr = curr.next;
            }
        }

        return head;
    }
}
```

---

## 6. Complexity Analysis

- **Time Complexity:** $O(n)$, where $n$ is the number of nodes.
- **Space Complexity:** $O(1)$, because the linked list is modified in place.

---

## 7. Revision Notes

- Sorted linked lists have consecutive duplicate values.
- Use `curr.next` to inspect the next node.
- Remove duplicates by changing pointers.
- Do not move the current pointer immediately after deleting a duplicate.
- This approach modifies the linked list in place.
