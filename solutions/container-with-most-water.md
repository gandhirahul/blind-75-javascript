# Container With Most Water

[View on YouTube](https://www.youtube.com/shorts/7jYYe1trjhA) · [View on LeetCode](https://leetcode.com/problems/container-with-most-water/)

Two pointers: O(n) time, O(1) space

```js
var maxArea = function (height) {
  let left = 0, right = height.length - 1;
  let best = 0;
  while (left < right) {
    const width = right - left;
    const shorter =
      Math.min(height[left], height[right]);
    const area = width * shorter;
    best = Math.max(best, area);
    if (height[left] < height[right]) left++;
    else right--;
  }
  return best;
};
```

Every pair: O(n²) time, O(1) space (Time Limit Exceeded on LeetCode)

```js
var maxArea = function (height) {
  const n = height.length;
  let best = 0;
  for (let i = 0; i < n; i++) {
    for (let j = i + 1; j < n; j++) {
      const shorter =
        Math.min(height[i], height[j]);
      const area = (j - i) * shorter;
      best = Math.max(best, area);
    }
  }
  return best;
};
```
