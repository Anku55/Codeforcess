# **Codeforces Practice Sheet — Ordered Set and Order Statistics**

40 problems (39 Codeforces contest problems + 1 Codeforces Gym problem)

Coverage: PBDS / order-statistics trees, dynamic ranks, interval sweeps, offline queries and related structures

## **Core C++ ordered-set template**

GNU C++ Policy-Based Data Structures (PBDS) provides `order_of_key(x)` and `find_by_order(k)`: the former counts elements strictly smaller than `x`, and the latter returns the zero-based k-th element.

```cpp
#include <ext/pb_ds/assoc_container.hpp>
#include <ext/pb_ds/tree_policy.hpp>
using namespace __gnu_pbds;

using ordered_set = tree<
    pair<long long, int>,
    null_type,
    less<pair<long long, int>>,
    rb_tree_tag,
    tree_order_statistics_node_update
>;
```

**Duplicates:** store `(value, unique_id)` pairs. Do not use `less_equal` as the comparator; it violates the strict-ordering requirements and makes erase/find behavior unreliable.

**Basic operations:**

```cpp
os.insert({value, id});
os.erase({value, id});
int less_than_x = os.order_of_key({x, INT_MIN});
int less_or_equal_x = os.order_of_key({x, INT_MAX});
int greater_than_x = (int)os.size() - less_or_equal_x;
auto kth = os.find_by_order(k); // 0-based; check kth != os.end()
```

The `less_or_equal_x` line assumes all stored IDs are strictly smaller than `INT_MAX`. Use a wider ID type or a safe sentinel if that is not guaranteed.

## **1. Ordered-set fundamentals, dynamic multiset and order statistics**

5 problems

1500–2400

