# 10 clues, 10 templates

Read the problem, find the clue, copy the template.

Replace the words in CAPITALS with your problem's own rule. Everything else stays the same.

| When you see… | Use |
|---|---|
| "I need a partner for this one" | [Hash map](#1-hash-map) |
| "The order does not matter" | [Counting](#2-counting) |
| Two ends, and something to give up | [Two pointers](#3-two-pointers) |
| A loop, and no extra memory | [Fast and slow pointers](#4-fast-and-slow-pointers) |
| Longest or shortest unbroken piece | [Sliding window](#5-sliding-window) |
| "How many ways?" or "what is the most?", built from smaller answers | [Dynamic programming](#6-dynamic-programming) |
| Each side is a smaller tree | [Recursion on a tree](#7-recursion-on-a-tree) |
| "What is connected to what?" | [DFS on a grid](#8-dfs-on-a-grid) |
| Overlap | [Sort, then merge](#9-sort-then-merge) |
| Numbers keep coming, and you only need the middle | [Two heaps](#10-two-heaps) |

**How to practise:** solve the first problem with the template open. Then close it and solve the next one from memory.

## 1. Hash map

Remember what you have passed, so you never have to look back.

```js
function hashMap(nums) {
  const seen = new Map();
  for (let i = 0; i < nums.length; i++) {
    const need = WHAT_I_NEED;
    if (seen.has(need)) return [seen.get(need), i];
    seen.set(nums[i], i);
  }
}
```

Solution: [Two Sum](solutions/two-sum.md) (`WHAT_I_NEED` is `target - nums[i]`)

Practice: [217. Contains Duplicate](https://leetcode.com/problems/contains-duplicate/) · [128. Longest Consecutive Sequence](https://leetcode.com/problems/longest-consecutive-sequence/)

## 2. Counting

One side adds, the other side takes away. If everything is back to zero, they match.

```js
function sameCounts(FIRST, SECOND) {
  const count = new Map();
  for (const item of FIRST) {
    count.set(item, (count.get(item) || 0) + 1);
  }
  for (const item of SECOND) {
    count.set(item, (count.get(item) || 0) - 1);
  }
  return [...count.values()].every((n) => n === 0);
}
```

Solution: [Valid Anagram](solutions/valid-anagram.md)

Practice: [49. Group Anagrams](https://leetcode.com/problems/group-anagrams/) · [347. Top K Frequent Elements](https://leetcode.com/problems/top-k-frequent-elements/)

## 3. Two pointers

Start at both ends. Each step, drop the side that cannot do any better.

```js
function twoPointers(nums) {
  let left = 0;
  let right = nums.length - 1;
  let best = 0;
  while (left < right) {
    best = Math.max(best, SCORE);
    if (LEFT_IS_DONE) left++;
    else right--;
  }
  return best;
}
```

Solution: [Container With Most Water](solutions/container-with-most-water.md) (`LEFT_IS_DONE` is `nums[left] < nums[right]`)

Practice: [125. Valid Palindrome](https://leetcode.com/problems/valid-palindrome/) · [167. Two Sum II](https://leetcode.com/problems/two-sum-ii-input-array-is-sorted/)

## 4. Fast and slow pointers

One moves one step, the other moves two. In a loop, the fast one always catches the slow one.

```js
function fastAndSlow(head) {
  let slow = head;
  let fast = head;
  while (fast && fast.next) {
    slow = slow.next;
    fast = fast.next.next;
    if (slow === fast) return true; // there is a loop
  }
  return false; // the path ended, and slow is at the middle
}
```

Solution: [Linked List Cycle](solutions/linked-list-cycle.md)

Practice: [876. Middle of the Linked List](https://leetcode.com/problems/middle-of-the-linked-list/) · [142. Linked List Cycle II](https://leetcode.com/problems/linked-list-cycle-ii/)

## 5. Sliding window

The right side grows the window. The left side fixes it.

For the **longest** piece:

```js
function longestWindow(items) {
  let left = 0;
  let best = 0;
  for (let right = 0; right < items.length; right++) {
    while (NEW_ITEM_BREAKS_THE_RULE) {
      REMOVE_LEFT_ITEM;
      left++;
    }
    ADD_NEW_ITEM;
    best = Math.max(best, right - left + 1);
  }
  return best;
}
```

For the **shortest** piece, measure while you shrink:

```js
function shortestWindow(items) {
  let left = 0;
  let best = Infinity;
  for (let right = 0; right < items.length; right++) {
    ADD_NEW_ITEM;
    while (WINDOW_IS_GOOD_ENOUGH) {
      best = Math.min(best, right - left + 1);
      REMOVE_LEFT_ITEM;
      left++;
    }
  }
  return best === Infinity ? 0 : best;
}
```

Solution: [Longest Substring Without Repeating Characters](solutions/longest-substring-without-repeating-characters.md) (the second version on that page is this template)

Practice: [209. Minimum Size Subarray Sum](https://leetcode.com/problems/minimum-size-subarray-sum/) · [424. Longest Repeating Character Replacement](https://leetcode.com/problems/longest-repeating-character-replacement/)

## 6. Dynamic programming

Solve the smallest cases, save the answers, build up.

```js
function buildUp(n) {
  const dp = SMALLEST_ANSWERS;
  for (let i = dp.length; i <= n; i++) {
    dp[i] = ANSWER_FROM_SMALLER_ONES;
  }
  return dp[n];
}
```

Solution: [Climbing Stairs](solutions/climbing-stairs.md) (`ANSWER_FROM_SMALLER_ONES` is `dp[i - 1] + dp[i - 2]`)

Practice: [746. Min Cost Climbing Stairs](https://leetcode.com/problems/min-cost-climbing-stairs/) · [198. House Robber](https://leetcode.com/problems/house-robber/)

## 7. Recursion on a tree

Do your part, and let each side do the same.

To **change** the tree:

```js
function changeTree(node) {
  if (!node) return null;
  DO_YOUR_PART;
  changeTree(node.left);
  changeTree(node.right);
  return node;
}
```

To **get an answer** from the tree:

```js
function askTree(node) {
  if (!node) return EMPTY_ANSWER;
  const left = askTree(node.left);
  const right = askTree(node.right);
  return COMBINE_LEFT_AND_RIGHT;
}
```

Solution: [Invert Binary Tree](solutions/invert-binary-tree.md)

Practice: [104. Maximum Depth of Binary Tree](https://leetcode.com/problems/maximum-depth-of-binary-tree/) · [100. Same Tree](https://leetcode.com/problems/same-tree/)

## 8. DFS on a grid

Find a starting cell, then visit everything connected to it, and mark it so you never count it twice.

```js
const PART = "1";
const VISITED = "0";

function countGroups(grid) {
  let count = 0;
  for (let i = 0; i < grid.length; i++) {
    for (let j = 0; j < grid[0].length; j++) {
      if (grid[i][j] === PART) {
        count++;
        dfs(grid, i, j);
      }
    }
  }
  return count;
}

function dfs(grid, i, j) {
  if (i < 0 || i >= grid.length) return;
  if (j < 0 || j >= grid[0].length) return;
  if (grid[i][j] !== PART) return;
  grid[i][j] = VISITED;
  dfs(grid, i - 1, j);
  dfs(grid, i + 1, j);
  dfs(grid, i, j - 1);
  dfs(grid, i, j + 1);
}
```

Solution: [Number of Islands](solutions/number-of-islands.md)

Practice: [695. Max Area of Island](https://leetcode.com/problems/max-area-of-island/) · [417. Pacific Atlantic Water Flow](https://leetcode.com/problems/pacific-atlantic-water-flow/)

## 9. Sort, then merge

Sort by start. Then each block only has to be compared with the last one you kept.

```js
function mergeBlocks(blocks) {
  blocks.sort((a, b) => a[0] - b[0]);
  const merged = [];
  for (const [start, end] of blocks) {
    const last = merged[merged.length - 1];
    if (last && start <= last[1]) {
      last[1] = Math.max(last[1], end);
    } else {
      merged.push([start, end]);
    }
  }
  return merged;
}
```

Solves: [56. Merge Intervals](https://leetcode.com/problems/merge-intervals/)

Practice: [57. Insert Interval](https://leetcode.com/problems/insert-interval/) · [435. Non-overlapping Intervals](https://leetcode.com/problems/non-overlapping-intervals/)

## 10. Two heaps

Keep the small half on one side and the large half on the other. The middle is always where they meet.

```js
class MedianFinder {
  constructor() {
    this.small = new Heap((a, b) => b - a); // biggest on top
    this.large = new Heap((a, b) => a - b); // smallest on top
  }
  addNum(num) {
    this.small.push(num);
    this.large.push(this.small.pop());
    if (this.large.size() > this.small.size()) {
      this.small.push(this.large.pop());
    }
  }
  findMedian() {
    if (this.small.size() > this.large.size()) return this.small.peek();
    return (this.small.peek() + this.large.peek()) / 2;
  }
}
```

JavaScript has no built-in heap, so here is a small one to copy with it:

```js
class Heap {
  constructor(compare) {
    this.items = [];
    this.compare = compare;
  }
  size() {
    return this.items.length;
  }
  peek() {
    return this.items[0];
  }
  push(item) {
    this.items.push(item);
    let i = this.items.length - 1;
    while (i > 0) {
      const parent = Math.floor((i - 1) / 2);
      if (this.compare(this.items[i], this.items[parent]) >= 0) break;
      this.swap(i, parent);
      i = parent;
    }
  }
  pop() {
    const top = this.items[0];
    const last = this.items.pop();
    if (this.items.length === 0) return top;
    this.items[0] = last;
    let i = 0;
    while (true) {
      const left = 2 * i + 1;
      const right = left + 1;
      let first = i;
      if (left < this.size() && this.compare(this.items[left], this.items[first]) < 0) first = left;
      if (right < this.size() && this.compare(this.items[right], this.items[first]) < 0) first = right;
      if (first === i) return top;
      this.swap(i, first);
      i = first;
    }
  }
  swap(i, j) {
    [this.items[i], this.items[j]] = [this.items[j], this.items[i]];
  }
}
```

Solves: [295. Find Median from Data Stream](https://leetcode.com/problems/find-median-from-data-stream/)

Practice: [1046. Last Stone Weight](https://leetcode.com/problems/last-stone-weight/) (one heap) · [480. Sliding Window Median](https://leetcode.com/problems/sliding-window-median/) (hard)
