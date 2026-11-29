
# Complexity Analysis — Concepts

## 1. Introduction

Complexity analysis estimates how an algorithm's resource requirements grow as the input size increases.

The two primary resources are:

- **Time Complexity:** How the amount of computational work grows.
- **Space Complexity:** How memory usage grows.

In Competitive Programming, constraints provide important clues about the expected algorithm.

Before implementing a solution, estimate the work your approach performs for the maximum input size.

---

## 2. Asymptotic Notations

Let T(n) represent the running time of an algorithm for input size n.

### 2.1 Big O — Upper Bound

T(n) = O(f(n)) means that beyond some input size, the running time is bounded above by a constant multiple of f(n).

It is commonly used to express asymptotic growth or a worst-case upper bound.

### 2.2 Big Omega — Lower Bound

T(n) = Ω(f(n)) means that the running time is bounded below by a positive constant multiple of f(n) for sufficiently large n.

### 2.3 Big Theta — Tight Bound

T(n) = Θ(f(n)) means both O(f(n)) and Ω(f(n)) hold.

It describes a tight asymptotic bound.

### 2.4 Common Complexity Classes

| Complexity | Common Example |
|---|---|
| O(1) | Array access |
| O(log n) | Binary Search |
| O(√n) | Trial division up to square root |
| O(n) | Array traversal |
| O(n log n) | Merge Sort |
| O(n²) | Nested loops |
| O(n³) | Triple nested loops |
| O(2^n) | Subset enumeration |
| O(n!) | Permutation enumeration |

### 2.5 Ignore Constants and Lower-Order Terms

Examples:

- 3n² + 7n + 10 = Θ(n²)
- n log n + 20n = Θ(n log n)
- 500n + 1000 = Θ(n)

Asymptotic simplification ignores constants, but constants can still matter in practical runtime.

---

## 3. Best, Average and Worst Case

### Best Case

The minimum amount of work for an input of size n.

### Average Case

Expected work under a specified input distribution.

### Worst Case

The maximum amount of work among inputs of size n.

Example: Linear Search.

- Best Case: Target is at the first position — O(1).
- Average Case: Θ(n) under common uniform-position assumptions.
- Worst Case: Target is last or absent — O(n).

Always specify which case you are analysing when it changes the result.

---

## 4. Time Complexity of Loops

### 4.1 Single Loop

```cpp
for (int i = 0; i < n; ++i) {
    work();
}
```

The body executes n times.

Complexity: O(n)

### 4.2 Constant-Step Loop

```cpp
for (int i = 0; i < n; i += 3) {
    work();
}
```

Approximately n/3 iterations.

Complexity: O(n)

### 4.3 Multiplicative Loop

```cpp
for (int i = 1; i < n; i *= 2) {
    work();
}
```

The values are:

1, 2, 4, 8, 16, ...

After k iterations:

2^k >= n

Therefore:

k = O(log n)

Complexity: O(log n)

### 4.4 Nested Independent Loops

```cpp
for (int i = 0; i < n; ++i) {
    for (int j = 0; j < n; ++j) {
        work();
    }
}
```

Total iterations:

n × n

Complexity: O(n²)

### 4.5 Dependent Nested Loops

```cpp
for (int i = 0; i < n; ++i) {
    for (int j = 0; j <= i; ++j) {
        work();
    }
}
```

Total iterations:

1 + 2 + 3 + ... + n

= n(n + 1) / 2

Complexity: O(n²)

### 4.6 Linear Loop with Logarithmic Inner Loop

```cpp
for (int i = 0; i < n; ++i) {
    for (int j = n; j > 0; j /= 2) {
        work();
    }
}
```

Outer loop: O(n)

Inner loop: O(log n)

Total: O(n log n)

### 4.7 Consecutive Blocks

If one block takes O(n) and another takes O(n²):

O(n + n²) = O(n²)

The dominant term determines asymptotic complexity.

**Important:** Nested syntax does not automatically mean O(n²). Analyse actual iteration counts.

---

## 5. Space Complexity

Space complexity measures memory growth with input size.

### Types of Space

- Input Space
- Auxiliary Space
- Recursion Stack Space
- Total Space

### 5.1 Constant Auxiliary Space

```cpp
long long sum = 0;

for (int x : a) {
    sum += x;
}
```

Auxiliary Space: O(1)

The input array is excluded from auxiliary space.

### 5.2 Linear Auxiliary Space

```cpp
vector<int> b = a;
```

Copying the array requires O(n) additional memory.

### 5.3 Recursive Stack Space

