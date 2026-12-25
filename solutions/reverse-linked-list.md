# Reverse Linked List

[View on YouTube](https://www.youtube.com/shorts/by4Qzoz9W9c) · [View on LeetCode](https://leetcode.com/problems/reverse-linked-list/)

O(n) time, O(1) space

```js
var reverseList = function (head) {
  let prev = null;
  let curr = head;
  while (curr) {
    const next = curr.next;
    curr.next = prev;
    prev = curr;
    curr = next;
  }
  return prev;
};
```
