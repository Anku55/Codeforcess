
# Constraints-Based Complexity Estimation

## 1. Purpose

Use input constraints to estimate the required algorithmic complexity before implementation.

Constraints often reveal which algorithmic approaches are feasible.

## 2. Problem-Solving Workflow

1. Read every constraint carefully.
2. Identify maximum n, m, q and test cases.
3. Identify the dominant operation.
4. Count how many times it executes.
5. Include sorting and data-structure costs.
6. Estimate total operations.
7. Check memory requirements.
8. Check integer overflow.
9. If the complexity is too high, look for optimisation or mathematical transformation.

## 3. Common Complexity Patterns

| Structure | Complexity |
|---|---|
| One complete traversal | O(n) |
| Sorting + traversal | O(n log n) |
| All pairs | O(n²) |
| All triplets | O(n³) |
| Binary search for every element | O(n log n) |
| q queries, each scanning n elements | O(nq) |
| Sort n elements + q binary searches | O(n log n + q log n) |

## 4. Multiple Test Cases

Suppose there are t test cases.

If each test case has n elements:

Total complexity may be O(tn).

However, some problems specify:

Σn <= 2 * 10^5

In such cases, analyse the total sum across test cases rather than assuming every test case independently has the maximum n.

## 5. Memory Estimation

Consider:

- Number of arrays.
- Element data types.
- Auxiliary data structures.
- Recursion stack.
- Graph representation.
- DP tables.

For example:

An integer array of 10^6 elements using 4-byte integers requires approximately 4 MB.

A long long array of 10^6 elements requires approximately 8 MB.

These are approximate storage estimates, excluding container overhead.

## 6. Important Questions Before Coding

- [ ] What is the maximum input size?
- [ ] Is there a sum constraint across test cases?
- [ ] What is the dominant operation?
- [ ] How many times does it execute?
- [ ] Is sorting required?
- [ ] Are there nested data-structure operations?
- [ ] Is the memory complexity acceptable?
- [ ] Can arithmetic overflow?
- [ ] Can brute force be optimised?

## 7. Common Mistakes

- Analysing only sample constraints.
- Ignoring the number of test cases.
- Ignoring hidden sorting.
- Assuming every STL operation is O(1).
- Ignoring memory consumption.
- Choosing an algorithm without estimating its complexity.

## 8. Core Principle

Always analyse the maximum possible input, not just the sample input.
