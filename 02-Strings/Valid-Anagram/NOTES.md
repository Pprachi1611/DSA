# 242. Valid Anagram

**Difficulty:** Easy

**Topic:** String, Array, Frequency Counting

**Approach:** Character Frequency Counting (Array of Size 26)

### Problem
Given two strings `s` and `t`, return `true` if `t` is an anagram of `s`, and return `false` otherwise.

An anagram is formed by rearranging the characters of another string using every character exactly once.

### Intuition
Use an integer array of size 26 to store the frequency of lowercase English characters.

- First, count the occurrences of every character in string `s`.
- Then, subtract the occurrences of every character in string `t`.
- If both strings contain exactly the same characters with the same frequencies, all array positions will become zero.
- If any frequency is non-zero, the strings are not anagrams.

### Algorithm
1. Check whether the lengths of both strings are equal. If not, return `false`.
2. Create an integer array of size 26.
3. Traverse string `s` and increment the frequency of each character.
4. Traverse string `t` and decrement the frequency of each character.
5. Traverse the frequency array and check whether any value is non-zero.
6. If any value is non-zero, return `false`.
7. If all values are zero, return `true`.

### Important Java Logic

**Checking string lengths:**
```java
if (s.length() != t.length()) {
    return false;
}
```

**Creating frequency array:**
```java
int[] freq = new int[26];
```

**Counting characters in string s:**
```java
for (int i = 0; i < s.length(); i++) {
    freq[s.charAt(i) - 'a']++;
}
```

**Subtracting characters in string t:**
```java
for (int i = 0; i < t.length(); i++) {
    freq[t.charAt(i) - 'a']--;
}
```

**Checking whether all frequencies are zero:**
```java
for (int i = 0; i < 26; i++) {
    if (freq[i] != 0) {
        return false;
    }
}
```

**Returning the result:**
```java
return true;
```

### Understanding the Formula

```java
character - 'a'
```

This converts a lowercase English character into an array index.

| Character | Index |
|---|---:|
| 'a' | 0 |
| 'b' | 1 |
| 'c' | 2 |
| 'd' | 3 |
| ... | ... |
| 'z' | 25 |

Example:
```java
'c' - 'a' = 2
```

This works because lowercase English letters have consecutive character values.

### Complexity Analysis
- **Time Complexity:** O(n) – Two string traversals and one fixed-size array traversal.
- **Space Complexity:** O(1) – The frequency array always contains exactly 26 elements.

### Why Frequency Counting?
- Avoids sorting both strings.
- Avoids using an additional HashMap.
- Allows character frequency comparison in linear time.
- Uses constant extra space for lowercase English letters.

### Key Learning
- Use an array of size 26 for lowercase English character frequencies.
- Increment (`++`) for characters in the first string.
- Decrement (`--`) for characters in the second string.
- If all frequencies become zero, both strings are anagrams.
- Check string lengths before processing.

### Common Mistakes
- Forgetting to check whether both string lengths are equal.
- Using `freq = character - 'a'` instead of `freq[character - 'a']++`.
- Forgetting to decrement frequencies for the second string.
- Using `charAt()` incorrectly.
- Forgetting to check all 26 frequency positions.
- Returning `true` without verifying that all frequencies are zero.

### Important Pattern
**String + Frequency Counting + Character-to-Index Mapping**

### Memory Trick
- First string: **ADD (+1)**
- Second string: **SUBTRACT (-1)**
- Final frequency array: **ALL ZERO = ANAGRAM**