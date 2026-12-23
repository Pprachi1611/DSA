# 160. Intersection of Two Linked Lists

**Difficulty:** Easy

**Topic:** Linked List, Two Pointers

**Approach:** Two Pointers + Head Switching

### Problem
Given two singly linked lists, find the node at which they intersect. If they do not intersect, return `null`.

**Important:** Intersection means both lists share the same node in memory, not just the same value.

### Intuition
Use two pointers, `pA` and `pB`, starting at the heads of the two linked lists.

Both pointers move one node at a time.

When a pointer reaches the end of its list:
- Move pointer A to the head of List B.
- Move pointer B to the head of List A.

Both pointers travel the same total distance (List A + List B).

Therefore, they will meet at the intersection node if one exists.

### Algorithm
1. Initialize `pA = headA` and `pB = headB`.
2. Run a loop while `pA != pB`.
3. Move `pA` to `pA.next`. If it becomes null, switch it to `headB`.
4. Move `pB` to `pB.next`. If it becomes null, switch it to `headA`.
5. When both pointers become equal, return `pA`.

### Java Logic
```java
while (pA != pB) {
    pA = (pA == null) ? headB : pA.next;
    pB = (pB == null) ? headA : pB.next;
}

return pA;
```

### Complexity Analysis
- **Time Complexity:** O(m + n)
- **Space Complexity:** O(1)

Where:
- m = Length of List A
- n = Length of List B

### Key Learning
Switching the heads makes both pointers travel the same total distance, helping them meet at the intersection node.

### Important Pattern
Two Pointers + Head Switching.

### Common Mistakes
- Comparing node values instead of node references.
- Forgetting to switch to the other list when a pointer reaches null.
- Using `=` instead of `==` for comparison.
- Adding an unnecessary condition after the while loop.

### Revision Reminder
Remember: When one pointer finishes its list, send it to the other list's head.