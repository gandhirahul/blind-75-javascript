# Linked List Cycle

[View on YouTube](https://www.youtube.com/shorts/EPlb1XDurH8) · [View on LeetCode](https://leetcode.com/problems/linked-list-cycle/)

O(n) time, O(1) space

```js
var hasCycle = function (head) {
  let slow = head;
  let fast = head;
  while (fast && fast.next) {
    slow = slow.next;
    fast = fast.next.next;
    if (slow === fast) return true;
  }
  return false;
};
```

Set: O(n) time, O(n) space

```js
var hasCycle = function (head) {
  const seen = new Set();
  let curr = head;
  while (curr) {
    if (seen.has(curr)) return true;
    seen.add(curr);
    curr = curr.next;
  }
  return false;
};
```
