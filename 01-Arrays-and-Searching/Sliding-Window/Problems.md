# **Codeforces Practice Sheet — Sliding Window**

65 unique problems

1000–2000 rating

Codeforces

## **1. Fixed-size windows and window contribution**

8 problems

1000–1600

| **#** | **Problem** | **Rating** | **Concepts to learn** |
| ----- | --------- | ---------- | -------------------- |
| 1 | [1840C — Ski Resort](https://codeforces.com/problemset/problem/1840/C) | 1000 | Fixed-length valid runs, counting all subsegments inside a window |
| 2 | [1690D — Black and White Stripe](https://codeforces.com/problemset/problem/1690/D) | 1000 | Fixed-size window, rolling count of required replacements |
| 3 | [961B — Lecture Sleep](https://codeforces.com/problemset/problem/961/B) | 1200 | Fixed-size window, baseline contribution plus window gain |
| 4 | [873C — Strange Game On Matrix](https://codeforces.com/problemset/problem/873/C) | 1600 | Column-wise window, greedy placement and contribution |
| 5 | [46C — Hamsters and Tigers](https://codeforces.com/problemset/problem/46/C) | 1600 | Circular fixed-size window, minimum changes |
| 6 | [1359B — New Theatre Square](https://codeforces.com/problemset/problem/1359/B) | 1000 | Local window decisions, greedy tiling |
| 7 | [1847B — Hamon Odyssey](https://codeforces.com/problemset/problem/1847/B) | 1000 | Bitwise segments, greedy partitioning and window-like accumulation |
| 8 | [1744C — Traffic Light](https://codeforces.com/problemset/problem/1744/C) | 1000 | Circular traversal, next occurrence and distance window |

**What you should get from this section:** Build reliable recognition for fixed-size windows and window contribution. Focus on the invariant that makes the window valid, and prove why moving a boundary cannot skip an optimal answer.

## **2. Variable-size windows and longest/shortest valid segment**

9 problems

1200–1700

| **#** | **Problem** | **Rating** | **Concepts to learn** |
| ----- | --------- | ---------- | -------------------- |
| 9 | [279B — Books](https://codeforces.com/problemset/problem/279/B) | 1400 | Longest window with sum at most k; positive-array invariant |
| 10 | [602B — Approximating a Constant Range](https://codeforces.com/problemset/problem/602/B) | 1400 | Longest window with max-min bounded; two monotonic deques |
| 11 | [616D — Longest k-Good Segment](https://codeforces.com/problemset/problem/616/D) | 1500 | Longest window with at most k distinct values; frequency map |
| 12 | [580B — Kefa and Company](https://codeforces.com/problemset/problem/580/B) | 1500 | Sort by value, then longest window with bounded difference |
| 13 | [1133C — Balanced Team](https://codeforces.com/problemset/problem/1133/C) | 1200 | Sort + longest window with bounded spread |
| 14 | [701C — They Are Everywhere](https://codeforces.com/problemset/problem/701/C) | 1500 | Minimum window containing every distinct character; frequency counts |
| 15 | [1041D — Glider](https://codeforces.com/problemset/problem/1041/D) | 1700 | Window over sorted intervals, total gap budget and binary search alternative |
| 16 | [1203D1 — Remove the Substring (easy version)](https://codeforces.com/problemset/problem/1203/D1) | 1600 | Two-sided subsequence matching, maximum removable middle interval |
| 17 | [1203D2 — Remove the Substring (hard version)](https://codeforces.com/problemset/problem/1203/D2) | 1700 | Prefix/suffix subsequence positions, optimal removable interval |

**What you should get from this section:** Build reliable recognition for variable-size windows and longest/shortest valid segment. Focus on the invariant that makes the window valid, and prove why moving a boundary cannot skip an optimal answer.

## **3. At-most / exactly constraints, frequency windows and strings**

8 problems

1200–1800

| **#** | **Problem** | **Rating** | **Concepts to learn** |
| ----- | --------- | ---------- | -------------------- |
| 18 | [1354B — Ternary String](https://codeforces.com/problemset/problem/1354/B) | 1200 | Minimum window containing all required symbols |
| 19 | [676C — Vasya and String](https://codeforces.com/problemset/problem/676/C) | 1500 | At most k replacements, character-frequency window |
| 20 | [1582C — Grandma Capa Knits a Scarf](https://codeforces.com/problemset/problem/1582/C) | 1200 | Two pointers after choosing a value to delete; palindrome constraint |
| 21 | [1389C — Good String](https://codeforces.com/problemset/problem/1389/C) | 1500 | Frequency by parity, alternating subsequence and deletions |
| 22 | [2174A — Needle in a Haystack](https://codeforces.com/problemset/problem/2174/A) | 1200 | String matching, frequency comparison and two pointers |
| 23 | [1927D — Find the Different Ones!](https://codeforces.com/problemset/problem/1927/D) | 1300 | Range queries, adjacent runs and boundary preprocessing |
| 24 | [2253C — Sum of Distinct Values in a Matrix](https://codeforces.com/problemset/problem/2253/C) | 1500 | Distinct-value counting, sorted traversal and two pointers |
| 25 | [2305F — Tour Guides](https://codeforces.com/problemset/problem/2305/F) | 1600 | Window/two-pointer reasoning combined with DP, greedy and data structures |

**What you should get from this section:** Build reliable recognition for at-most / exactly constraints, frequency windows and strings. Focus on the invariant that makes the window valid, and prove why moving a boundary cannot skip an optimal answer.

## **4. Pair counting, sorted windows and two-pointer counting**

10 problems

1100–1700

| **#** | **Problem** | **Rating** | **Concepts to learn** |
| ----- | --------- | ---------- | -------------------- |
| 26 | [1399C — Boats Competition](https://codeforces.com/problemset/problem/1399/C) | 1200 | Pair-sum frequency, two pointers after sorting |
| 27 | [1729D — Friends and the Restaurant](https://codeforces.com/problemset/problem/1729/D) | 1200 | Sort transformed values, pair smallest with largest |
| 28 | [1156C — Match Points](https://codeforces.com/problemset/problem/1156/C) | 1500 | Maximum number of pairs with minimum difference; greedy two pointers |
| 29 | [1538C — Number of Pairs](https://codeforces.com/problemset/problem/1538/C) | 1400 | Count pairs in a sum interval using two-pointer counting |
| 30 | [2051D — Counting Pairs](https://codeforces.com/problemset/problem/2051/D) | 1200 | Sorted pair counting with lower/upper sum bounds |
| 31 | [1462E1 — Close Tuples (easy version)](https://codeforces.com/problemset/problem/1462/E1) | 1500 | Sorted fixed-size groups, count combinations in a bounded window |
| 32 | [1462E2 — Close Tuples (hard version)](https://codeforces.com/problemset/problem/1462/E2) | 1600 | Sliding sorted window, combinations and modular arithmetic |
| 33 | [1921D — Very Different Array](https://codeforces.com/problemset/problem/1921/D) | 1100 | Sort both arrays, maximize pairwise absolute differences |
| 34 | [1904C — Array Game](https://codeforces.com/problemset/problem/1904/C) | 1400 | Sort + minimum pair difference, bounded operation count |
| 35 | [1419D2 — Sage's Birthday (hard version)](https://codeforces.com/problemset/problem/1419/D2) | 1500 | Sorted placement, local minima and constructive two-pointer reasoning |

**What you should get from this section:** Build reliable recognition for pair counting, sorted windows and two-pointer counting. Focus on the invariant that makes the window valid, and prove why moving a boundary cannot skip an optimal answer.

## **5. Window + prefix sums, binary search and optimization**

8 problems

1200–1800

| **#** | **Problem** | **Rating** | **Concepts to learn** |
| ----- | --------- | ---------- | -------------------- |
| 36 | [1692E — Binary Deque](https://codeforces.com/problemset/problem/1692/E) | 1200 | Prefix sums, longest retained subarray and two pointers |
| 37 | [1364A — XXXXX](https://codeforces.com/problemset/problem/1364/A) | 1200 | Prefix/suffix removal, divisibility and longest valid segment |
| 38 | [1006C — Three Parts of the Array](https://codeforces.com/problemset/problem/1006/C) | 1200 | Two pointers, prefix/suffix sums and equal contributions |
| 39 | [1352E — Special Elements](https://codeforces.com/problemset/problem/1352/E) | 1500 | Subarray sums, positive values and frequency marking |
| 40 | [1060C — Maximum Subrectangle](https://codeforces.com/problemset/problem/1060/C) | 1600 | Prefix sums, minimum subarray lengths and two-pointer optimization |
| 41 | [1409E — Two Platforms](https://codeforces.com/problemset/problem/1409/E) | 1800 | Sorted coordinates, window endpoints, DP/prefix maximum |
| 42 | [645C — Enduring Exodus](https://codeforces.com/problemset/problem/645/C) | 1600 | Binary search on answer, distance constraints and window feasibility |
| 43 | [939C — Convenient For Everybody](https://codeforces.com/problemset/problem/939/C) | 1600 | Circular prefix sums, interval contribution and sweep over window positions |

**What you should get from this section:** Build reliable recognition for window + prefix sums, binary search and optimization. Focus on the invariant that makes the window valid, and prove why moving a boundary cannot skip an optimal answer.

## **6. Monotonic queues, extrema and constrained windows**

7 problems

1400–2000

| **#** | **Problem** | **Rating** | **Concepts to learn** |
| ----- | --------- | ---------- | -------------------- |
| 44 | [1793C — Dora and Search](https://codeforces.com/problemset/problem/1793/C) | 1200 | Two-ended window trimming, preserve the current minimum and maximum |
| 45 | [180E — Cubes](https://codeforces.com/problemset/problem/180/E) | 1800 | Longest valid interval, DP state and two-pointer window |
| 46 | [1632D — New Year Concert](https://codeforces.com/problemset/problem/1632/D) | 2000 | GCD constraints, prefix/window validity and greedy segmentation |
| 47 | [1896D — Ones and Twos](https://codeforces.com/problemset/problem/1896/D) | 1700 | Prefix sums, parity/segment reasoning and query-driven window adjustment |
| 48 | [1923D — Slimes](https://codeforces.com/problemset/problem/1923/D) | 1800 | Nearest valid segment, prefix sums and binary search |
| 49 | [1660D — Maximum Product Strikes Back](https://codeforces.com/problemset/problem/1660/D) | 1600 | Zero-delimited segments, sign parity and choosing a maximum-product subarray |
| 50 | [1416A — k-Amazing Numbers](https://codeforces.com/problemset/problem/1416/A) | 1500 | Occurrence gaps, maximum window length and answer propagation |

**What you should get from this section:** Build reliable recognition for monotonic queues, extrema and constrained windows. Focus on the invariant that makes the window valid, and prove why moving a boundary cannot skip an optimal answer.

## **7. Circular windows, sequence transformations and greedy combinations**

7 problems

1200–1900

| **#** | **Problem** | **Rating** | **Concepts to learn** |
| ----- | --------- | ---------- | -------------------- |
| 51 | [1672D — Cyclic Rotation](https://codeforces.com/problemset/problem/1672/D) | 1700 | Two pointers, duplicate handling and sequence transformation |
| 52 | [853B — Jury Meeting](https://codeforces.com/problemset/problem/853/B) | 1800 | Sort event times, maintain a feasible time window and optimize a round trip |
| 53 | [1891C — Smilo and Monsters](https://codeforces.com/problemset/problem/1891/C) | 1500 | Greedy pairing, sorted values and two-ended processing |
| 54 | [1539C — Stable Groups](https://codeforces.com/problemset/problem/1539/C) | 1400 | Sort adjacent gaps, budget allocation and merging groups |
| 55 | [702C — Cellular Network](https://codeforces.com/problemset/problem/702/C) | 1500 | Nearest-neighbor distance with sorted two pointers |
| 56 | [924B — Three-level Laser](https://codeforces.com/problemset/problem/924/B) | 1600 | Sorted window, bounded difference and binary search/two pointers |
| 57 | [1413C — Perform Easily](https://codeforces.com/problemset/problem/1413/C) | 1900 | Small candidate range, sorted events and multi-pointer window |

**What you should get from this section:** Build reliable recognition for circular windows, sequence transformations and greedy combinations. Focus on the invariant that makes the window valid, and prove why moving a boundary cannot skip an optimal answer.

## **8. Advanced mixed-pattern and tricky problems**

8 problems

1400–2000

| **#** | **Problem** | **Rating** | **Concepts to learn** |
| ----- | --------- | ---------- | -------------------- |
| 58 | [1630B — Range and Partition](https://codeforces.com/problemset/problem/1630/B) | 1800 | Binary search, frequency balance, partition construction and two pointers |
| 59 | [1659D — Reverse Sort Sum](https://codeforces.com/problemset/problem/1659/D) | 1900 | Difference reconstruction, prefix accumulation and data structures |
| 60 | [1622D — Shuffle](https://codeforces.com/problemset/problem/1622/D) | 2000 | Combinatorics, sliding interval and counting valid selections |
| 61 | [2259F — Binary Bubble Sort Inversions](https://codeforces.com/problemset/problem/2259/F) | 1800 | Inversion counting, data structures and two-pointer observations |
| 62 | [2271D — Target Infection](https://codeforces.com/problemset/problem/2271/D) | 1700 | Binary search, greedy feasibility and two-pointer interval reasoning |
| 63 | [2287B — Satori Komeiji and the Metro](https://codeforces.com/problemset/problem/2287/B) | 1700 | Binary search, greedy and two-pointer movement |
| 64 | [2296A — Arcade Lights](https://codeforces.com/problemset/problem/2296/A) | 1800 | Bitmasks, greedy selection and two-pointer constraints |
| 65 | [2295F — Monkey Jumps](https://codeforces.com/problemset/problem/2295/F) | 1800 | Graph reachability, shortest paths and two-pointer state constraints |


## **How to approach each problem**

| **Step** | **Your task** |
| -------- | ------------- |
| 1 | Attempt independently for 25–40 minutes. |
| 2 | Write a brute-force solution and identify the bottleneck. |
| 3 | Define the window precisely: inclusive/exclusive boundaries and maintained state. |
| 4 | State the validity condition and prove why the left/right pointer movement is safe. |
| 5 | Implement in C++ and analyze time and space complexity. |
| 6 | Record the pattern, invariant, edge cases and the reason a simpler approach fails. |
| 7 | Re-solve after 2–3 days without seeing your code. |

