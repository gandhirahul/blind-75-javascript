# Rotate Image

[View on LeetCode](https://leetcode.com/problems/rotate-image/)

Transpose, then mirror every row: O(n²) time, O(1) space

```js
var rotate = function (matrix) {
  const n = matrix.length;

  for (let i = 0; i < n; i++) {
    for (let j = i + 1; j < n; j++) {
      const temp = matrix[i][j];
      matrix[i][j] = matrix[j][i];
      matrix[j][i] = temp;
    }
  }

  for (const row of matrix) {
    let left = 0;
    let right = n - 1;
    while (left < right) {
      const temp = row[left];
      row[left] = row[right];
      row[right] = temp;
      left++;
      right--;
    }
  }
};
```

Four numbers at a time, from the outer ring inward: O(n²) time, O(1) space

```js
var rotate = function (matrix) {
  const n = matrix.length;

  for (let top = 0; top < Math.floor(n / 2); top++) {
    const last = n - 1 - top;
    for (let i = top; i < last; i++) {
      const across = n - 1 - i;
      const temp = matrix[top][i];
      matrix[top][i] = matrix[across][top];
      matrix[across][top] = matrix[last][across];
      matrix[last][across] = matrix[i][last];
      matrix[i][last] = temp;
    }
  }
};
```
