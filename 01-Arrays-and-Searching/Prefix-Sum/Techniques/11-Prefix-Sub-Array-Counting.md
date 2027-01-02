# Prefix Sum Transformations

## Overview

Prefix Sum Transformation is a technique used to convert complex subarray conditions into equality relationships between prefix indices.

Instead of checking every possible subarray, we mathematically transform the given condition into a form where two prefix states have equal values. We can then use frequency counting or hashing to count valid pairs efficiently.

**Core Idea:**

Transform a subarray condition into:

```text
F(r) = F(l - 1)
```

Then count pairs of prefix indices having equal transformed values.

---

## 1. Fundamental Concept

Consider an array `a` of size `n`.

Define the prefix sum:

```text
pre[i] = a[1] + a[2] + ... + a[i]
```

The sum of a subarray `[l, r]` is:

```text
sum(l, r) = pre[r] - pre[l - 1]
```

Many subarray problems provide additional conditions involving subarray length, indices, or other mathematical expressions.

The objective is to rearrange these conditions so that they can be expressed using transformed prefix values.

## 2. Prefix Sum Transformation

Suppose a problem asks us to count subarrays satisfying:

```text
sum(l, r) = r - l + 1
```

Using prefix sums:

```text
pre[r] - pre[l - 1] = r - l + 1
```

Rearranging:

```text
pre[r] - pre[l - 1] = r - (l - 1)
```

Moving the index terms:

```text
pre[r] - r = pre[l - 1] - (l - 1)
```

Define a transformed prefix value:

```cpp
key[i] = pre[i] - i;
```

The original condition becomes:

```text
key[r] = key[l - 1]
```

Therefore, a subarray is valid if its two corresponding prefix indices have equal transformed values.

---

## 3. Frequency Counting

Once the condition is transformed into an equality, we can group identical transformed prefix values.

Suppose a particular key occurs `k` times.

The number of ways to select two different prefix indices is:

```text
pairs = k * (k - 1) / 2
```

Therefore, the final answer is:

```text
ans = sum(freq[x] * (freq[x] - 1) / 2)
```

Where:

- `x` represents a distinct transformed prefix value.
- `freq[x]` represents its frequency.
- Every pair of equal keys represents one valid subarray.

### Why Do We Include Prefix Index 0?

The initial prefix sum is:

```cpp
pre[0] = 0;
```

Therefore:

```cpp
key[0] = pre[0] - 0 = 0;
```

Including index `0` is essential because it allows us to count valid subarrays beginning at the first array position.

---

## 4. Implementation Approaches

### Approach 1: Prefix Array + Frequency Map

```cpp
vector<int> pre(n + 1, 0);

for (int i = 0; i < n; i++) {
    pre[i + 1] = pre[i] + (s[i] - '0');
}

map<int, long long> freq;

for (int i = 0; i <= n; i++) {
    int key = pre[i] - i;
    freq[key]++;
}

long long ans = 0;

for (auto [key, count] : freq) {
    ans += count * (count - 1) / 2;
}
```

**Complexity:**

- Time: `O(n log n)`
- Space: `O(n)`

### Approach 2: Online Frequency Counting

We can optimize the implementation by counting valid pairs while traversing the array.

Instead of calculating all frequencies first, whenever we encounter a transformed key, the number of previously encountered equal keys tells us how many new valid subarrays end at the current position.

```cpp
unordered_map<int, long long> freq;

long long ans = 0;
int pref = 0;

freq[0] = 1;

for (int i = 0; i < n; i++) {
    pref += s[i] - '0';

    int key = pref - (i + 1);

    ans += freq[key];
    freq[key]++;
}
```

**Complexity:**

- Expected Time: `O(n)`
- Space: `O(n)`

---

## 5. Generalized Mathematical Pattern

The most important part of this technique is not the specific transformation `prefix_sum - index`.

Consider a more general condition:

```text
pre[r] - pre[l - 1] = f(r) - f(l - 1)
```

Rearranging:

```text
pre[r] - f(r) = pre[l - 1] - f(l - 1)
```

Define:

```cpp
key[i] = pre[i] - f(i);
```

Now the condition becomes:

```text
key[r] = key[l - 1]
```

This means the same technique can be applied whenever a subarray condition can be represented as a difference of two prefix-index functions.

### Recognition Pattern

Whenever you encounter:

```text
pre[r] - pre[l - 1] = f(r) - f(l - 1)
```

Think:

1. Move all terms associated with index `r` to one side.
2. Move all terms associated with index `l - 1` to the other side.
3. Define a transformed prefix key.
4. Count equal keys using a frequency map.

---

## 6. When to Use This Technique

Look for the following patterns in competitive programming problems:

- Count subarrays whose sum equals their length.
- Count subarrays satisfying an equality between sum and index differences.
- Conditions involving prefix sums and subarray lengths.
- Conditions that can be rearranged into `F(r) = F(l - 1)`.
- Counting pairs of prefix indices with identical transformed states.

**Important:** Do not apply this transformation blindly. First prove that the original subarray condition is mathematically equivalent to the transformed equality.

---

## 7. Common Mistakes

| Mistake | Explanation |
|---|---|
| Ignoring prefix index 0 | Misses subarrays starting at the first position. |
| Incorrect index conversion | Remember that the left prefix index is `l - 1`. |
| Integer overflow | Pair counts can exceed the 32-bit integer limit. |
| Counting the same prefix index twice | Only distinct prefix indices form valid pairs. |
| Incorrect transformation | Always derive the equality algebraically. |

Use `long long` for frequency counts and the final answer when the number of valid pairs can be large.

---

## 8. Practice Problems

| Problem | Rating | Primary Technique | Status |
|---|---:|---|---|
| [1398C - Good Subarrays](https://codeforces.com/problemset/problem/1398/C) | 1400 | Prefix Sum Transformation + Frequency Counting | Solved |

---

## 9. Complexity Summary

| Approach | Time Complexity | Space Complexity |
|---|---|---|
| Prefix Array + `map` | `O(n log n)` | `O(n)` |
| Prefix Array + `unordered_map` | Expected `O(n)` | `O(n)` |
| Online Frequency Counting | Expected `O(n)` | `O(n)` |

---

## 10. Key Takeaways

1. Convert subarray conditions into prefix sum equations.
2. Look for mathematical expressions that can be separated by prefix indices.
3. Define a transformed prefix key.
4. Equal transformed keys represent valid pairs of prefix indices.
5. Use frequency counting to calculate the number of valid subarrays.
6. Include the initial prefix state at index `0`.
7. Consider integer overflow when calculating combinations.

### Core Formulas to Remember

```cpp
// General transformation
key[i] = pre[i] - f(i);

// Special case: subarray sum equals subarray length
key[i] = pre[i] - i;

// Count pairs of equal transformed values
ans += freq[key];
```

**The central idea:** Transform a subarray condition into equality between two prefix states, then count equal states efficiently.