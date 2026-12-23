# LeetCode 1 – Two Sum

**Difficulty:** Easy  
**Topic:** Array + HashMap  
**Pattern:** HashMap / Complement Search  
**Approach:** One-pass HashMap  
**LeetCode:** https://leetcode.com/problems/two-sum/

---

## 1. Problem Understanding

Given an integer array `nums` and an integer `target`, find the indices of two numbers whose sum equals the target.

**Important conditions:**
- Each input has exactly one valid solution.
- The same element cannot be used twice.
- Return the indices, not the actual numbers.

**Example:**

Input:
```java
nums = [2, 7, 11, 15]
target = 9
```

Output:
```java
[0, 1]
```

Because `nums[0] + nums[1] = 2 + 7 = 9`.

---

## 2. Brute Force Approach

Use two nested loops to check every possible pair.

**Logic:**
1. Select one element using the first loop.
2. Select another element using the second loop.
3. Check whether their sum equals the target.
4. If yes, return their indices.

**Complexity:**
- Time: O(n²)
- Auxiliary Space: O(1)

The problem with this approach is that we repeatedly check multiple pairs.

---

## 3. Optimized Approach – HashMap

**Main idea:** Store previously visited numbers and their indices in a HashMap.

Instead of searching for the required second number in the entire array, directly check whether it exists in the HashMap.

### Formula

`complement = target - currentNumber`

### Algorithm

1. Create a HashMap to store number as key and index as value.
2. Traverse the array from left to right.
3. Calculate the complement.
4. Check whether the complement exists in the HashMap.
5. If it exists, return the stored index and current index.
6. Otherwise, insert the current number and its index.
7. Continue until the answer is found.

---

## 4. Java Code

See `Solution.java` for the complete optimized implementation.

---

## 5. Dry Run

Input:
```java
nums = [2, 7, 11, 15]
target = 9
```

| Index | Number | Complement | Action |
|---|---|---|---|
| 0 | 2 | 7 | Not found; store 2 → 0 |
| 1 | 7 | 2 | Found; return [0, 1] |

Final Output:
```java
[0, 1]
```

---

## 6. Complexity Analysis

| Complexity | Value | Explanation |
|---|---|---|
| Time | O(n) expected | One traversal; HashMap operations are O(1) expected |
| Auxiliary Space | O(n) | HashMap may store up to n elements |

---

## 7. Important Concepts Learned

- Array traversal
- HashMap
- Key-value pairs
- Complement calculation
- One-pass optimization
- Time-space trade-off

---

## 8. Common Mistakes

- Returning numbers instead of indices.
- Using the same element twice.
- Inserting the current number before checking its complement.
- Forgetting to return both indices in the correct order.

---

## 9. Interview Explanation

"I use a HashMap to store previously visited numbers along with their indices. For every current number, I calculate its complement by subtracting it from the target. If that complement already exists in the HashMap, I return its stored index and the current index. Otherwise, I store the current number and continue. This reduces the time complexity from O(n²) to O(n) expected time."

---

## 10. Revision Tracker

- [ ] Understand brute force approach
- [ ] Understand HashMap approach
- [ ] Write optimized code without looking
- [ ] Explain the complement formula
- [ ] Explain time and space complexity
- [ ] Solve again after 3 days
- [ ] Solve again after 7 days
- [ ] Solve again after 15 days

---

## 11. Key Memory Trick

**"Find the partner before storing yourself."**

For every number:
1. Calculate complement.
2. Search complement.
3. If found, return answer.
4. Otherwise, store current number.

**Pattern to remember:** HashMap + Complement Search.