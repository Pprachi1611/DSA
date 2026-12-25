# 217. Contains Duplicate

**Difficulty:** Easy

**Topic:** Array, HashSet

**Approach:** HashSet + Single Traversal

### Problem
Given an integer array `nums`, return `true` if any value appears at least twice in the array, and return `false` if every element is distinct.

### Intuition
Use a `HashSet` to keep track of elements that have already been visited.

- Traverse the array one element at a time.
- Check whether the current element already exists in the HashSet.
- If it exists, a duplicate is found, so return `true`.
- Otherwise, add the current element to the HashSet.
- If the loop completes without finding duplicates, return `false`.

### Algorithm
1. Create a `HashSet<Integer>`.
2. Traverse the array using a `for` loop.
3. Check whether the current element already exists using `s.contains(nums[i])`.
4. If it exists, return `true`.
5. Otherwise, add the element using `s.add(nums[i])`.
6. If the entire loop completes, return `false`.

### Important Java Logic

**Creating HashSet:**
```java
HashSet<Integer> s = new HashSet<>();
```

**Checking whether element exists:**
```java
if (s.contains(nums[i])) {
    return true;
}
```

**Adding element:**
```java
s.add(nums[i]);
```

**Returning false if no duplicates are found:**
```java
return false;
```

### Complexity Analysis
- **Time Complexity:** O(n) – Traverse the array once. HashSet lookup and insertion take O(1) average time.
- **Space Complexity:** O(n) – HashSet may store all array elements if there are no duplicates.

### Why HashSet?
- HashSet stores only unique elements.
- It provides average O(1) time for `add()` and `contains()`.
- It automatically prevents duplicate elements.
- It helps identify duplicates efficiently without nested loops.

### Key Learning
- Use HashSet to track previously visited elements.
- Always check for an existing element before adding it.
- Return `true` immediately when a duplicate is found.
- Return `false` if the complete traversal finishes without duplicates.

### Common Mistakes
- Adding the element before checking whether it exists.
- Forgetting to return `true` when a duplicate is found.
- Using `nums.length()` instead of `nums.length` in Java.
- Using nested loops unnecessarily, resulting in O(n²) time complexity.

### Important Pattern
**HashSet + Array Traversal (Duplicate Detection)**

### Bonus Java Trick
`HashSet.add()` itself returns a boolean:
- `true` if the element was newly inserted.
- `false` if the element already existed.

```java
if (!s.add(nums[i])) {
    return true;
}
```

This combines checking and insertion into one operation.