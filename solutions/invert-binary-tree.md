# Invert Binary Tree

[View on YouTube](https://www.youtube.com/shorts/fIWFbFI5YRg) · [View on LeetCode](https://leetcode.com/problems/invert-binary-tree/)

Recursion: O(n) time, O(h) space (h is the height of the tree)

```js
var invertTree = function (root) {
  if (!root) return null;

  const left = root.left;
  root.left = root.right;
  root.right = left;

  invertTree(root.left);
  invertTree(root.right);
  return root;
};
```

Stack, no recursion: O(n) time, O(h) space

```js
var invertTree = function (root) {
  const stack = [root];
  while (stack.length > 0) {
    const node = stack.pop();
    if (!node) continue;

    const left = node.left;
    node.left = node.right;
    node.right = left;

    stack.push(node.left, node.right);
  }
  return root;
};
```
