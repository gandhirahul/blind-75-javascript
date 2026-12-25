# Valid Anagram

[View on YouTube](https://www.youtube.com/shorts/DcDWnUqc1FU) · [View on LeetCode](https://leetcode.com/problems/valid-anagram/)

O(n) time, O(1) space

```js
var isAnagram = function (s, t) {
  if (s.length !== t.length) return false;
  const freq = new Array(26).fill(0);
  for (let i = 0; i < s.length; i++) {
    freq[s.charCodeAt(i) - 97]++;
    freq[t.charCodeAt(i) - 97]--;
  }
  return freq.every((n) => n === 0);
};
```

Map, also works for Unicode: O(n) time, O(n) space

```js
var isAnagram = function (s, t) {
  if (s.length !== t.length) return false;
  const freq = new Map();
  for (const c of s) {
    freq.set(c, (freq.get(c) || 0) + 1);
  }
  for (const c of t) {
    freq.set(c, (freq.get(c) || 0) - 1);
  }
  const counts = [...freq.values()];
  return counts.every((n) => n === 0);
};
```

Sort: O(n log n) time, O(n) space

```js
var isAnagram = function (s, t) {
  if (s.length !== t.length) return false;
  return s.split("").sort().join("") === t.split("").sort().join("");
};
```
