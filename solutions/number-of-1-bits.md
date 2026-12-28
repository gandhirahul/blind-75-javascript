# Number of 1 Bits

[View on LeetCode](https://leetcode.com/problems/number-of-1-bits/)

Remove the rightmost 1 each round (Brian Kernighan): O(k) time (k = number of 1s), O(1) space

```js
var hammingWeight = function (n) {
  let count = 0;

  while (n !== 0) {
    n = n & (n - 1);
    count++;
  }

  return count;
};
```

Check every bit: always 32 checks, O(1) space

```js
var hammingWeight = function (n) {
  let count = 0;
  for (let i = 0; i < 32; i++) {
    if ((n >> i) & 1) count++;
  }
  return count;
};
```
