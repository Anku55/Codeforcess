# **Codeforces Practice Sheet — 04. Two Pointers**

65 unique problems

1000–2000 rating

Codeforces

## **1. Opposite-end pointers, pair sums and matching**

10 problems

1000–1500

| **#** | **Problem** | **Rating** | **Concepts to learn** |
| ----- | --------- | ---------- | -------------------- |
| 1 | [489B — BerSU Ball](https://codeforces.com/problemset/problem/489/B) | 1200 | Sort two arrays, match compatible pairs, move the pointer with the smaller value |
| 2 | [1399C — Boats Competition](https://codeforces.com/problemset/problem/1399/C) | 1200 | Enumerate target pair sums, frequency counting and two-ended matching |
| 3 | [1669F — Eating Candies](https://codeforces.com/problemset/problem/1669/F) | 1100 | Two pointers from both ends, equal prefix/suffix sums |
| 4 | [1729D — Friends and the Restaurant](https://codeforces.com/problemset/problem/1729/D) | 1200 | Transform values, sort, greedily pair the smallest and largest |
| 5 | [1156C — Match Points](https://codeforces.com/problemset/problem/1156/C) | 1500 | Sort, maximize disjoint pairs under a minimum-difference constraint |
| 6 | [1921D — Very Different Array](https://codeforces.com/problemset/problem/1921/D) | 1100 | Sort both arrays, pair extremes to maximize absolute differences |
| 7 | [1007A — Reorder the Array](https://codeforces.com/problemset/problem/1007/A) | 1300 | Sort and greedily match each element with a strictly larger one |
| 8 | [1827A — Counting Orders](https://codeforces.com/problemset/problem/1827/A) | 1100 | Sort, count valid assignments using a moving boundary |
| 9 | [161A — Dress'em in Vests!](https://codeforces.com/problemset/problem/161/A) | 1300 | Match two sorted lists under a tolerance interval |
| 10 | [2143B — Discounts](https://codeforces.com/problemset/problem/2143/B) | 1000 | Sort prices, use two pointers and greedy group selection |

**What you should get from this section:** Recognize the pointer invariant, know which pointer can move and why, and prove that the movement does not skip an optimal candidate.

## **2. Sorting, greedy grouping and bounded-difference windows**

8 problems

1200–1900

| **#** | **Problem** | **Rating** | **Concepts to learn** |
| ----- | --------- | ---------- | -------------------- |
| 11 | [580B — Kefa and Company](https://codeforces.com/problemset/problem/580/B) | 1500 | Sort by money, maintain a window with bounded difference and maximize happiness |
| 12 | [1133C — Balanced Team](https://codeforces.com/problemset/problem/1133/C) | 1200 | Sort, maintain the longest interval whose maximum-minus-minimum is at most five |
| 13 | [372A — Counting Kangaroos is Fun](https://codeforces.com/problemset/problem/372/A) | 1600 | Sort and match smaller elements to sufficiently large elements |
| 14 | [1419D2 — Sage's Birthday (hard version)](https://codeforces.com/problemset/problem/1419/D2) | 1500 | Sort, construct alternating low/high positions and maximize local minima |
| 15 | [1539D — PriceFixed](https://codeforces.com/problemset/problem/1539/D) | 1600 | Sort offers, consume cheap requirements first, use two pointers and greedy decisions |
| 16 | [1041C — Coffee Break](https://codeforces.com/problemset/problem/1041/C) | 1600 | Sort event times, move through feasible next positions and assign minimum groups |
| 17 | [1413C — Perform Easily](https://codeforces.com/problemset/problem/1413/C) | 1900 | Sort candidate values, maintain a multi-list window and minimize the covered range |
| 18 | [175C — Geometry Horse](https://codeforces.com/problemset/problem/175/C) | 1600 | Sort costs, process groups with a moving pointer and greedy accounting |

**What you should get from this section:** Recognize the pointer invariant, know which pointer can move and why, and prove that the movement does not skip an optimal candidate.

## **3. Same-direction pointers, merging and subsequence matching**

8 problems

1000–1700

| **#** | **Problem** | **Rating** | **Concepts to learn** |
| ----- | --------- | ---------- | -------------------- |
| 19 | [1547C — Pair Programming](https://codeforces.com/problemset/problem/1547/C) | 1100 | Merge two sequences while respecting a dynamic constraint |
| 20 | [1251C — Minimize The Integer](https://codeforces.com/problemset/problem/1251/C) | 1600 | Merge two ordered subsequences while preserving internal order |
| 21 | [1407C — Chocolate Bunny](https://codeforces.com/problemset/problem/1407/C) | 1600 | Interactive pairwise comparisons, maintain candidate positions |
| 22 | [2094D — Tung Tung Sahur](https://codeforces.com/problemset/problem/2094/D) | 1100 | Run-length encoding, compare compressed sequences with two pointers |
| 23 | [1820B — JoJo's Incredible Adventures](https://codeforces.com/problemset/problem/1820/B) | 1100 | Circular binary string, join prefix and suffix runs |
| 24 | [1043D — Mysterious Crime](https://codeforces.com/problemset/problem/1043/D) | 1700 | Compare multiple permutations, extend common consecutive segments |
| 25 | [318B — Strings of Power](https://codeforces.com/problemset/problem/318/B) | 1300 | Scan a string with pointers and count ordered pattern occurrences |
| 26 | [1793C — Dora and Search](https://codeforces.com/problemset/problem/1793/C) | 1200 | Shrink both ends while removing current minimum or maximum |

**What you should get from this section:** Recognize the pointer invariant, know which pointer can move and why, and prove that the movement does not skip an optimal candidate.

## **4. Variable windows, frequency constraints and string windows**

8 problems

1200–1800

| **#** | **Problem** | **Rating** | **Concepts to learn** |
| ----- | --------- | ---------- | -------------------- |
| 27 | [616D — Longest k-Good Segment](https://codeforces.com/problemset/problem/616/D) | 1600 | Maintain at most k distinct values with a frequency map |
| 28 | [660C — Hard Process](https://codeforces.com/problemset/problem/660/C) | 1600 | Longest binary-array window with at most k zero replacements |
| 29 | [1354B — Ternary String](https://codeforces.com/problemset/problem/1354/B) | 1200 | Find the minimum window containing all required symbols |
| 30 | [1680C — Binary String](https://codeforces.com/problemset/problem/1680/C) | 1600 | Balance zeros and ones, shrink a window while tracking the cost |
| 31 | [814C — An impassioned circulation of affection](https://codeforces.com/problemset/problem/814/C) | 1600 | For each character and replacement budget, find the longest valid window |
| 32 | [1196D2 — RGB Substring (hard version)](https://codeforces.com/problemset/problem/1196/D2) | 1600 | Sliding window, periodic target patterns and minimum mismatch counts |
| 33 | [165C — Another Problem on Strings](https://codeforces.com/problemset/problem/165/C) | 1600 | Count substrings with exactly k ones using prefix counts and two pointers |
| 34 | [958F2 — Lightsabers (medium)](https://codeforces.com/problemset/problem/958/F2) | 1800 | Frequency-vector window, maintain the required multiset of colors |

**What you should get from this section:** Recognize the pointer invariant, know which pointer can move and why, and prove that the movement does not skip an optimal candidate.

## **5. Prefix sums, partitions and subarray conditions**

8 problems

1200–1800

| **#** | **Problem** | **Rating** | **Concepts to learn** |
| ----- | --------- | ---------- | -------------------- |
| 35 | [1006C — Three Parts of the Array](https://codeforces.com/problemset/problem/1006/C) | 1200 | Two-ended prefix/suffix sums and equal-sum partitioning |
| 36 | [1036D — Vasya and Arrays](https://codeforces.com/problemset/problem/1036/D) | 1600 | Two pointers over positive-array segments, merge equal-sum blocks |
| 37 | [1042D — Petya and Array](https://codeforces.com/problemset/problem/1042/D) | 1800 | Prefix-sum transformation, count ordered pairs with an order-statistics structure |
| 38 | [1364A — XXXXX](https://codeforces.com/problemset/problem/1364/A) | 1200 | Prefix/suffix removal, divisibility and longest valid remaining segment |
| 39 | [1692E — Binary Deque](https://codeforces.com/problemset/problem/1692/E) | 1200 | Prefix sums and longest retained subarray, equivalent to minimizing removed ends |
| 40 | [1994C — Hungry Games](https://codeforces.com/problemset/problem/1994/C) | 1600 | Prefix sums, monotonic reachability boundary and DP/two-pointer transitions |
| 41 | [1060C — Maximum Subrectangle](https://codeforces.com/problemset/problem/1060/C) | 1600 | Enumerate subarray lengths, maintain minimum sums and combine two dimensions |
| 42 | [1660D — Maximum Product Strikes Back](https://codeforces.com/problemset/problem/1660/D) | 1600 | Split by zeros, track negative parity and choose the best remaining interval |

**What you should get from this section:** Recognize the pointer invariant, know which pointer can move and why, and prove that the movement does not skip an optimal candidate.

## **6. Circular sequences, range scans and matrix-based pointers**

7 problems

1100–1600

| **#** | **Problem** | **Rating** | **Concepts to learn** |
| ----- | --------- | ---------- | -------------------- |
| 43 | [46C — Hamsters and Tigers](https://codeforces.com/problemset/problem/46/C) | 1600 | Circular fixed-length window, count misplaced elements and minimize swaps |
| 44 | [873C — Strange Game On Matrix](https://codeforces.com/problemset/problem/873/C) | 1600 | Column-wise pointer scan, keep the last k occupied cells |
| 45 | [939C — Convenient For Everybody](https://codeforces.com/problemset/problem/939/C) | 1600 | Circular interval sums, prefix sums and evaluate each pointer position |
| 46 | [237C — Primes on Interval](https://codeforces.com/problemset/problem/237/C) | 1600 | Prime prefix counts, fixed-length interval and binary search/two pointers |
| 47 | [493C — Vasya and Basketball](https://codeforces.com/problemset/problem/493/C) | 1600 | Sort event coordinates, sweep a pointer and update two scoring totals |
| 48 | [2253C — Sum of Distinct Values in a Matrix](https://codeforces.com/problemset/problem/2253/C) | 1500 | Sort matrix values, process groups and maintain a bounded selection |
| 49 | [777C — Alyona and Spreadsheet](https://codeforces.com/problemset/problem/777/C) | 1600 | Precompute monotonic row segments and answer interval queries |

**What you should get from this section:** Recognize the pointer invariant, know which pointer can move and why, and prove that the movement does not skip an optimal candidate.

## **7. Two pointers combined with binary search and optimization**

8 problems

1600–2000

| **#** | **Problem** | **Rating** | **Concepts to learn** |
| ----- | --------- | ---------- | -------------------- |
| 50 | [1073C — Vasya and Robot](https://codeforces.com/problemset/problem/1073/C) | 1800 | Binary search on answer, sliding interval and feasibility checking |
| 51 | [1041D — Glider](https://codeforces.com/problemset/problem/1041/D) | 1700 | Sorted intervals, moving window over total gap budget |
| 52 | [645C — Enduring Exodus](https://codeforces.com/problemset/problem/645/C) | 1600 | Binary search/interval feasibility with nearest-special-position constraints |
| 53 | [1148B — Born This Way](https://codeforces.com/problemset/problem/1148/B) | 1600 | Two sorted schedules, pointer movement and minimize the maximum arrival time |
| 54 | [1409E — Two Platforms](https://codeforces.com/problemset/problem/1409/E) | 1800 | Sorted coordinates, window endpoints, prefix maximum and DP |
| 55 | [954G — Castle Defense](https://codeforces.com/problemset/problem/954/G) | 2000 | Binary search on minimum defense, greedy range updates and pointer-based coverage |
| 56 | [965D — Single-use Stones](https://codeforces.com/problemset/problem/965/D) | 1900 | Greedy flow across positions, maintain the current bottleneck with a pointer |
| 57 | [1044A — The Tower is Going Home](https://codeforces.com/problemset/problem/1044/A) | 1700 | Sort obstacle thresholds, sweep candidate barriers with a pointer |

**What you should get from this section:** Recognize the pointer invariant, know which pointer can move and why, and prove that the movement does not skip an optimal candidate.

## **8. Advanced hybrids: DP, data structures, greedy and constructive reasoning**

8 problems

1600–1800

| **#** | **Problem** | **Rating** | **Concepts to learn** |
| ----- | --------- | ---------- | -------------------- |
| 58 | [1519D — Maximum Sum of Products](https://codeforces.com/problemset/problem/1519/D) | 1600 | Expand around centers with two pointers, update products incrementally |
| 59 | [734C — Anton and Making Potions](https://codeforces.com/problemset/problem/734/C) | 1600 | Enumerate upgrade choices, combine sorted options with greedy optimization |
| 60 | [446A — DZY Loves Sequences](https://codeforces.com/problemset/problem/446/A) | 1600 | Precompute increasing runs and join left/right segments around one change |
| 61 | [1941E — Rudolf and k Bridges](https://codeforces.com/problemset/problem/1941/E) | 1600 | Sliding minimum over a row, monotonic deque and DP across rows |
| 62 | [1469C — Building a Fence](https://codeforces.com/problemset/problem/1469/C) | 1600 | Propagate feasible height intervals from left to right |
| 63 | [846F — Random Query](https://codeforces.com/problemset/problem/846/F) | 1800 | Count distinct-element intervals using previous occurrences and interval contributions |
| 64 | [853B — Jury Meeting](https://codeforces.com/problemset/problem/853/B) | 1800 | Sort departure/return times, maintain a feasible moving interval |
| 65 | [533E — Correcting Mistakes](https://codeforces.com/problemset/problem/533/E) | 1800 | Compare two strings with mismatch positions and two-pointer prefix/suffix checks |

**What you should get from this section:** Recognize the pointer invariant, know which pointer can move and why, and prove that the movement does not skip an optimal candidate.

## **Suggested solving progression**

Do not solve the entire sheet randomly. Follow the stages so that each one adds a new pointer invariant or a companion technique.

## **Your Two Pointers completion plan**

1. **Stage 1 — Problems 1–10**

   Opposite-end pointers, pair sums, sorted matching and greedy pairing.

   Learn how sorting creates a monotonic decision.
2. **Stage 2 — Problems 11–18**

   Bounded-difference windows, group formation and sorted greedy processing.

   Learn to maintain a valid interval while one boundary moves monotonically.
3. **Stage 3 — Problems 19–26**

   Same-direction scans, merging sequences, run-length encoding and subsequence comparison.

   Learn to advance one sequence without losing order in the other.
4. **Stage 4 — Problems 27–34**

   Frequency windows, at-most constraints, string windows and mismatch counting.

   Maintain window state incrementally instead of rebuilding it.
5. **Stage 5 — Problems 35–42**

   Prefix sums, segment partitioning, divisibility and subarray conditions.

   Combine pointer movement with precomputed cumulative information.
6. **Stage 6 — Problems 43–49**

   Circular arrays, matrix scans, range queries and sweep-line style processing.

   Handle wraparound, grouped values and interval boundaries.
7. **Stage 7 — Problems 50–57**

   Binary search on answer, schedules, sorted intervals and greedy feasibility.

   Combine two pointers with optimization and monotonic predicates.
8. **Stage 8 — Problems 58–65**

   DP, monotonic queues, string comparison and advanced data-structure combinations.

   Choose the right abstraction before deciding how the pointers move.

## **How to approach each problem**

| **Step** | **Your task** |
| -------- | ------------- |
| 1 | Attempt independently for 25–40 minutes. |
| 2 | Write the brute-force solution and identify the repeated work. |
| 3 | Decide whether the pointers move in opposite directions or in the same direction. |
| 4 | State the invariant and explain why moving a particular pointer is safe. |
| 5 | Implement in C++ and analyze time and space complexity. |
| 6 | Record the pattern, proof of pointer movement and edge cases. |
| 7 | Re-solve after 2–3 days without seeing your code. |

