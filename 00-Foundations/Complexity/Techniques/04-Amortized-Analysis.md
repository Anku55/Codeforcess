
# Amortized Analysis

## 1. Introduction

Amortized analysis calculates the cost of a sequence of operations.

An individual operation may be expensive, but the average cost per operation over the entire sequence can remain small.

It does not require a probability distribution.

## 2. Dynamic Array Example

Consider:

```cpp
vector<int> v;

for (int i = 0; i < n; i++) {
    v.push_back(i);
}
```

Most push_back operations take O(1).

However, when capacity is exhausted:

1. A larger memory block is allocated.
2. Existing elements are copied.
3. The new element is inserted.

One such operation can cost O(n).

But capacity generally grows geometrically.

For example:

1, 2, 4, 8, 16, 32, ...

Total copying cost:

1 + 2 + 4 + 8 + ... + 2^k

This geometric sum is O(n) over n insertions.

Therefore:

- Worst-case individual append: O(n)
- Amortized append: O(1)
- Total n appends: O(n)

## 3. Aggregate Method

Calculate the total cost of n operations.

If total cost is O(n), then amortized cost per operation is:

O(n) / n = O(1)

## 4. Accounting Method

Charge operations more than their immediate cost.

Store the extra amount as credit.

Use that credit to pay for expensive future operations.

## 5. Potential Method

Define a potential function representing stored credit or accumulated work.

Amortized cost:

Actual Cost + Change in Potential

A suitable potential function allows the total amortized cost to bound the total actual cost.

## 6. Where Amortized Analysis Appears

- Dynamic arrays
- Stack operations with multipop
- Queue using two stacks
- Disjoint Set Union with path compression and union by size/rank
- Other data structures with occasional expensive restructuring

## 7. Important Distinction

| Type | Meaning |
|---|---|
| Worst Case | Maximum cost of an individual operation |
| Average Case | Expected cost under an input distribution |
| Amortized | Cost averaged over a sequence of operations |

## 8. Important Takeaways

- Amortized complexity is not probability-based.
- One operation can still be expensive.
- Total sequence cost is what matters.
- Understand geometric growth in dynamic arrays.
