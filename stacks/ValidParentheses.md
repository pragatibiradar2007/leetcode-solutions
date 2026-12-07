# Problem: Valid Parentheses

- LeetCode Number: 20
- Difficulty: Easy
- Topic: Stack
- Language: C

## Approach

Use a stack to store opening brackets.

When a closing bracket appears, check whether it
matches the top element of the stack.

If brackets do not match, return false.

If the stack is empty at the end, return true.

## Time Complexity
O(n)

## Space Complexity
O(n)

## Test Cases

Input: "()"
Output: true

Input: "()[]{}"
Output: true

Input: "(]"
Output: false

Input: "([])"
Output: true

Input: "([)]"
Output: false

## Status
Completed