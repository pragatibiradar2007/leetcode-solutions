
# Problem: Valid Anagram (Easy)

**Link:** https://leetcode.com/problems/valid-anagram/

### Approach

Use an array of size 26 to count lowercase English letters. Increase the count for characters in the first string and decrease it for characters in the second string. If all counts are zero, the strings are anagrams.

### Complexity

- Time: O(n)
- Space: O(1)

### Notes

Tested with "anagram", "nagaram", "rat", and "car".

For Unicode characters, use a suitable Unicode-aware frequency map instead of a fixed array of 26 letters.
