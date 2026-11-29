
# C++ STL Complexity Reference

## 1. Sequence Containers

### Vector

| Operation | Complexity |
|---|---|
| Access by index | O(1) |
| push_back() | Amortized O(1) |
| pop_back() | O(1) |
| Insert at arbitrary position | O(n) |
| Erase at arbitrary position | O(n) |
| Traversal | O(n) |
| Size | O(1) |

### Deque

| Operation | Complexity |
|---|---|
| Access by index | O(1) |
| push_front() | O(1) |
| push_back() | O(1) |
| pop_front() | O(1) |
| pop_back() | O(1) |
| Middle insertion | O(n) |

### List

| Operation | Complexity |
|---|---|
| Insert at known iterator | O(1) |
| Erase at known iterator | O(1) |
| Search | O(n) |
| Random access | Not supported |

### String

| Operation | Complexity |
|---|---|
| Access by index | O(1) |
| Traversal | O(n) |
| Append character | Amortized O(1) |
| Insert/erase in middle | O(n) |
| Comparison | O(n) worst case |

---

## 2. Ordered Associative Containers

Containers:

- map
- set
- multimap
- multiset

Typically implemented using balanced search trees.

| Operation | Complexity |
|---|---|
| find() | O(log n) |
| insert() | O(log n) |
| erase() by key | O(log n) |
| lower_bound() | O(log n) |
| upper_bound() | O(log n) |
| begin() | O(1) |
| rbegin() | O(1) |

Important:

- Elements remain ordered.
- Duplicate handling depends on the container.
- Search, insertion and deletion are logarithmic.

---

## 3. Unordered Associative Containers

Containers:

- unordered_map
- unordered_set

| Operation | Average | Worst |
|---|---|---|
| find() | O(1) | O(n) |
| insert() | O(1) | O(n) |
| erase() by key | O(1) | O(n) |

Important:

- Uses hashing.
- Does not maintain sorted order.
- Rehashing can make an individual insertion expensive.
- Performance depends on hash distribution and load factor.

---

## 4. Priority Queue

| Operation | Complexity |
|---|---|
| top() | O(1) |
| push() | O(log n) |
| pop() | O(log n) |
| Build heap using make_heap() | O(n) |

Common CP applications:

- Dijkstra
- Top K elements
- Scheduling
- Greedy algorithms
- K-way merging

---

## 5. Stack and Queue

| Operation | Complexity |
|---|---|
| push() | O(1) |
| pop() | O(1) |
| top() | O(1) |
| front() | O(1) |
| back() | O(1) |
| empty() | O(1) |
| size() | O(1) |

---

## 6. STL Algorithms

| Algorithm | Complexity |
|---|---|
| sort() | O(n log n) comparisons |
| stable_sort() | O(n log n) with sufficient extra memory; otherwise O(n log² n) |
| reverse() | O(n) |
| rotate() | O(n) |
| find() | O(n) |
| count() | O(n) |
| accumulate() | O(n) |
| min_element() | O(n) |
| max_element() | O(n) |
| binary_search() | O(log n) comparisons on random-access iterators |
| lower_bound() | O(log n) comparisons on random-access iterators |
| upper_bound() | O(log n) comparisons on random-access iterators |
| next_permutation() | O(n) worst case |

---

## 7. Important STL Complexity Traps

### Trap 1: Erasing from the Beginning of a Vector

```cpp
v.erase(v.begin());
```

Complexity: O(n)

Because remaining elements must shift.

### Trap 2: Sorting Inside a Loop

```cpp
for (int i = 0; i < n; i++) {
    sort(v.begin(), v.end());
}
```

Complexity:

O(n² log n)

### Trap 3: Unordered Map

```cpp
unordered_map<int, int> mp;
mp[x]++;
```

Average complexity: O(1) per operation.

Worst case: O(n).

### Trap 4: Generic lower_bound on Set

```cpp
lower_bound(s.begin(), s.end(), x);
```

This may require O(n) iterator increments because set iterators are bidirectional.

Prefer:

```cpp
s.lower_bound(x);
```

Complexity: O(log n).

### Trap 5: Copying Containers

```cpp
vector<int> b = a;
```

Complexity:

- Time: O(n)
- Additional space: O(n)

### Trap 6: Passing Large Containers by Value

```cpp
void solve(vector<int> a) {
}
```

Passing by value copies the vector.

Prefer:

```cpp
void solve(const vector<int>& a) {
}
```

When modification is required, use a non-const reference.

---

## 8. Important Revision Points

- [ ] Know vector operation complexities.
- [ ] Understand ordered vs unordered containers.
- [ ] Know map and set complexities.
- [ ] Know unordered_map average and worst-case complexities.
- [ ] Know priority_queue complexities.
- [ ] Understand sorting complexity.
- [ ] Understand lower_bound and upper_bound.
- [ ] Identify hidden container copying.
- [ ] Understand iterator-dependent algorithm complexity.
