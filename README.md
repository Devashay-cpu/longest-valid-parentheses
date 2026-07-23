# Longest Valid Parentheses

## Problem
Given a string containing only '(' and ')', return the length of the longest valid parentheses substring.

## Approach
- Use a stack to store indices.
- Initialize the stack with -1.
- Push indices of '('.
- Pop when ')' is encountered.
- If the stack becomes empty, push the current index.
- Otherwise, calculate the current valid substring length.

## Complexity
- Time: O(n)
- Space: O(n)
