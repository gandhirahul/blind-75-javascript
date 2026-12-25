# Two Sum

[View on YouTube](https://www.youtube.com/shorts/vcslpK7Qpc0) · [View on LeetCode](https://leetcode.com/problems/two-sum/)

O(n) time, O(n) space

```js
var twoSum = function (nums, target) {
  const seen = new Map();
  for (let i = 0; i < nums.length; i++) {
    const need = target - nums[i];
    if (seen.has(need)) {
      return [seen.get(need), i];
    }
    seen.set(nums[i], i);
  }
};
```
Brute force: O(n²) time, O(1) space

```js
var twoSum = function (nums, target) {
  for (let i = 0; i < nums.length; i++) {
    for (let j = i + 1; j < nums.length; j++) {
      if (nums[i] + nums[j] === target) {
        return [i, j];
      }
    }
  }
};
```
