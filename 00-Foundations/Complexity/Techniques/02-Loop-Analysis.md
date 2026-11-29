
# Loop Complexity Analysis

## 1. Purpose

Understand how to calculate the number of iterations performed by loops and nested loops.

## 2. Single Loop

```cpp
for (int i = 0; i < n; i++) {
    // O(1)
}
```

Iterations: n

Time Complexity: O(n)

## 3. Constant Increment

```cpp
for (int i = 0; i < n; i += 5) {
    // O(1)
}
```

Iterations: Approximately n/5

Time Complexity: O(n)

## 4. Multiplicative Loop

```cpp
for (int i = 1; i < n; i *= 2) {
    // O(1)
}
```

Values:

1, 2, 4, 8, 16, ...

After k iterations:

2^k >= n

Therefore:

k = O(log n)

Time Complexity: O(log n)

## 5. Divisive Loop

```cpp
for (int i = n; i > 0; i /= 2) {
    // O(1)
}
```

Time Complexity: O(log n)

## 6. Independent Nested Loops

```cpp
for (int i = 0; i < n; i++) {
    for (int j = 0; j < n; j++) {
        // O(1)
    }
}
```

Total iterations:

n * n

Time Complexity: O(n²)

## 7. Dependent Nested Loops

```cpp
for (int i = 0; i < n; i++) {
    for (int j = 0; j <= i; j++) {
        // O(1)
    }
}
```

Total iterations:

1 + 2 + 3 + ... + n

= n(n + 1) / 2

Time Complexity: O(n²)

## 8. Nested Logarithmic Loop

```cpp
for (int i = 0; i < n; i++) {
    for (int j = 1; j < n; j *= 2) {
        // O(1)
    }
}
```

Outer loop: O(n)

Inner loop: O(log n)

Total: O(n log n)

## 9. Two Pointers — Important Analysis

```cpp
int l = 0, r = 0;

while (r < n) {
    r++;

    while (condition) {
        l++;
    }
}
```

A nested-looking loop does not necessarily mean O(n²).

If:

- r moves forward at most n times.
- l moves forward at most n times.
- Neither pointer moves backwards.

Total pointer movements are O(n).

Therefore, total complexity is O(n), assuming constant work per movement.

This is an important amortised counting argument.

## 10. Consecutive Loops

```cpp
for (int i = 0; i < n; i++) {
}

for (int i = 0; i < n * n; i++) {
}
```

Total:

O(n + n²)

Final complexity:

O(n²)

## 11. Important Rules

- Sequential blocks: Add complexity.
- Nested independent loops: Multiply iteration counts.
- Dependent loops: Calculate the actual summation.
- Multiplicative loops: Usually logarithmic.
- Two pointers: Count total pointer movements.
- Always analyse the work inside the loop body.

## 12. Practice

- [ ] Analyse a single linear loop.
- [ ] Analyse a multiplicative loop.
- [ ] Analyse nested independent loops.
- [ ] Analyse dependent nested loops.
- [ ] Analyse nested logarithmic loops.
- [ ] Analyse two-pointer traversal.
- [ ] Analyse sorting followed by traversal.
