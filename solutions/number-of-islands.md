# Number of Islands

[View on LeetCode](https://leetcode.com/problems/number-of-islands/)

DFS, turning every visited 1 into a 0: O(rows × cols) time, O(rows × cols) space (the call stack, when everything is land)

```js
var numIslands = function (grid) {
  const rows = grid.length;
  const cols = grid[0].length;
  let count = 0;
  for (let i = 0; i < rows; i++) {
    for (let j = 0; j < cols; j++) {
      if (grid[i][j] === "1") {
        count++;
        dfs(grid, i, j);
      }
    }
  }
  return count;
};

function dfs(grid, i, j) {
  if (i < 0 || i >= grid.length)
    return;
  if (j < 0 || j >= grid[0].length)
    return;
  if (grid[i][j] === "0") return;
  grid[i][j] = "0";
  dfs(grid, i - 1, j);
  dfs(grid, i + 1, j);
  dfs(grid, i, j - 1);
  dfs(grid, i, j + 1);
}
```

BFS with a queue: O(rows × cols) time, no deep recursion, so a very large island can't overflow the call stack

```js
var numIslands = function (grid) {
  const rows = grid.length;
  const cols = grid[0].length;
  let count = 0;
  for (let i = 0; i < rows; i++) {
    for (let j = 0; j < cols; j++) {
      if (grid[i][j] === "1") {
        count++;
        bfs(grid, i, j);
      }
    }
  }
  return count;
};

function bfs(grid, i, j) {
  const queue = [[i, j]];
  grid[i][j] = "0";
  for (const [r, c] of queue) {
    for (const [x, y] of [[r - 1, c], [r + 1, c], [r, c - 1], [r, c + 1]]) {
      if (grid[x]?.[y] === "1") {
        grid[x][y] = "0";
        queue.push([x, y]);
      }
    }
  }
}
```
