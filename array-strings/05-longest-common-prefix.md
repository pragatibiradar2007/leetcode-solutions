
# Problem: Longest Common Prefix (Easy)

**Link:** https://leetcode.com/problems/longest-common-prefix/

### Approach

Compare each character of the first string with the corresponding characters of all other strings. If any character does not match, return the prefix found so far.

### Complexity

- Time: O(n × m)
- Space: O(1)

### Notes

Tested with ["flower","flow","flight"] and ["dog","racecar","car"].
