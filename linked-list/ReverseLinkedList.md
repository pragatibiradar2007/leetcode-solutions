# Bonus Problem: Reverse Linked List

- LeetCode Number: 206
- Difficulty: Easy
- Topic: Linked Lists
- Language: C

## Approach

Reverse the links between nodes using three pointers:
prev, current, and next.

Also implement a recursive solution by reversing
the remaining list and connecting the nodes backward.

## Iterative Complexity
Time: O(n)
Space: O(1)

## Recursive Complexity
Time: O(n)
Space: O(n)

## Test Cases

Input: [1,2,3,4,5]
Output: [5,4,3,2,1]

Input: [1,2]
Output: [2,1]

Input: []
Output: []

## Status
Completed