# Climbing Stairs

[View on YouTube](https://www.youtube.com/shorts/YeKZ5VRI9L4) · [View on LeetCode](https://leetcode.com/problems/climbing-stairs/)

DP array: O(n) time, O(n) space

```js
var climbStairs = function (n) {
  const dp = [0, 1, 2];
  for (let i = 3; i <= n; i++) {
    dp[i] = dp[i - 1] + dp[i - 2];
  }
  return dp[n];
};
```

Recursion with memo: O(n) time, O(n) space

```js
var climbStairs = function (n, memo = {}) {
  if (n <= 2) return n;
  if (memo[n]) return memo[n];
  memo[n] = climbStairs(n - 1, memo) + climbStairs(n - 2, memo);
  return memo[n];
};
```
