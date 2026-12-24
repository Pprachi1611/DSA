# 19. Remove Nth Node From End of List

**Difficulty:** Medium

**Topic:** Linked List, Two Pointers

**Approach:** Fast & Slow Pointers + Dummy Node

### Problem
Given the head of a linked list and an integer `n`, remove the nth node from the end of the list and return the updated head.

### Intuition
Use two pointers (`fast` and `slow`) with a gap of `n` nodes between them.

- Move `fast` ahead by `n` steps.
- Keep `slow` at the dummy node.
- Move both pointers together until `fast.next == null`.
- Now `slow` points to the node just before the node to be deleted.
- Skip the unwanted node by changing the `next` pointer.

### Algorithm
1. Create a dummy node and connect it to the original head.
2. Initialize `slow` and `fast` at the dummy node.
3. Move `fast` forward by `n` steps.
4. Move both pointers one step at a time while `fast.next != null`.
5. Delete the target node using `slow.next = slow.next.next`.
6. Return `dummy.next`.

### Important Java Logic

**Moving fast pointer:**
```java
for (int i = 0; i < n; i++) {
    fast = fast.next;
}
```

**Moving both pointers:**
```java
while (fast.next != null) {
    slow = slow.next;
    fast = fast.next;
}
```

**Deleting the node:**
```java
slow.next = slow.next.next;
```

**Returning updated head:**
```java
return dummy.next;
```

### Complexity Analysis
- **Time Complexity:** O(n)
- **Space Complexity:** O(1)

### Why Dummy Node?
A dummy node is placed before the original head.

It makes deletion easier, especially when the node to be removed is the original head.

### Key Learning
- Maintain a gap of `n` nodes between fast and slow.
- Slow must stop at the node just before the target node.
- Modify `slow.next` to delete a node.
- Use a dummy node to handle head deletion.

### Common Mistakes
- Using `fast != null` instead of `fast.next != null` in the second loop.
- Writing `slow = slow.next.next` instead of `slow.next = slow.next.next`.
- Forgetting to return `dummy.next`.
- Forgetting that both pointers start at the dummy node.

### Important Pattern
Fast & Slow Pointers + Dummy Node.