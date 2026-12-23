# 141. Linked List Cycle

**Difficulty:** Easy

**Topic:** Linked List, Two Pointers

**Approach:** Floyd's Cycle Detection Algorithm

### Problem
Determine whether a linked list contains a cycle.

### Intuition
Use two pointers to detect whether a cycle exists.

- Slow pointer moves one step.
- Fast pointer moves two steps.
- If both pointers meet, a cycle exists.
- If fast reaches null, no cycle exists.

### Algorithm
1. Initialize slow and fast at head.
2. Move slow by one node.
3. Move fast by two nodes.
4. Check whether both pointers meet.
5. Return true if they meet.
6. Return false if fast reaches null.

### Complexity Analysis
- **Time Complexity:** O(n)
- **Space Complexity:** O(1)

### Key Learning
Floyd's Cycle Detection Algorithm uses two pointers moving at different speeds to detect a cycle without using extra space.

### Important Pattern
Slow & Fast Pointer Technique.