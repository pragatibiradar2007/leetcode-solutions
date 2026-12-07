
# Problem: Best Time to Buy and Sell Stock (Easy)

**Link:** https://leetcode.com/problems/best-time-to-buy-and-sell-stock/

### Approach

Use a variable to store the minimum stock price. Traverse the array and calculate the profit for each day. Update the maximum profit whenever a better profit is found.

### Complexity

- Time: O(n)
- Space: O(1)

### Notes

Tested with increasing and decreasing stock prices. Buying must always happen before selling.
