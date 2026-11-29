
# Recursive Complexity Analysis

## 1. Purpose

Understand how to calculate time and space complexity of recursive algorithms.

## 2. Recurrence Relation

A recurrence relation describes the computational work of a recursive algorithm.

General form:

T(n) = Recursive Work + Non-Recursive Work

## 3. Linear Recursion

```cpp
void solve(int n) {
    if (n == 0) return;

    solve(n - 1);
}
```

Recurrence:

T(n) = T(n - 1) + O(1)

Time Complexity: O(n)

Recursion Stack: O(n)

## 4. Binary Recursion

```cpp
void solve(int n) {
    if (n == 0) return;

    solve(n - 1);
    solve(n - 1);
}
```

Recurrence:

T(n) = 2T(n - 1) + O(1)

Time Complexity: O(2^n)

Recursion Stack: O(n)

## 5. Divide and Conquer

```cpp
void solve(int n) {
    if (n <= 1) return;

    solve(n / 2);
    solve(n / 2);

    // O(n) work
}
```

Recurrence:

T(n) = 2T(n/2) + O(n)

Time Complexity: O(n log n)

## 6. Binary Search

```cpp
int binarySearch(int l, int r) {
    if (l > r) return -1;

    int mid = l + (r - l) / 2;

    // One recursive call on half
}
```

Recurrence:

T(n) = T(n/2) + O(1)

Time Complexity: O(log n)

Recursion Stack: O(log n)

## 7. Common Recurrence Relations

| Recurrence | Time Complexity |
|---|---|
| T(n) = T(n-1) + O(1) | O(n) |
| T(n) = T(n-1) + O(n) | O(n²) |
| T(n) = T(n/2) + O(1) | O(log n) |
| T(n) = 2T(n/2) + O(n) | O(n log n) |
| T(n) = 2T(n/2) + O(1) | O(n) |
| T(n) = 2T(n-1) + O(1) | O(2^n) |

## 8. Methods of Solving Recurrences

### A. Substitution Method

Expand the recurrence repeatedly and identify the pattern.

### B. Recursion Tree

Visualise recursive calls as a tree.

Analyse:

- Number of levels.
- Work per level.
- Total work across all levels.

### C. Master Theorem

For:

T(n) = aT(n/b) + f(n)

Where:

- a = Number of recursive subproblems.
- b = Factor by which input size reduces.
- f(n) = Non-recursive work.

Compare f(n) with:

n^(log_b(a))

Use the Master Theorem only when its assumptions apply.

## 9. Time Complexity vs Stack Space

Time complexity measures total computational work.

Stack space depends on maximum active recursion depth.

Example:

Binary Search:

- Time: O(log n)
- Stack: O(log n)

Merge Sort:

- Time: O(n log n)
- Auxiliary merge storage: O(n)
- Recursion stack: O(log n)

## 10. Important Observations

- Number of recursive calls affects total work.
- Maximum recursion depth affects stack space.
- A recursion tree's total nodes and its height measure different things.
- Recursive calls may generate overlapping subproblems.
- Memoization can reduce repeated work.
