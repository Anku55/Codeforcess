# Competitive Programming Techniques Handbook

A reference for algorithmic problem-solving techniques used in **LeetCode and Codeforces**. The goal is to recognize the structure of a problem, choose an appropriate tool, and understand why that tool works—not to memorize templates blindly.

> **How to use this repository:** Pick one technique, learn its invariant/derivation, implement it from scratch, solve the practice problems, and record the key observation that made each problem solvable.

## Contents

- [How to study a technique](#how-to-study-a-technique)
- [1. Arrays, ranges and combinatorics](#1-arrays-ranges-and-combinatorics)
- [2. Stack and queue techniques](#2-stack-and-queue-techniques)
- [3. Binary search and optimization search](#3-binary-search-and-optimization-search)
- [4. Greedy techniques](#4-greedy-techniques)
- [5. Dynamic programming](#5-dynamic-programming)
- [6. Graph and tree techniques](#6-graph-and-tree-techniques)
- [7. Mathematics and number theory](#7-mathematics-and-number-theory)
- [8. String algorithms](#8-string-algorithms)
- [9. Data structures and query processing](#9-data-structures-and-query-processing)
- [10. Advanced algorithmic paradigms](#10-advanced-algorithmic-paradigms)
- [11. Problem-solving and proof techniques](#11-problem-solving-and-proof-techniques)
- [Problem recognition cheat sheet](#problem-recognition-cheat-sheet)
- [Progress tracker](#progress-tracker)

## How to study a technique

For every technique, maintain these notes:

1. **Intuition:** What repeated work or difficult structure does it remove?
2. **Recognition clues:** What constraints, wording, or mathematical property suggest it?
3. **Invariant / proof:** What must remain true after every operation?
4. **Complexity:** Time and space, including preprocessing.
5. **Implementation:** Write a clean C++ implementation without copying a template.
6. **Failure cases:** Test duplicates, negative values, empty ranges, boundaries, and maximum constraints where applicable.
7. **Problem note:** Save the key observation—not just the final code.

The Codeforces practice sets below contain **8 representative problems per major family**. A problem may use multiple techniques; the listed family is the primary learning theme, not a claim that the problem uses only that technique. Problem ratings and tags can change or vary by interpretation, so use the problem statement and editorial to confirm the intended approach.

---

## 1. Arrays, ranges and combinatorics

| Technique | Core idea / when it helps |
|---|---|
| Contribution technique | Count how many times an element, pair, or position contributes to the final answer instead of enumerating every object. |
| Prefix sum | Answer static range-sum queries or transform subarray sums into prefix differences. |
| Suffix sum | Precompute information from the right side of each position. |
| Prefix/suffix decomposition | Combine independent information from the left and right of a position. |
| Difference array | Apply many range additions/updates, then reconstruct the final array with prefix sums. |
| Two pointers | Move two indices monotonically, often after sorting or when a window condition is monotonic. |
| Sliding window | Maintain aggregate information for a contiguous range while extending and shrinking it. |
| Meet in the middle | Split an exponential search space into two halves, commonly reducing roughly `2^n` to `2^(n/2)`. |
| Coordinate compression | Replace large values with compact sorted ranks while preserving order/equality. |
| Sweep line | Sort events by coordinate/time and maintain the active state while moving across them. |
| Offline query processing | Reorder queries so that updates or preprocessing can be shared. |
| Mo's algorithm | Reorder static range queries into blocks to minimize pointer movement. |
| Kadane's algorithm | Maintain the best subarray ending at the current position. |
| Cyclic sort / index placement | Exploit a small bounded value domain where values belong at predictable indices. |
| Dutch National Flag | Partition elements into three ordered categories in linear time. |
| Frequency counting | Replace repeated scans with counts or frequency maps. |
| Invariant-based array processing | Maintain a property that makes each next operation safe or optimal. |
| Sorting + greedy | Sort to expose order, adjacency, or a useful exchange argument. |
| Complementary counting | Count all possibilities and subtract the invalid/unwanted ones. |

### Codeforces practice (8)

1. [1793D — Moscow Gorillas](https://codeforces.com/problemset/problem/1793/D) — permutation ranges / counting contributions.
2. [1826D — Running Miles](https://codeforces.com/problemset/problem/1826/D) — prefix/suffix best values and decomposition.
3. [1000D — Yet Another Problem On a Subsequence](https://codeforces.com/problemset/problem/1000/D) — combinatorial counting and DP.
4. [1352C — K-th Not Divisible by n](https://codeforces.com/problemset/problem/1352/C) — arithmetic counting and binary search.
5. [279B — Books](https://codeforces.com/problemset/problem/279/B) — sliding window / two pointers.
6. [600C — Make Palindrome](https://codeforces.com/problemset/problem/600/C) — frequency counting and parity.
7. [166E — Tetrahedron](https://codeforces.com/problemset/problem/166/E) — state counting / recurrence.
8. [525E — Anya and Cubes](https://codeforces.com/problemset/problem/525/E) — meet in the middle.

## 2. Stack and queue techniques

| Technique | Core idea / when it helps |
|---|---|
| Monotonic stack | Maintain increasing/decreasing values to find nearest greater/smaller boundaries. |
| Monotonic queue / deque | Maintain a window's minimum or maximum in amortized O(1) per element. |
| Next greater/smaller element | Find the nearest index on one side satisfying an ordering relation. |
| Previous greater/smaller element | The corresponding left-side boundary query. |
| Histogram / boundary technique | Use nearest-smaller boundaries to calculate maximal rectangle/width contributions. |
| Cartesian tree | Encode range minima/maxima as a tree using a monotonic stack. |
| Lazy deletion | Keep stale heap/deque entries and discard them when they reach the top/front. |
| Stack simulation | Model nested operations, matching, undo, or parsing. |
| Min stack / max stack | Maintain an aggregate extremum alongside ordinary stack operations. |

### Codeforces practice (8)

1. [5C — Longest Regular Bracket Sequence](https://codeforces.com/problemset/problem/5/C) — stack / bracket boundaries.
2. [547B — Mike and Feet](https://codeforces.com/problemset/problem/547/B) — monotonic stack and range contribution.
3. [1730C — Minimum Notation](https://codeforces.com/problemset/problem/1730/C) — monotonic processing of digits / stack-style reasoning.
4. [1132F — Clear the String](https://codeforces.com/problemset/problem/1132/F) — interval DP with removable runs.
5. [1313C2 — Skyscrapers (hard version)](https://codeforces.com/problemset/problem/1313/C2) — monotonic stack with prefix/suffix contributions.
6. [1913D — Array Collapse](https://codeforces.com/problemset/problem/1913/D) — monotonic stack + DP.
7. [1436E — Complicated Computations](https://codeforces.com/problemset/problem/1436/E) — next/previous occurrence structure and ordered processing.
8. [188H — Stack](https://codeforces.com/problemset/problem/188/H) — stack operations and expression-style processing.

## 3. Binary search and optimization search

| Technique | Core idea / when it helps |
|---|---|
| Classic binary search | Find a value in sorted data. |
| Lower bound / upper bound | Find the first element `>= x` or first element `> x`. |
| Binary search on answer | Search the answer space when feasibility is monotonic. |
| First true / last true | Find the boundary of a monotonic Boolean predicate. |
| Parallel binary search | Binary-search many queries simultaneously while sharing offline processing. |
| Ternary search | Optimize a unimodal function over a discrete or continuous domain. |
| Floating-point binary search | Approximate a continuous answer to a required precision. |
| Binary search on prefix / partition | Find the earliest prefix or split satisfying a monotonic condition. |
| Exponential search | Discover a valid upper bound before binary search. |
| Parametric search | Convert an optimization objective into a decision/feasibility problem. |

### Codeforces practice (8)

1. [474B — Worms](https://codeforces.com/problemset/problem/474/B) — prefix sums + lower_bound.
2. [706B — Interesting drink](https://codeforces.com/problemset/problem/706/B) — upper_bound queries.
3. [371C — Hamburgers](https://codeforces.com/problemset/problem/371/C) — binary search on answer.
4. [670D1 — Magic Powder - 1](https://codeforces.com/problemset/problem/670/D1) — feasibility check on answer.
5. [1201C — Maximum Median](https://codeforces.com/problemset/problem/1201/C) — maximize a minimum with a budget.
6. [1613C — Poisoned Dagger](https://codeforces.com/problemset/problem/1613/C) — minimum feasible damage.
7. [1370D — Odd-Even Subsequence](https://codeforces.com/problemset/problem/1370/D) — binary search + greedy feasibility.
8. [1997D — Maximize the Root](https://codeforces.com/problemset/problem/1997/D) — tree feasibility / binary-search-style reasoning.

## 4. Greedy techniques

| Technique | Core idea / when it helps |
|---|---|
| Exchange argument | Prove an optimal solution can be transformed to use the greedy choice without worsening it. |
| Interval scheduling | Select compatible intervals using a proven ordering. |
| Earliest finishing time | A classic rule for maximizing the number of non-overlapping intervals. |
| Greedy by ratio | Rank choices by value/cost only when the problem's structure proves this is valid. |
| Extremal choice | Choose the smallest/largest available item when a proof supports it. |
| Greedy with heap | Maintain the best currently available candidate dynamically. |
| Greedy with sorting | Sort to expose the order in which decisions should be made. |
| Two-ended greedy | Make choices from both ends of a sequence. |
| Constructive greedy | Build a valid/optimal object while preserving constraints. |
| Local-to-global proof | Establish why a sequence of local choices yields a global optimum. |

### Codeforces practice (8)

1. [160A — Twins](https://codeforces.com/problemset/problem/160/A) — sorting + greedy.
2. [230A — Dragons](https://codeforces.com/problemset/problem/230/A) — process feasible choices in sorted order.
3. [492B — Vanya and Lanterns](https://codeforces.com/problemset/problem/492/B) — sort positions and inspect gaps.
4. [706C — Hard Problem](https://codeforces.com/problemset/problem/706/C) — greedy-looking choices with DP validation.
5. [1294A — Collecting Coins](https://codeforces.com/problemset/problem/1294/A) — balancing and parity.
6. [1353C — Board Moves](https://codeforces.com/problemset/problem/1353/C) — layer-wise contribution counting.
7. [1665C — Tree Infection](https://codeforces.com/problemset/problem/1665/C) — sorting + greedy scheduling.
8. [1914C — Quests](https://codeforces.com/problemset/problem/1914/C) — prefix maximum + greedy allocation.

## 5. Dynamic programming

| Technique | Core idea / when it helps |
|---|---|
| State compression | Remove redundant dimensions or encode a smaller sufficient state. |
| Bitmask DP | Represent subsets with bitmasks, often for small `n`. |
| Digit DP | Count integers in a range satisfying digit constraints. |
| Tree DP | Compute answers by combining child/subtree states. |
| Rerooting DP | Reuse information to calculate the answer for every possible root. |
| Interval DP | Solve a segment by combining answers of smaller segments. |
| Subsequences DP | Track the best/count of subsequences ending in a state/value. |
| String DP | LCS, edit distance, alignment, and related state transitions. |
| DAG DP | Evaluate states in topological order. |
| SOS DP | Aggregate a value over all submasks/supermasks. |
| Profile / broken-profile DP | Encode the frontier of a grid tiling or placement process. |
| Knapsack DP | Track achievable value/cost under a capacity or selection constraint. |
| Divide-and-conquer DP optimization | Reduce transition work when the optimum split has monotonicity. |
| Convex hull trick | Optimize transitions that are minima/maxima of lines. |
| Li Chao tree DP | Maintain/query lines when slopes or insertion order are unrestricted. |
| Monotonic queue DP | Optimize transitions over a sliding range. |
| Prefix/suffix-optimized DP | Precompute aggregates to accelerate transitions. |
| Bitset DP | Use machine-word parallelism for Boolean/subset transitions. |
| Lagrangian relaxation | Replace a constrained objective with a parameterized penalty. |
| Probability / expected-value DP | Compute state probabilities or expected outcomes. |
| Game DP | Model optimal play with win/lose or score states. |
| DP + binary search | Combine a feasibility DP with answer search or optimize transition boundaries. |

### Codeforces practice (8)

1. [455A — Boredom](https://codeforces.com/problemset/problem/455/A) — house-robber-style DP.
2. [474D — Flowers](https://codeforces.com/problemset/problem/474/D) — one-dimensional DP + prefix sums.
3. [189A — Cut Ribbon](https://codeforces.com/problemset/problem/189/A) — unbounded knapsack.
4. [698A — Vacations](https://codeforces.com/problemset/problem/698/A) — state DP.
5. [977F — Consecutive Subsequence](https://codeforces.com/problemset/problem/977/F) — DP + hashing/indexing.
6. [1324E — Sleeping Schedule](https://codeforces.com/problemset/problem/1324/E) — state-transition DP.
7. [525E — Anya and Cubes](https://codeforces.com/problemset/problem/525/E) — meet in the middle + subset choices.
8. [607B — Zuma](https://codeforces.com/problemset/problem/607/B) — interval DP.

## 6. Graph and tree techniques

| Technique | Core idea / when it helps |
|---|---|
| DFS / BFS | Traverse components, layers, and reachability. |
| Topological sorting | Process dependencies in a DAG. |
| DSU / Union-Find | Maintain connected components under edge additions. |
| DSU on tree | Answer subtree queries by retaining the largest child's data and merging smaller data. |
| Small-to-large merging | Merge smaller containers into larger ones to bound repeated movement. |
| Heavy-light decomposition | Split tree paths into O(log n) heavy-chain segments. |
| Centroid decomposition | Recursively decompose a tree around centroids. |
| Euler tour / flattening | Represent subtrees as contiguous intervals. |
| Binary lifting | Jump to ancestors or apply repeated transitions. |
| LCA | Find the lowest common ancestor of two tree nodes. |
| Rerooting | Transfer DP information across edges to answer for all roots. |
| Tree diameter | Find a longest path in a tree. |
| Virtual tree | Compress a tree to a small set of important vertices and connecting LCAs. |
| Low-link | Find bridges, articulation points, and biconnected structure. |
| SCC | Condense strongly connected components into a DAG. |
| Shortest paths | Dijkstra, Bellman-Ford, Floyd-Warshall, and specialized variants. |
| 0-1 BFS | Find shortest paths when edge weights are only zero or one. |
| Multi-source BFS | Run BFS from a set of starting vertices. |
| Bidirectional BFS | Search from source and target simultaneously in suitable state spaces. |
| Eulerian path/circuit | Traverse each edge exactly once when degree/connectivity conditions hold. |
| Max flow / min cut | Model capacity-constrained routing and matching reductions. |
| Matching | Find disjoint pairings in bipartite/general graphs. |
| Potentials / reduced costs | Reweight edges while preserving shortest-path comparisons. |

### Codeforces practice (8)

1. [580C — Kefa and Park](https://codeforces.com/problemset/problem/580/C) — DFS on trees.
2. [1328E — Tree Queries](https://codeforces.com/problemset/problem/1328/E) — LCA / depth and ancestor reasoning.
3. [1337C — Linova and Kingdom](https://codeforces.com/problemset/problem/1337/C) — tree contribution + greedy.
4. [191C — Fools and Roads](https://codeforces.com/problemset/problem/191/C) — tree paths + difference accumulation.
5. [600E — Lomsat gelral](https://codeforces.com/problemset/problem/600/E) — DSU on tree / small-to-large.
6. [1114F — Please, another Queries on Array?](https://codeforces.com/problemset/problem/1114/F) — segment tree with number-theoretic state (tree/data-structure crossover).
7. [1110F — Nearest Leaf](https://codeforces.com/problemset/problem/1110/F) — tree traversal + range structure.
8. [1515F — Phoenix and Earthquake](https://codeforces.com/problemset/problem/1515/F) — DSU / constructive graph processing.

## 7. Mathematics and number theory

| Technique | Core idea / when it helps |
|---|---|
| GCD / Euclidean algorithm | Compute greatest common divisors efficiently. |
| Extended Euclid | Find integer coefficients and solve linear Diophantine equations. |
| Modular arithmetic | Perform calculations under a modulus. |
| Modular inverse | Divide modulo a prime or suitable coprime modulus. |
| Binary exponentiation | Compute powers in logarithmic time. |
| Sieve of Eratosthenes | Precompute primes up to a limit. |
| Linear sieve | Generate primes and multiplicative-function values efficiently. |
| Inclusion-exclusion | Correct overcounting among overlapping sets/events. |
| Combinatorics / nCr | Count selections, arrangements, and distributions. |
| Catalan numbers | Count balanced/recursive structures. |
| Möbius inversion | Invert divisor-sum relationships. |
| Euler totient | Count integers coprime to a given integer. |
| Chinese remainder theorem | Solve compatible systems of congruences. |
| Pigeonhole principle | Prove that some value/state must repeat or exist. |
| Invariants and parity | Use quantities preserved by allowed operations. |
| Harmonic grouping | Group equal values of floor-division expressions. |
| Floor-sum optimization | Evaluate sums involving floor divisions efficiently. |
| Linear Diophantine equations | Solve integer solutions to linear equations. |

### Codeforces practice (8)

1. [300C — Beautiful Numbers](https://codeforces.com/problemset/problem/300/C) — combinatorics + modular arithmetic.
2. [895C — Square Subsets](https://codeforces.com/problemset/problem/895/C) — bitmask linear algebra / number theory.
3. [451E — Devu and Flowers](https://codeforces.com/problemset/problem/451/E) — inclusion-exclusion.
4. [111B — Petya and Divisors](https://codeforces.com/problemset/problem/111/B) — divisors / number theory.
5. [1295D — Same GCDs](https://codeforces.com/problemset/problem/1295/D) — Euler totient.
6. [1485C — Floor and Mod](https://codeforces.com/problemset/problem/1485/C) — floor-division grouping.
7. [1244C — The Football Season](https://codeforces.com/problemset/problem/1244/C) — linear Diophantine equation.
8. [1553D — Backspace](https://codeforces.com/problemset/problem/1553/D) — parity / greedy state reasoning.

## 8. String algorithms

| Technique | Core idea / when it helps |
|---|---|
| KMP | Match a pattern using the prefix-function and avoid rechecking characters. |
| Z-algorithm | Compute the longest prefix match starting at every position. |
| Manacher | Find palindromic substring radii in linear time. |
| Rolling hash | Compare substrings efficiently with collision risk. |
| Trie | Store strings by prefixes and support prefix queries. |
| Aho-Corasick | Match many patterns in one text traversal. |
| Suffix array | Sort suffixes lexicographically. |
| LCP array | Compute common-prefix lengths of adjacent suffixes. |
| Suffix automaton | Represent all substrings compactly and answer substring questions. |
| Eertree / palindromic tree | Represent distinct palindromic substrings. |
| Prefix function | Find borders, periods, and repeated-prefix structure. |
| Lyndon factorization | Decompose a string into Lyndon words. |

### Codeforces practice (8)

1. [126B — Password](https://codeforces.com/problemset/problem/126/B) — prefix function / borders.
2. [432D — Prefixes and Suffixes](https://codeforces.com/problemset/problem/432/D) — prefix function + occurrence counting.
3. [271D — Good Substrings](https://codeforces.com/problemset/problem/271/D) — hashing / substring distinctness.
4. [514C — Watto and Mechanism](https://codeforces.com/problemset/problem/514/C) — hashing / trie-style lookup.
5. [535D — Tavas and Malekas](https://codeforces.com/problemset/problem/535/D) — prefix matching / overlap constraints.
6. [827A — String Reconstruction](https://codeforces.com/problemset/problem/827/A) — string placement + DSU next-unfilled.
7. [113B — Petr#](https://codeforces.com/problemset/problem/113/B) — substring hashing / prefix-suffix constraints.
8. [1537E2 — Erase and Extend (Hard Version)](https://codeforces.com/problemset/problem/1537/E2) — lexicographic string construction.

## 9. Data structures and query processing

| Technique | Core idea / when it helps |
|---|---|
| Fenwick tree / BIT | Point updates and prefix/range aggregates. |
| Segment tree | Flexible range queries and point updates. |
| Lazy propagation | Apply range updates without touching every element. |
| Sparse table | O(1) idempotent static range queries after preprocessing. |
| Segment Tree Beats | Handle advanced range chmin/chmax and aggregate operations. |
| Persistent segment tree | Preserve historical versions and query previous states. |
| Wavelet tree / matrix | Answer range frequency and order-statistic queries. |
| Order statistic tree | Insert/erase values and find the kth element. |
| Merge sort tree | Query sorted information over index ranges. |
| Treap | Randomized balanced BST with split/merge operations. |
| Sqrt decomposition | Partition data into blocks for a balance of update/query costs. |
| Sqrt tree | Static range queries with fast query time. |
| 2D Fenwick tree | Prefix/range aggregates on a grid. |
| 2D segment tree | More general two-dimensional range operations. |

### Codeforces practice (8)

1. [339D — Xenia and Bit Operations](https://codeforces.com/problemset/problem/339/D) — segment tree.
2. [61E — Enemy is weak](https://codeforces.com/problemset/problem/61/E) — Fenwick tree / counting inversions.
3. [1354D — Multiset](https://codeforces.com/problemset/problem/1354/D) — Fenwick tree / order statistics.
4. [380C — Sereja and Brackets](https://codeforces.com/problemset/problem/380/C) — segment tree on bracket aggregates.
5. [52C — Circular RMQ](https://codeforces.com/problemset/problem/52/C) — lazy propagation.
6. [1234D — Distinct Characters Queries](https://codeforces.com/problemset/problem/1234/D) — segment tree / bitmask aggregate.
7. [295A — Greg and Array](https://codeforces.com/problemset/problem/295/A) — two-level difference array.
8. [448C — Painting Fence](https://codeforces.com/problemset/problem/448/C) — divide-and-conquer / RMQ-style structure.

## 10. Advanced algorithmic paradigms

| Technique | Core idea / when it helps |
|---|---|
| Divide and conquer | Split a problem into smaller independent subproblems. |
| Divide and conquer on answer | Split/search an answer domain or recursively partition candidate answers. |
| Randomized algorithms | Use randomness to simplify expected complexity or avoid adversarial inputs. |
| Interactive algorithms | Obtain information through queries to an external judge. |
| Reduction | Transform a problem into a known problem while preserving the answer. |
| State transformation | Change representation so a hidden structure becomes explicit. |
| Symmetry breaking | Avoid exploring equivalent configurations repeatedly. |
| Duality | Solve a complementary or mathematically equivalent formulation. |
| Potential method | Use a potential function to reason about progress and amortized cost. |
| Amortized analysis | Bound total cost over a sequence of operations. |
| Reversal / inversion trick | Reverse order or perspective to expose a simpler structure. |
| Algebraic transformation | Rewrite expressions to reveal a standard algorithm or invariant. |
| Max-flow / min-cut reduction | Express a selection or assignment problem as a capacity network. |
| Matching reduction | Convert pairing constraints into a matching problem. |

### Codeforces practice (8)

1. [1006F — Xor-Paths](https://codeforces.com/problemset/problem/1006/F) — meet in the middle on paths.
2. [888E — Maximum Subsequence](https://codeforces.com/problemset/problem/888/E) — meet in the middle.
3. [525E — Anya and Cubes](https://codeforces.com/problemset/problem/525/E) — meet in the middle with combinatorial choices.
4. [468B — Two Sets](https://codeforces.com/problemset/problem/468/B) — graph construction / components.
5. [546E — Soldier and Traveling](https://codeforces.com/problemset/problem/546/E) — flow modeling.
6. [510E — Fox And Dinner](https://codeforces.com/problemset/problem/510/E) — flow / matching construction.
7. [1139C — Edgy Trees](https://codeforces.com/problemset/problem/1139/C) — DSU + complementary counting.
8. [1515F — Phoenix and Earthquake](https://codeforces.com/problemset/problem/1515/F) — constructive DSU processing.

## 11. Problem-solving and proof techniques

| Technique | Core idea / when it helps |
|---|---|
| Adversarial thinking | Construct counterexamples that break a proposed greedy or invariant. |
| Constructive algorithms | Build an explicit object satisfying the requirements. |
| Exchange argument | Prove a greedy choice can replace part of an optimal solution. |
| Reduction | Relate the problem to a known algorithmic problem. |
| Invariant | Identify a property unchanged by allowed operations. |
| Parity reasoning | Use odd/even structure to eliminate impossible cases. |
| Boundary analysis | Focus on extreme values, transitions, and off-by-one cases. |
| Casework reduction | Use constraints or symmetry to reduce the number of cases. |
| Local-to-global reasoning | Prove local decisions combine into a globally valid result. |
| Potential function | Show that each operation decreases/increases a measure in a controlled way. |
| Amortized reasoning | Prove a sequence is efficient even if individual operations are expensive. |
| Complementary counting | Count the complement when direct counting is complicated. |

### Codeforces practice (8)

1. [136A — Presents](https://codeforces.com/problemset/problem/136/A) — permutation construction.
2. [339A — Helpful Maths](https://codeforces.com/problemset/problem/339/A) — sorting / constructive output.
3. [1472B — Fair Division](https://codeforces.com/problemset/problem/1472/B) — parity invariant.
4. [1552B — Running for Gold](https://codeforces.com/problemset/problem/1552/B) — invariant / candidate elimination.
5. [1506C — Double-ended Strings](https://codeforces.com/problemset/problem/1506/C) — reduction to longest common substring.
6. [1490C — Sum of Cubes](https://codeforces.com/problemset/problem/1490/C) — number-theoretic search and bounds.
7. [1374E1 — Reading Books (easy version)](https://codeforces.com/problemset/problem/1374/E1) — greedy selection / case analysis.
8. [1475C — Ball in Berland](https://codeforces.com/problemset/problem/1475/C) — contribution counting / complementary counting.

---

## Problem recognition cheat sheet

| If the statement asks / suggests... | Consider... |
|---|---|
| Sum over all subarrays / all intervals | Contribution technique, prefix sums, monotonic stack |
| Many static range sums | Prefix sums |
| Many range additions | Difference array |
| Longest/shortest valid contiguous window | Sliding window / two pointers |
| Nearest greater/smaller value | Monotonic stack |
| Minimum possible maximum / maximum possible minimum | Binary search on answer |
| A monotonic yes/no feasibility condition | First true / last true binary search |
| Select the maximum number of compatible intervals | Greedy + sorting / exchange argument |
| Count ways with small number of choices | DP / bitmask DP |
| Count numbers satisfying digit restrictions | Digit DP |
| Answer for every possible tree root | Rerooting DP |
| Merge subtree frequency information | Small-to-large / DSU on tree |
| Queries on paths in a tree | LCA / HLD / binary lifting |
| Shortest path with weights 0 and 1 | 0-1 BFS |
| Many patterns in one text | Aho-Corasick |
| Prefix/suffix matching | KMP / Z-function / rolling hash |
| kth element or frequency in a range | Persistent segment tree / wavelet tree |
| Range query + updates | Fenwick tree / segment tree |
| `n` around 40 with subset enumeration | Meet in the middle |
| Count divisible-by conditions with overlaps | Inclusion-exclusion |
| Optimize DP with line-shaped transitions | Convex hull trick / Li Chao tree |
| Need a counterexample to a greedy idea | Adversarial testing + exchange-argument proof |

## Progress tracker

Use this checklist as a learning tracker. Mark a technique complete only after you can explain its invariant, implement it, and solve problems without following an editorial line by line.

### Foundations

- [ ] Prefix sums and difference arrays
- [ ] Two pointers and sliding window
- [ ] Sorting + greedy
- [ ] Frequency counting and coordinate compression
- [ ] Binary search and bounds
- [ ] Contribution technique
- [ ] Monotonic stack and deque
- [ ] Basic graph traversal and DSU
- [ ] Basic DP patterns

### Intermediate

- [ ] Binary search on answer
- [ ] Sweep line and offline queries
- [ ] Meet in the middle
- [ ] Fenwick tree and segment tree
- [ ] Tree flattening, LCA, and binary lifting
- [ ] Knapsack, interval, and subsequence DP
- [ ] KMP, Z-function, and rolling hash
- [ ] Number theory and inclusion-exclusion
- [ ] Topological sort, SCC, and shortest paths

### Advanced

- [ ] Mo's algorithm
- [ ] Rerooting DP
- [ ] DSU on tree / small-to-large merging
- [ ] Heavy-light decomposition
- [ ] Centroid decomposition
- [ ] Persistent segment tree / wavelet tree
- [ ] Digit DP and SOS DP
- [ ] Divide-and-conquer DP optimization
- [ ] Convex hull trick / Li Chao tree
- [ ] Aho-Corasick / suffix array / suffix automaton
- [ ] Max flow and matching
- [ ] Segment Tree Beats
- [ ] Möbius inversion and advanced number theory

## Final note

A problem is not necessarily a “monotonic stack problem” or a “DP problem” just because it has that tag. The most valuable part of solving is discovering the transformation, invariant, or counting argument that makes the algorithm possible. Prefer a small set of deeply understood problems over a large number of copied solutions.
