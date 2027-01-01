# **Codeforces Practice Sheet — Prefix Sums**

64 unique problems

1000–2000 rating

Codeforces

## **1. Prefix arrays, suffix arrays and range-sum fundamentals**

11 problems

1000–1400

| **#** | **Problem** | **Rating** | **Concepts to learn** |
| ----- | --------- | ---------- | --------------------- |
| 1 | [433B — Kuriyama Mirai's Stones](https://codeforces.com/problemset/problem/433/B) | 1200 | Prefix sums on original and sorted arrays, static range-sum queries |
| 2 | [1469B — Red and Blue](https://codeforces.com/problemset/problem/1469/B) | 1000 | Prefix maximum, suffix contribution, combining two sequences |
| 3 | [1791D — Distinct Split](https://codeforces.com/problemset/problem/1791/D) | 1000 | Prefix and suffix frequency arrays, split-point enumeration |
| 4 | [1006C — Three Parts of the Array](https://codeforces.com/problemset/problem/1006/C) | 1400 | Prefix sums, suffix sums, two pointers, equal-sum partition |
| 5 | [1851D — Prefix Permutation Sums](https://codeforces.com/problemset/problem/1851/D) | 1300 | Difference of consecutive prefix sums, permutation reconstruction |
| 6 | [1923C — Find B](https://codeforces.com/problemset/problem/1923/C) | 1400 | Prefix sums, prefix counts, answering range-feasibility queries |
| 7 | [1709B — Also Try Minecraft](https://codeforces.com/problemset/problem/1709/B) | 1400 | Directional cost arrays, prefix accumulation, fast interval queries |
| 8 | [1742E — Scuza](https://codeforces.com/problemset/problem/1742/E) | 1200 | Prefix sums, prefix maximum, binary search on query thresholds |
| 9 | [1922C — Closest Cities](https://codeforces.com/problemset/problem/1922/C) | 1400 | Adjacent differences, directional prefix costs, range queries |
| 10 | [2123C — Prefix Min and Suffix Max](https://codeforces.com/problemset/problem/2123/C) | 1000 | Prefix minima, suffix maxima, boundary identification |
| 11 | [1676E — Eating Queries](https://codeforces.com/problemset/problem/1676/E) | 1200 | Sorting, prefix sums, lower-bound queries |

**What you should get from this section:** Build prefix and suffix arrays confidently, derive any interval sum or interval cost in constant time, and recognize when two directional scans turn repeated work into precomputation.

## **2. Difference arrays, range updates and contribution counting**

8 problems

1400–1900

| **#** | **Problem** | **Rating** | **Concepts to learn** |
| ----- | --------- | ---------- | --------------------- |
| 12 | [295A — Greg and Array](https://codeforces.com/problemset/problem/295/A) | 1400 | Difference arrays, operation-frequency accumulation, range updates |
| 13 | [276C — Little Girl and Maximum Sum](https://codeforces.com/problemset/problem/276/C) | 1500 | Difference array, query contribution, frequency of index usage, sorting |
| 14 | [816B — Karen and Coffee](https://codeforces.com/problemset/problem/816/B) | 1400 | Difference array, coverage count, prefix reconstruction, threshold queries |
| 15 | [1343D — Constant Palindrome Sum](https://codeforces.com/problemset/problem/1343/D) | 1600 | Difference array over value ranges, range contribution, minimum changes |
| 16 | [1795C — Tea Tasting](https://codeforces.com/problemset/problem/1795/C) | 1400 | Prefix sums, difference events, boundary handling, offline accumulation |
| 17 | [1108E1 — Array and Segments (Easy Version)](https://codeforces.com/problemset/problem/1108/E1) | 1800 | Range decrement operations, difference arrays, choosing an optimal interval |
| 18 | [1000C — Covered Points Count](https://codeforces.com/problemset/problem/1000/C) | 1700 | Sweep line, coordinate compression, difference events, interval lengths |
| 19 | [1661D — Progressions Covering](https://codeforces.com/problemset/problem/1661/D) | 1900 | Greedy range updates, difference arrays, reverse processing, arithmetic progressions |

**What you should get from this section:** Convert many range updates into boundary events, accumulate their effects with a prefix scan, and learn to count how often each position contributes to a global answer.

## **3. Subarray sums, prefix frequencies and balanced segments**

10 problems

1400–1700

| **#** | **Problem** | **Rating** | **Concepts to learn** |
| ----- | --------- | ---------- | --------------------- |
| 20 | [1398C — Good Subarrays](https://codeforces.com/problemset/problem/1398/C) | 1600 | Prefix-sum transformation, equal prefix states, frequency counting |
| 21 | [466C — Number of Ways](https://codeforces.com/problemset/problem/466/C) | 1700 | Counting equal-sum partitions, prefix sums, suffix contribution |
| 22 | [1748C — Zero-Sum Prefixes](https://codeforces.com/problemset/problem/1748/C) | 1600 | Prefix states, zero-sum segments, frequency maps, independent blocks |
| 23 | [1426D — Non-zero Segments](https://codeforces.com/problemset/problem/1426/D) | 1500 | Prefix sums, duplicate-state detection, hashing, greedy reset |
| 24 | [1352E — Special Elements](https://codeforces.com/problemset/problem/1352/E) | 1500 | Positive subarray sums, prefix sums, frequency marking |
| 25 | [1215B — The Number of Products](https://codeforces.com/problemset/problem/1215/B) | 1400 | Prefix sign parity, counting positive and negative subarrays |
| 26 | [1915E — Romantic Glasses](https://codeforces.com/problemset/problem/1915/E) | 1400 | Alternating-sign prefix transformation, duplicate prefix states, hashing |
| 27 | [873B — Balanced Substring](https://codeforces.com/problemset/problem/873/B) | 1500 | Convert symbols to +1/-1, equal prefix states, longest balanced interval |
| 28 | [165C — Another Problem on Strings](https://codeforces.com/problemset/problem/165/C) | 1600 | Prefix counts of ones, counting subarrays with an exact target sum |
| 29 | [1741C — Minimize the Thickness](https://codeforces.com/problemset/problem/1741/C) | 1500 | Prefix sums, candidate segment sums, greedy validation |

**Important:** Do not memorize only the formula `sum(l, r) = pref[r] - pref[l - 1]`. The key skill is choosing a useful prefix state. Sometimes equal states identify valid subarrays; sometimes a transformed prefix value turns a complicated condition into a counting problem.

## **4. Prefix XOR, bitwise prefixes and parity states**

6 problems

1500–2000

| **#** | **Problem** | **Rating** | **Concepts to learn** |
| ----- | --------- | ---------- | --------------------- |
| 30 | [1731C — Even Subarrays](https://codeforces.com/problemset/problem/1731/C) | 1700 | Prefix XOR, perfect-square XOR values, frequency counting |
| 31 | [1516B — AGAGA XOOORRR](https://codeforces.com/problemset/problem/1516/B) | 1500 | Prefix XOR, equal XOR partitions, constructive reasoning |
| 32 | [1879D — Sum of XOR Functions](https://codeforces.com/problemset/problem/1879/D) | 1700 | Prefix XOR, per-bit contribution, parity of prefix indices |
| 33 | [1895D — XOR Construction](https://codeforces.com/problemset/problem/1895/D) | 1900 | Prefix XOR constraints, bitwise reconstruction, permutation properties |
| 34 | [1872E — Data Structures Fan](https://codeforces.com/problemset/problem/1872/E) | 1500 | Prefix XOR, range XOR queries, lazy updates / global group toggles |
| 35 | [242E — XOR on Segment](https://codeforces.com/problemset/problem/242/E) | 2000 | Per-bit segment trees, range XOR updates, range-sum queries |

**What you should get from this section:** Treat XOR prefixes as a separate algebraic tool. Learn how prefix XOR identifies subarray XOR, how to count by individual bits, and when a segment tree is needed because updates are no longer static.

## **5. Prefix aggregates with greedy, sorting, DP and maximum-subarray reasoning**

10 problems

1200–1900

| **#** | **Problem** | **Rating** | **Concepts to learn** |
| ----- | --------- | ---------- | --------------------- |
| 36 | [1779C — Least Prefix Sum](https://codeforces.com/problemset/problem/1779/C) | 1600 | Prefix validity, greedy corrections, priority queue |
| 37 | [1373D — Maximum Sum on Even Positions](https://codeforces.com/problemset/problem/1373/D) | 1600 | Transform an operation into maximum subarray gain, Kadane's algorithm |
| 38 | [1490G — Old Floppy Drive](https://codeforces.com/problemset/problem/1490/G) | 1700 | Prefix maximum, total-cycle sum, binary search over accumulated cycles |
| 39 | [1519C — Berland Regional](https://codeforces.com/problemset/problem/1519/C) | 1400 | Grouping, sorting, prefix sums, contribution by group size |
| 40 | [1253C — Sweets Eating](https://codeforces.com/problemset/problem/1253/C) | 1500 | Sorting, residue classes, cumulative sums, repeated-position contribution |
| 41 | [1899B — 250 Thousand Tons of TNT](https://codeforces.com/problemset/problem/1899/B) | 1300 | Prefix sums, fixed-length segment sums, divisors of array length |
| 42 | [2231D — Maximum Prefix Sums](https://codeforces.com/problemset/problem/2231/D) | 1900 | Prefix sums, prefix maxima, reconstruction, constructive reasoning |
| 43 | [1285B — Just Eat It!](https://codeforces.com/problemset/problem/1285/B) | 1200 | Total sum versus proper subarray sums, prefix/suffix extrema |
| 44 | [327A — Flipping Game](https://codeforces.com/problemset/problem/327/A) | 1200 | Convert an operation to gain values, maximum subarray, prefix reasoning |
| 45 | [1526C2 — Potions (Hard Version)](https://codeforces.com/problemset/problem/1526/C2) | 1600 | Maintain non-negative prefix sums, greedy deletion, priority queue |

**What you should get from this section:** Use prefix information to validate greedy choices, compare segment contributions, and optimize over subarrays. Recognize when prefix sums are combined with sorting, a heap, Kadane's algorithm or binary search.

## **6. Prefix sums combined with two pointers, sliding windows and binary search**

6 problems

1100–1800

| **#** | **Problem** | **Rating** | **Concepts to learn** |
| ----- | --------- | ---------- | --------------------- |
| 46 | [279B — Books](https://codeforces.com/problemset/problem/279/B) | 1400 | Sliding window, positive-duration prefix sums, longest feasible interval |
| 47 | [363B — Fence](https://codeforces.com/problemset/problem/363/B) | 1200 | Fixed-length window sums, prefix-sum optimization |
| 48 | [1840C — Ski Resort](https://codeforces.com/problemset/problem/1840/C) | 1300 | Two pointers, counting valid subarrays, consecutive-day constraints |
| 49 | [231C — To Add or Not to Add](https://codeforces.com/problemset/problem/231/C) | 1600 | Sorting, prefix sums, binary search / sliding window, frequency maximization |
| 50 | [1971E — Find the Car](https://codeforces.com/problemset/problem/1971/E) | 1500 | Precomputed cumulative distances and times, binary search, interpolation |
| 51 | [1732C1 — Sheikh (Easy Version)](https://codeforces.com/problemset/problem/1732/C1) | 1800 | Prefix sum and prefix XOR, range queries, two pointers / binary search, bitwise properties |

**What you should get from this section:** Identify when non-negative values make a window monotonic, when sorting allows a feasible window to be found, and how prefix arrays support fast query evaluation inside another search technique.

## **7. Two-dimensional prefix sums and matrix range queries**

5 problems

1300–1900

| **#** | **Problem** | **Rating** | **Concepts to learn** |
| ----- | --------- | ---------- | --------------------- |
| 52 | [1323B — Count Subrectangles](https://codeforces.com/problemset/problem/1323/B) | 1400 | Consecutive-one run lengths, factor pairs, counting rectangle dimensions |
| 53 | [1555C — Coin Rows](https://codeforces.com/problemset/problem/1555/C) | 1300 | Row prefix/suffix sums, minimizing the opponent's best remaining path |
| 54 | [1722E — Counting Rectangles](https://codeforces.com/problemset/problem/1722/E) | 1600 | 2D prefix sums, rectangle inclusion-exclusion, offline point accumulation |
| 55 | [1200D — White Lines](https://codeforces.com/problemset/problem/1200/D) | 1900 | 2D difference array, prefix accumulation over candidate windows, grid optimization |
| 56 | [1731D — Valiant's New Map](https://codeforces.com/problemset/problem/1731/D) | 1700 | Binary search on answer, 2D prefix sums, square feasibility checks |

**Important:** For a 2D prefix sum, practice inclusion-exclusion carefully. A rectangle query combines four prefix regions; mistakes usually come from inconsistent indexing or forgetting the overlap term.

## **8. Prefix states combined with hashing, trees and string processing**

8 problems

1300–1700

| **#** | **Problem** | **Rating** | **Concepts to learn** |
| ----- | --------- | ---------- | --------------------- |
| 57 | [1295B — Infinite Prefixes](https://codeforces.com/problemset/problem/1295/B) | 1700 | Prefix sums, repeated-cycle total, frequency of prefix states, modular counting |
| 58 | [1527C — Sequence Pair Weight](https://codeforces.com/problemset/problem/1527/C) | 1600 | Contribution technique, occurrence positions, prefix accumulation by value |
| 59 | [1536C — Diluc and Kaeya](https://codeforces.com/problemset/problem/1536/C) | 1400 | Normalize prefix frequencies by GCD, hash-map states, equal-ratio segments |
| 60 | [1883F — You Are So Beautiful](https://codeforces.com/problemset/problem/1883/F) | 1400 | First/last occurrences, prefix validity, counting unique subsequence intervals |
| 61 | [1703F — Yet Another Problem About Pairs Satisfying an Inequality](https://codeforces.com/problemset/problem/1703/F) | 1300 | Prefix counting, index-value transformation, counting valid pairs |
| 62 | [1714G — Path Prefixes](https://codeforces.com/problemset/problem/1714/G) | 1700 | Root-to-node prefix sums, tree DFS, binary search on ancestor prefix sums |
| 63 | [1895C — Torn Lucky Ticket](https://codeforces.com/problemset/problem/1895/C) | 1400 | Digit prefix sums, split by length, frequency counting and matching |
| 64 | [1296C — Yet Another Walking Robot](https://codeforces.com/problemset/problem/1296/C) | 1400 | Coordinate prefix states, hashing, shortest repeated-state interval |

**What you should get from this section:** Learn to store a prefix state as a key, normalize it when ratios or differences matter, and extend the idea from arrays to strings, repeated cycles and root-to-node paths.

## **Suggested solving progression**

Do not solve the sheet randomly. Follow the stages so each group builds on the previous one.

## **Your Prefix Sum completion plan**

1. **Stage 1 — Problems 1–11**

   Prefix arrays, suffix arrays, range sums and query precomputation.

   Build reliable fundamentals.

2. **Stage 2 — Problems 12–19**

   Difference arrays, range updates, sweep line and contribution counting.

   Learn to process many updates efficiently.

3. **Stage 3 — Problems 20–29**

   Subarray sums, prefix frequencies, transformed states and balanced intervals.

   Develop prefix-state recognition.

4. **Stage 4 — Problems 30–35**

   Prefix XOR, per-bit contribution and dynamic range operations.

   Master bitwise prefix techniques.

5. **Stage 5 — Problems 36–45**

   Greedy, sorting, DP-style optimization, Kadane and prefix extrema.

   Combine prefix sums with other core algorithms.

6. **Stage 6 — Problems 46–51**

   Two pointers, sliding windows, binary search and range-query optimization.

   Learn to use prefix data inside another technique.

7. **Stage 7 — Problems 52–56**

   2D prefix sums, matrix queries and binary search over grid feasibility.

   Extend prefix sums to higher dimensions.

8. **Stage 8 — Problems 57–64**

   Hashing, normalized states, string prefixes and tree-path accumulation.

   Handle less obvious prefix-state transformations.

## **How to approach each problem**

Use the same solving discipline throughout this sheet:

| **Step** | **Your task** |
| -------- | ------------- |
| 1 | Attempt independently for 25–40 minutes. |
| 2 | Write down the brute-force approach and its complexity. |
| 3 | Identify what information a prefix state should store. |
| 4 | Check whether the problem needs prefix sums, prefix XOR, a difference array, or a transformed state. |
| 5 | Implement the solution in C++. |
| 6 | Analyze time and space complexity, including preprocessing and query costs. |
| 7 | Record the pattern, key observation, edge cases and why the optimization works. |
| 8 | Re-solve after 2–3 days without looking at your original code. |

