
# Complexity Analysis — Revision

## 1. Complexity Growth Order

From slower growth to faster growth:

O(1)
<
O(log n)
<
O(√n)
<
O(n)
<
O(n log n)
<
O(n²)
<
O(n³)
<
O(2^n)
<
O(n!)

---

## 2. Quick Loop Revision

| Loop Type | Complexity |
|---|---|
| Single loop | O(n) |
| Constant increment | O(n) |
| Multiplicative loop | O(log n) |
| Divisive loop | O(log n) |
| Two nested n loops | O(n²) |
| Three nested n loops | O(n³) |
| Linear + logarithmic nested | O(n log n) |
| Two pointers, each moving at most n times | O(n) |

---

## 3. Important Summations

### Arithmetic Series

1 + 2 + 3 + ... + n

= n(n + 1) / 2

= O(n²)

### Geometric Series

1 + 2 + 4 + 8 + ... + 2^k

= O(2^k)

### Harmonic Series

1 + 1/2 + 1/3 + ... + 1/n

= O(log n)

---

## 4. Recursive Complexity

| Algorithm / Recurrence | Complexity |
|---|---|
| T(n) = T(n-1) + O(1) | O(n) |
| T(n) = T(n-1) + O(n) | O(n²) |
| T(n) = T(n/2) + O(1) | O(log n) |
| T(n) = 2T(n/2) + O(n) | O(n log n) |
| T(n) = 2T(n-1) + O(1) | O(2^n) |

---

## 5. STL Complexity Reminders

| Operation | Complexity |
|---|---|
| vector[index] | O(1) |
| vector.push_back | Amortized O(1) |
| vector.erase(begin) | O(n) |
| sort | O(n log n) |
| map.find | O(log n) |
| set.find | O(log n) |
| unordered_map.find | Average O(1) |
| priority_queue.push | O(log n) |
| priority_queue.pop | O(log n) |
| priority_queue.top | O(1) |
| accumulate | O(n) |
| reverse | O(n) |

---

## 6. Important Concepts

- Big O: Asymptotic upper bound.
- Omega: Asymptotic lower bound.
- Theta: Tight asymptotic bound.
- Best Case: Minimum work.
- Average Case: Expected work under a specified distribution.
- Worst Case: Maximum work.
- Auxiliary Space: Extra memory used by the algorithm.
- Amortized Analysis: Cost over a sequence of operations.

---

## 7. Common Mistakes

- [ ] Ignoring sorting complexity.
- [ ] Ignoring vector copying.
- [ ] Assuming unordered_map is always O(1).
- [ ] Forgetting recursion stack space.
- [ ] Forgetting sum of n across test cases.
- [ ] Assuming nested loops always mean O(n²).
- [ ] Ignoring the complexity of STL operations.
- [ ] Forgetting overflow in multiplication.

---

## 8. Self-Assessment

Before marking this topic Strong, I should be able to answer:

- [ ] Why is binary search O(log n)?
- [ ] Why is merge sort O(n log n)?
- [ ] Why can a nested two-pointer loop be O(n)?
- [ ] Why is vector append amortized O(1)?
- [ ] What is the difference between O, Omega and Theta?
- [ ] Why is unordered_map not guaranteed O(1)?
- [ ] How do I estimate complexity using constraints?
- [ ] How do I calculate recursion stack space?
- [ ] Why does lower_bound on set differ from set.lower_bound()?

---

## 9. Topic Status

**Current Status:** Not Started

**Target Status:** Strong

| Status | Meaning |
|---|---|
| Not Started | Not revised yet |
| Learning | Revising concepts |
| Practising | Solving exercises |
| First Pass Complete | Fundamentals understood |
| Revisit | Weak areas remain |
| Strong | Can independently analyse unfamiliar code |
