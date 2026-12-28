# Longest Substring Without Repeating Characters

[View on YouTube](https://www.youtube.com/shorts/whXAj_gch48) · [View on LeetCode](https://leetcode.com/problems/longest-substring-without-repeating-characters/)

Map: O(n) time, O(k) space (k = different characters)

```js
var lengthOfLongestSubstring = function (s) {
  const last = new Map();
  let left = 0, longest = 0;
  for (let right = 0; right < s.length; right++) {
    const char = s[right];
    if (last.has(char)) {
      left = Math.max(left, last.get(char) + 1);
    }
    last.set(char, right);
    longest = Math.max(longest, right - left + 1);
  }
  return longest;
};
```

Set: O(n) time, O(k) space

```js
var lengthOfLongestSubstring = function (s) {
  const seen = new Set();
  let left = 0;
  let longest = 0;
  for (let right = 0; right < s.length; right++) {
    while (seen.has(s[right])) {
      seen.delete(s[left]);
      left++;
    }
    seen.add(s[right]);
    longest = Math.max(longest, right - left + 1);
  }
  return longest;
};
```