| **#** | **Problem** | **Rating** | **Concepts to learn** |
| ----- | --------- | ---------- | -------------------- |
| 1 | [1354D — Multiset](https://codeforces.com/problemset/problem/1354/D) | 1900 | Dynamic insertions and delete-the-k-th-smallest queries; PBDS `find_by_order`; use `(value,id)` pairs for duplicates |
| 2 | [1732D1 — Balance (Easy Version)](https://codeforces.com/problemset/problem/1732/D1) | 1500 | Dynamic insertion and finding the smallest missing multiple; successor search with an ordered set |
| 3 | [1732D2 — Balance (Hard Version)](https://codeforces.com/problemset/problem/1732/D2) | 2400 | Dynamic set queries at larger scale; ordered-set successor search and careful complexity analysis |
| 4 | [1436E — Complicated Computations](https://codeforces.com/problemset/problem/1436/E) | 2400 | Track mex over all subarrays; maintain candidate values and study ordered-set versus segment-tree solutions |
| 5 | [1883D — In Love](https://codeforces.com/problemset/problem/1883/D) | 1500 | Dynamic insertion/deletion of intervals; duplicate-safe multiset of left/right endpoints and extreme queries |

**What you should get from this section:** Identify the query being answered, decide whether an ordered set is the right structure, and understand the offline or alternative data-structure formulation when it is better.

## **2. Dynamic inversion counting and rank / prefix-order queries**

8 problems

1200–2000

| **#** | **Problem** | **Rating** | **Concepts to learn** |
| ----- | --------- | ---------- | -------------------- |
| 6 | [1579E2 — Array Optimization](https://codeforces.com/problemset/problem/1579/E2) | 1900 | Insert online and count smaller/greater existing values with `order_of_key`; dynamic inversion contribution |
| 7 | [61E — Enemy is Weak](https://codeforces.com/problemset/problem/61/E) | 1900 | Count decreasing triplets with two order-statistic passes or Fenwick trees |
| 8 | [459D — Pashmak and Parmida's problem](https://codeforces.com/problemset/problem/459/D) | 1800 | Build prefix/suffix frequencies, then count pairs satisfying a rank inequality |
| 9 | [1042D — Petya and Array](https://codeforces.com/problemset/problem/1042/D) | 1800 | Prefix-sum transformation; count earlier prefixes greater than a threshold using order statistics |
| 10 | [1676H1 — Maximum Crossings (Easy Version)](https://codeforces.com/problemset/problem/1676/H1) | 1200 | Count inversions in a permutation-like sequence; online ranks |
| 11 | [1676H2 — Maximum Crossings (Hard Version)](https://codeforces.com/problemset/problem/1676/H2) | 1600 | Large inversion counting with Fenwick/order-statistics structures |
| 12 | [1005E1 — Median on Segments (Permutations Edition)](https://codeforces.com/problemset/problem/1005/E1) | 1800 | Count subarrays with a target median via transformed prefix balances and rank counting |
| 13 | [1005E2 — Median on Segments (General Case Edition)](https://codeforces.com/problemset/problem/1005/E2) | 2000 | General median-subarray counting; prefix balance, coordinate compression and order-statistics queries |

**What you should get from this section:** Identify the query being answered, decide whether an ordered set is the right structure, and understand the offline or alternative data-structure formulation when it is better.

## **3. Nested, intersecting and overlapping intervals — sweep line**

6 problems

1700–2000

| **#** | **Problem** | **Rating** | **Concepts to learn** |
| ----- | --------- | ---------- | -------------------- |
| 14 | [652D — Nested Segments](https://codeforces.com/problemset/problem/652/D) | 1800 | Sort by left endpoint and count right endpoints with an order-statistics structure; nested interval counting |
| 15 | [1741F — Multi-Colored Segments](https://codeforces.com/problemset/problem/1741/F) | 2000 | Offline interval processing, sweep-line ordering and nearest segment of a different color |
| 16 | [612D — The Union of k-Segments](https://codeforces.com/problemset/problem/612/D) | 1800 | Sweep events, maintain active coverage and output maximal regions with coverage at least k |
| 17 | [1462F — The Treasure of the Segments](https://codeforces.com/problemset/problem/1462/F) | 1800 | Sort interval endpoints and count how many intervals fail to intersect a chosen segment |
| 18 | [1000C — Covered Points Count](https://codeforces.com/problemset/problem/1000/C) | 1700 | Difference events and coordinate sweep; recognize when event counting is better than an ordered set |
| 19 | [1278D — Segment Tree](https://codeforces.com/problemset/problem/1278/D) | 1800 | Sweep active intervals, detect crossing intersections and validate the resulting interval graph |

**What you should get from this section:** Identify the query being answered, decide whether an ordered set is the right structure, and understand the offline or alternative data-structure formulation when it is better.

## **4. 2D dominance, offline point counting and multidimensional order**

3 problems

1500–2200

| **#** | **Problem** | **Rating** | **Concepts to learn** |
| ----- | --------- | ---------- | -------------------- |
| 20 | [1915F — Greetings](https://codeforces.com/problemset/problem/1915/F) | 1500 | Sort by x-coordinate and count prior points with greater y; classic 2D dominance/inversion counting |
| 21 | [1045G — AI robots](https://codeforces.com/problemset/problem/1045/G) | 2200 | Offline sweep over position with a second-coordinate range query; multidimensional dominance |
| 22 | [1899G — Unusual Entertainment](https://codeforces.com/problemset/problem/1899/G) | 1900 | Euler-tour flattening plus offline subtree/permutation range queries; compare Fenwick, merge-sort tree and ordered-set approaches |

**What you should get from this section:** Identify the query being answered, decide whether an ordered set is the right structure, and understand the offline or alternative data-structure formulation when it is better.

## **5. K-th element, sequence reconstruction and dynamic selection**

4 problems

1600–2300

| **#** | **Problem** | **Rating** | **Concepts to learn** |
| ----- | --------- | ---------- | -------------------- |
| 23 | [1208D — Restore Permutation](https://codeforces.com/problemset/problem/1208/D) | 1900 | Repeatedly find the position of a required order statistic; Fenwick `find_kth` versus ordered-set selection |
| 24 | [1227D1 — Optimal Subsequences (Easy Version)](https://codeforces.com/problemset/problem/1227/D1) | 1600 | Select the k largest values, preserve original order and answer the requested rank |
| 25 | [1227D2 — Optimal Subsequences (Hard Version)](https://codeforces.com/problemset/problem/1227/D2) | 1800 | Offline sorting by value and order-statistic selection over original indices |
| 26 | [1601C — Optimal Insertion](https://codeforces.com/problemset/problem/1601/C) | 2300 | Insert elements into a sorted sequence while minimizing inversions; dynamic rank queries and Fenwick/order-statistic structures |

**What you should get from this section:** Identify the query being answered, decide whether an ordered set is the right structure, and understand the offline or alternative data-structure formulation when it is better.

## **6. Elimination, Josephus and dynamic rank maintenance**

5 problems

1500–2200 + Gym

| **#** | **Problem** | **Rating** | **Concepts to learn** |
| ----- | --------- | ---------- | -------------------- |
| 27 | [1154E — Two Teams](https://codeforces.com/problemset/problem/1154/E) | 1800 | Maintain active indices, select the maximum and remove its k nearest active neighbors using an ordered set |
| 28 | [1191D — Tokitsukaze, CSL and Stone Game](https://codeforces.com/problemset/problem/1191/D) | 1800 | Maintain sorted multiset values and reason about duplicates and adjacent gaps |
| 29 | [1019A — Elections](https://codeforces.com/problemset/problem/1019/A) | 1700 | Maintain party-wise costs and repeatedly select the cheapest available voters; multiset/heap simulation |
| 30 | [1179C — Serge and Dining Room](https://codeforces.com/problemset/problem/1179/C) | 2200 | Dynamic point updates and threshold/rank queries; ordered frequency structure or segment tree |
| 31 | [104397G — Josephus Problem 2 (Codeforces Gym)](https://codeforces.com/gym/104397/problem/G) | Unrated | Maintain surviving indices and repeatedly remove the k-th active position with `find_by_order` |

**What you should get from this section:** Identify the query being answered, decide whether an ordered set is the right structure, and understand the offline or alternative data-structure formulation when it is better.

## **7. Small-to-large merging on trees — related order-statistic practice**

5 problems

1900–2300

| **#** | **Problem** | **Rating** | **Concepts to learn** |
| ----- | --------- | ---------- | -------------------- |
| 32 | [375D — Tree and Queries](https://codeforces.com/problemset/problem/375/D) | 2000 | Subtree frequency queries; DSU on Tree/sack and small-to-large frequency structures |
| 33 | [600E — Lomsat gelral](https://codeforces.com/problemset/problem/600/E) | 2000 | Merge color-frequency structures small-to-large and maintain the maximum-frequency colors |
| 34 | [246E — Blood Cousins Return](https://codeforces.com/problemset/problem/246/E) | 2000 | Distinct names by depth in a subtree; sack technique and small-to-large maps |
| 35 | [570D — Tree Requests](https://codeforces.com/problemset/problem/570/D) | 1900 | Subtree-at-depth parity masks; Euler tour and DSU on Tree |
| 36 | [1009F — Dominant Indices](https://codeforces.com/problemset/problem/1009/F) | 2000 | Merge depth-frequency data small-to-large and find the depth with maximum frequency |

**What you should get from this section:** Identify the query being answered, decide whether an ordered set is the right structure, and understand the offline or alternative data-structure formulation when it is better.

## **8. When NOT to use an ordered set — Fenwick, segment tree and offline alternatives**

4 problems

1900–2500

| **#** | **Problem** | **Rating** | **Concepts to learn** |
| ----- | --------- | ---------- | -------------------- |
| 37 | [2064E — Mycraft Sand Sort](https://codeforces.com/problemset/problem/2064/E) | 2400 | Recent high-difficulty order-statistics application; compare an ordered-set solution with offline/Fenwick formulations |
| 38 | [2059E1 — Stop Gaming (Easy Version)](https://codeforces.com/problemset/problem/2059/E1) | 2500 | Recent contest problem with ordered-set/two-set style state maintenance; reason about update costs |
| 39 | [1187D — Subarray Sorting](https://codeforces.com/problemset/problem/1187/D) | 2400 | Use a segment tree or Fenwick structure to find and remove the current minimum; learn why a PBDS is not automatically best |
| 40 | [1905D — Cyclic MEX](https://codeforces.com/problemset/problem/1905/D) | 2000 | Range updates and global maximum over cyclic MEX values; lazy segment tree is the appropriate structure |

**What you should get from this section:** Identify the query being answered, decide whether an ordered set is the right structure, and understand the offline or alternative data-structure formulation when it is better.

## **Additional implementation drills (not included in the 40-problem count)**

These are excellent for directly implementing the patterns that have few canonical Codeforces tasks:

- [CSES 1076 — Sliding Window Median](https://cses.fi/problemset/task/1076): maintain a sliding window and report its median using two multisets or an order-statistics tree.
- [CSES 1077 — Sliding Window Cost](https://cses.fi/problemset/task/1077): maintain lower/upper halves and the sum of each half to answer median cost.
- [CSES 2163 — Josephus Problem II](https://cses.fi/problemset/task/2163): repeatedly remove the k-th remaining index.
- [CSES 2166 — Prefix Sum Queries](https://cses.fi/problemset/task/2166): compare a PBDS-based approach with a segment tree; the segment tree is the natural choice for range aggregate updates.
- [CSES 1144 — Salary Queries](https://cses.fi/problemset/task/1144): dynamic value updates and count salaries in a range; coordinate compression + Fenwick is usually preferable.

## **Suggested solving progression**

1. **Stage 1 — Problems 1–5:** PBDS API, dynamic multiset, duplicate keys, successor and mex queries.
2. **Stage 2 — Problems 6–13:** inversion counting, prefix-rank queries and order statistics.
3. **Stage 3 — Problems 14–19:** interval nesting, intersections, sweep-line and endpoint order.
4. **Stage 4 — Problems 20–22:** 2D dominance and offline point counting.
5. **Stage 5 — Problems 23–26:** k-th element, sequence reconstruction and offline selection.
6. **Stage 6 — Problems 27–31:** elimination, Josephus simulation, dynamic rank and updates.
7. **Stage 7 — Problems 32–36:** tree subtrees, sack/DSU on Tree and small-to-large merging.
8. **Stage 8 — Problems 37–40:** advanced alternatives and knowing when Fenwick/segment trees outperform PBDS.

## **How to approach each problem**

| **Step** | **Your task** |
| -------- | ------------- |
| 1 | Identify whether the query needs rank, k-th selection, predecessor/successor, min/max or interval counting. |
| 2 | Decide whether values are unique; if not, use `(value, id)` pairs for a PBDS multiset. |
| 3 | For inversions, sweep left-to-right or right-to-left and count the rank contribution of each element. |
| 4 | For intervals and points, sort events carefully and define how ties are handled (inclusive vs exclusive endpoints). |
| 5 | For deletions, identify the exact key/ID to erase; never rely on `less_equal`. |
| 6 | For offline queries, sort by one coordinate/time and maintain the other coordinate in a Fenwick tree or ordered set. |
| 7 | Compare PBDS against coordinate compression + Fenwick tree / segment tree for memory and constant factors. |
| 8 | Implement in C++ and test duplicates, empty sets, first/last order statistics and equal coordinates. |
| 9 | Re-solve after 2–3 days without seeing your code. |

## **Core ordered-set patterns to recognize**

- **Dynamic rank:** `order_of_key(x)` gives the number of active keys strictly smaller than x.
- **K-th selection:** `find_by_order(k)` returns the zero-based k-th active key.
- **Dynamic inversion counting:** the number of earlier values greater than the current value is `size - count(<= x)`.
- **Duplicate-safe multiset:** store `(value, unique_id)`; erase the exact pair.
- **Nested intervals:** sort one endpoint and rank-count the other endpoint.
- **Sweep-line active set:** insert intervals/points when they become active and erase them after their event.
- **2D dominance:** sort by x, then query the number of active y-values below/above a threshold.
- **Sliding-window order statistics:** insert incoming, erase outgoing and select the median or arbitrary k-th value.
- **Josephus / elimination:** maintain live indices and remove `find_by_order(current_rank)`.
- **Dynamic leaderboard:** erase an old `(score,id)`, insert the new score and query the rank.
- **Subtree order statistics:** combine Euler-tour/subtree traversal with ordered containers; compare with wavelet/merge-sort trees.
- **Small-to-large merging:** merge the smaller subtree container into the larger one; distinguish DSU-on-Tree from Union-Find.
- **Offline alternatives:** use sorting + Fenwick for rank counts, segment trees for range aggregates, or compression for bounded coordinates.

## **When to avoid PBDS ordered sets**

- Use coordinate compression + Fenwick for pure insert/delete/count-less-than/k-th queries over known values when performance and memory matter.
- Use a segment tree for range aggregates, lazy range updates, or richer mergeable node information.
- Use a wavelet tree / merge-sort tree for static range k-th or range-count queries.
- Use sorting + sweep-line when all events are known offline and an active ordered structure is unnecessary.
- PBDS is GNU-specific and unavailable on some compilers; check the contest compiler.
- PBDS nodes have high memory overhead and pointer-heavy operations. The 1354D statement's 28 MB memory limit makes a Fenwick solution a safer choice than a node-based tree.