Recursive calls consume stack memory.

- Recursion depth n: O(n) stack space.
- Recursion depth log n: O(log n) stack space.

Always analyse maximum recursion depth separately from total recursive work.

---

## 6. Recursive Complexity

A recurrence represents the computational work of a recursive algorithm.

### 6.1 Linear Recursion

T(n) = T(n - 1) + O(1)

Complexity: O(n)

### 6.2 Binary Recursion

T(n) = 2T(n - 1) + O(1)

Complexity: O(2^n)

### 6.3 Divide and Conquer

T(n) = 2T(n/2) + O(n)

Complexity: O(n log n)

Example: Merge Sort.

### 6.4 Binary Search Recurrence

T(n) = T(n/2) + O(1)

Complexity: O(log n)

### Methods for Analysing Recurrences

- Recursion Tree
- Substitution Method
- Master Theorem

---

## 7. Amortized Complexity

Amortized analysis studies the cost of a sequence of operations rather than requiring every individual operation to be inexpensive.

### Dynamic Array Example

Consider:

```cpp
vector<int> v;

for (int i = 0; i < n; ++i) {
    v.push_back(i);
}
```

Most push_back operations take constant time.

Occasionally, the vector runs out of capacity and reallocates a larger block of memory.

That individual operation can cost O(n).

However, with geometric capacity growth, total copying over n insertions is O(n).

Therefore:

- Individual worst-case append: O(n)
- Amortized append: O(1)
- Total n appends: O(n)

### Amortized Analysis Methods

1. Aggregate Method
2. Accounting Method
3. Potential Method

Amortized analysis is not the same as average-case probability analysis.

---

## 8. C++ STL Complexity

| Operation | Typical Complexity |
|---|---|
| vector[i] | O(1) |
| vector.push_back() | Amortized O(1) |
| vector.pop_back() | O(1) |
| vector middle insertion | O(n) |
| vector middle deletion | O(n) |
| sort() | O(n log n) comparisons |
| lower_bound() on vector | O(log n) |
| map.find() | O(log n) |
| map.insert() | O(log n) |
| set.find() | O(log n) |
| unordered_map.find() | Average O(1), worst O(n) |
| priority_queue.top() | O(1) |
| priority_queue.push() | O(log n) |
| priority_queue.pop() | O(log n) |
| accumulate() | O(n) |
| reverse() | O(n) |
| next_permutation() | O(n) worst case |

### Important STL Observations

- vector middle insertion requires shifting elements.
- map and set are ordered tree-based containers.
- unordered_map uses hashing and does not maintain sorted order.
- unordered_map operations are average O(1), not guaranteed worst-case O(1).
- priority_queue insertion and deletion take O(log n).
- Generic lower_bound on forward iterators can require O(n) iterator increments.
- Use the member function set.lower_bound(x) for logarithmic lookup in a set.

---

## 9. Constraints-Based Complexity Estimation

Before solving a problem:

1. Read all constraints.
2. Identify maximum n, m and q.
3. Count the number of operations.
4. Include sorting and STL operations.
5. Consider the sum of n across test cases.
6. Estimate memory usage.
7. Check integer overflow.

### Rough Complexity Guidelines

| Maximum n | Common Starting Point |
|---|---|
| n <= 10 | Factorial or subset enumeration may work |
| n <= 20 | O(2^n) may work |
| n <= 100 | O(n³) may work |
| n <= 500 | O(n²) may work |
| n <= 2000 | O(n²) may be possible |
| n <= 10^5 | O(n log n) or O(n) commonly expected |
| n <= 10^6 | Usually seek near-linear solutions |
| n around 10^9 | Consider mathematical or logarithmic approaches |

These are rough heuristics, not guarantees. Time limits, language, constants and number of test cases matter.

---

## 10. Integer Types and Overflow

Common integer types:

- int: commonly 32-bit.
- long long: commonly 64-bit.

Important observations:

- n * n may overflow if both operands are int.
- Use 1LL * n * n when appropriate.
- Check intermediate calculations.
- Be careful with combinatorial values and multiplication.

---

## 11. Common Complexity Mistakes

- Assuming every nested loop is O(n²).
- Ignoring sorting complexity.
- Ignoring vector copying.
- Assuming unordered_map is worst-case O(1).
- Ignoring recursion stack memory.
- Forgetting the total constraints across test cases.
- Ignoring hidden STL operations.
- Confusing amortized and average-case complexity.
- Forgetting integer overflow.
- Assuming theoretical feasibility guarantees practical feasibility.
