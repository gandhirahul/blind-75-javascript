# Merge Intervals

[View on LeetCode](https://leetcode.com/problems/merge-intervals/)

Sort by start time, then merge into the last item: O(n log n) time, O(n) space

```js
var merge = function (intervals) {
  intervals.sort((a, b) => a[0] - b[0]);
  const result = [intervals[0]];

  for (const [start, end] of intervals) {
    const last = result[result.length - 1];
    if (start <= last[1]) {
      last[1] = Math.max(last[1], end);
    } else {
      result.push([start, end]);
    }
  }

  return result;
};
```
