# **Codeforces Practice Sheet — Heaps and Priority Queues**

58 unique problems (57 Codeforces contest problems + 1 Gym problem)

1400–2400 rating

Codeforces

## **How this sheet is organized**

This sheet covers binary heap operations, min/max heaps, lazy invalidation, greedy selection, bounded Top-K heaps, scheduling, heaps in shortest paths, Prim/MST, and regret-based greedy.

**Important:** Not every graph problem below is a standalone heap problem. In Dijkstra and Prim, the priority queue is the engine that repeatedly extracts the next best state/edge. Some greedy problems also have sorting-based alternatives; the Concepts column says when a heap is a natural implementation versus an alternative.

## **1. Heap operations, priority ordering and simulations**

7 problems

1400–2000

| **#** | **Problem** | **Rating** | **Concepts to learn** |
| ----- | --------- | ---------- | -------------------- |
| 1 | [681C — Heap Operations](https://codeforces.com/problemset/problem/681/C) | 1600 | Binary min-heap operations, insert/get-min/remove-min, repairing an inconsistent operation log |
| 2 | [1353D — Constructing the Array](https://codeforces.com/problemset/problem/1353/D) | 1600 | Priority queue of segments; choose maximum-length interval with a tie-break rule |
| 3 | [1579D — Productive Meeting](https://codeforces.com/problemset/problem/1579/D) | 1400 | Max-heap of frequencies; repeatedly extract the two largest counts and reinsert decremented values |
| 4 | [923B — Producing Snow](https://codeforces.com/problemset/problem/923/B) | 1600 | Min-heap/event processing by pile finishing time; handle active intervals and expiration |
| 5 | [1106D — Lunar New Year and a Wander](https://codeforces.com/problemset/problem/1106/D) | 1500 | Min-heap frontier traversal to produce the lexicographically smallest discovery order |
| 6 | [1515C — Phoenix and Towers](https://codeforces.com/problemset/problem/1515/C) | 1400 | Min-heap load balancing; assign each arriving block to the currently shortest tower |
| 7 | [899E — Segments Removal](https://codeforces.com/problemset/problem/899/E) | 2000 | Max-heap with lazy invalidation, linked-list neighbors and merging adjacent equal-value segments |

**What you should get from this section:** Understand what the heap is ordering, why the top element is the next safe choice, and how updates or stale entries are handled without breaking correctness.

## **2. Greedy selection, Top-K and bounded heaps**

11 problems

1500–2400

| **#** | **Problem** | **Rating** | **Concepts to learn** |
| ----- | --------- | ---------- | -------------------- |
| 8 | [1526C1 — Potions (Easy Version)](https://codeforces.com/problemset/problem/1526/C1) | 1500 | Maximize selected items while preserving prefix feasibility; maintain chosen negative values |
| 9 | [1526C2 — Potions (Hard Version)](https://codeforces.com/problemset/problem/1526/C2) | 1600 | Fixed-size/variable-size min-heap of selected values; remove the worst choice when feasibility breaks |
| 10 | [1140C — Playlist](https://codeforces.com/problemset/problem/1140/C) | 1600 | Sort by the controlling minimum attribute and maintain the k largest lengths with a min-heap |
| 11 | [1399E1 — Weights Division (easy version)](https://codeforces.com/problemset/problem/1399/E1) | 1700 | Max-heap by marginal reduction per operation; repeatedly apply the best available halving |
| 12 | [1399E2 — Weights Division (hard version)](https://codeforces.com/problemset/problem/1399/E2) | 2000 | Two classes of operation costs, gain buckets and heap-based marginal optimization |
| 13 | [1428E — Carrots for Rabbits](https://codeforces.com/problemset/problem/1428/E) | 2200 | Max-heap of split gains; repeatedly split the piece with the largest reduction in squared cost |
| 14 | [808E — Selling Souvenirs](https://codeforces.com/problemset/problem/808/E) | 2300 | Knapsack with a small number of weight classes; maintain the best candidates with heaps/prefix maxima |
| 15 | [1114B — Yet Another Array Partitioning Task](https://codeforces.com/problemset/problem/1114/B) | 1500 | Keep the largest k values using a bounded min-heap, then construct partition cuts |
| 16 | [1337C — Linova and Kingdom](https://codeforces.com/problemset/problem/1337/C) | 1700 | Tree contribution scores and Top-K selection; heap as an alternative to sorting |
| 17 | [799C — Fountains](https://codeforces.com/problemset/problem/799/C) | 1600 | Budget-constrained Top-K selection; maintain the best affordable beauty values with prefix maxima or heaps |
| 18 | [865D — Buy Low Sell High](https://codeforces.com/problemset/problem/865/D) | 2400 | Min-heap and regret greedy; retroactively replace an earlier buy/sell decision to improve profit |

**What you should get from this section:** Understand what the heap is ordering, why the top element is the next safe choice, and how updates or stale entries are handled without breaking correctness.

## **3. Priority-driven greedy scheduling and resource allocation**

8 problems

1400–2000

| **#** | **Problem** | **Rating** | **Concepts to learn** |
| ----- | --------- | ---------- | -------------------- |
| 19 | [1665C — Tree Infection](https://codeforces.com/problemset/problem/1665/C) | 1600 | Greedy scheduling of independent child groups; max-heap simulation as an alternative to binary-search feasibility |
| 20 | [1876A — Helmets in Night Light](https://codeforces.com/problemset/problem/1876/A) | 1400 | Use the cheapest available broadcast cost first; min-heap formulation of marginal distribution costs |
| 21 | [1539D — PriceFixed](https://codeforces.com/problemset/problem/1539/D) | 1600 | Process demand by deadlines/prices; maintain currently available cheapest items with an ordered structure or heap |
| 22 | [1374E2 — Reading Books (hard version)](https://codeforces.com/problemset/problem/1374/E2) | 1800 | Choose required liked books with minimum total time; heaps can maintain the cheapest valid candidates |
| 23 | [1342D — Multiple Testcases](https://codeforces.com/problemset/problem/1342/D) | 1600 | Frequency buckets and greedy group construction; priority ordering of remaining capacities |
| 24 | [1891C — Smilo and Monsters](https://codeforces.com/problemset/problem/1891/C) | 1500 | Repeatedly process the largest remaining piles; max-heap simulation and greedy batching |
| 25 | [1665B — Array Cloning Technique](https://codeforces.com/problemset/problem/1665/B) | 1500 | Frequency concentration and repeatedly doubling the largest group; compare heap simulation with a direct formula |
| 26 | [1791G2 — Teleporters (Hard Version)](https://codeforces.com/problemset/problem/1791/G2) | 1900 | Choose the cheapest feasible remaining costs after an initial payment; Top-K/heap formulation |

**What you should get from this section:** Understand what the heap is ordering, why the top element is the next safe choice, and how updates or stale entries are handled without breaking correctness.

## **4. Dijkstra fundamentals with a min-heap**

8 problems

1700–2000

| **#** | **Problem** | **Rating** | **Concepts to learn** |
| ----- | --------- | ---------- | -------------------- |
| 27 | [20C — Dijkstra?](https://codeforces.com/problemset/problem/20/C) | 1900 | Classic min-heap Dijkstra, stale-entry handling and shortest-path reconstruction |
| 28 | [938D — Buy a Ticket](https://codeforces.com/problemset/problem/938/D) | 2000 | Multi-source Dijkstra; initialize every city with its ticket cost and expand from all sources |
| 29 | [449B — Jzzhu and Cities](https://codeforces.com/problemset/problem/449/B) | 2000 | Dijkstra with multiple direct source routes; identify redundant equal/longer routes |
| 30 | [545E — Paths and Trees](https://codeforces.com/problemset/problem/545/E) | 1900 | Dijkstra plus minimum-weight shortest-path tree reconstruction |
| 31 | [1076D — Edge Deletion](https://codeforces.com/problemset/problem/1076/D) | 1800 | Dijkstra with parent-edge tracking; greedily output a prefix of the shortest-path tree |
| 32 | [1433G — Reducing Delivery Cost](https://codeforces.com/problemset/problem/1433/G) | 1700 | Repeated shortest-path runs and evaluating a candidate zero-cost edge |
| 33 | [567E — President and Roads](https://codeforces.com/problemset/problem/567/E) | 2000 | Forward and reverse Dijkstra; classify edges on shortest paths and compute repair costs |
| 34 | [1915G — Bicycles](https://codeforces.com/problemset/problem/1915/G) | 1800 | Dijkstra on an expanded state including the best bicycle speed acquired so far |

**What you should get from this section:** Understand what the heap is ordering, why the top element is the next safe choice, and how updates or stale entries are handled without breaking correctness.

## **5. Advanced Dijkstra: state spaces, portals and modified transitions**

8 problems

1800–2400

| **#** | **Problem** | **Rating** | **Concepts to learn** |
| ----- | --------- | ---------- | -------------------- |
| 35 | [1486E — Paired Payment](https://codeforces.com/problemset/problem/1486/E) | 2000 | Dijkstra on states that remember the first edge weight; pair transitions and state compression |
| 36 | [1520G — To Go Or Not To Go?](https://codeforces.com/problemset/problem/1520/G) | 1800 | Grid shortest path with portals; combine local movement and global portal transitions |
| 37 | [2014E — Rendez-vous de Marian et Robin](https://codeforces.com/problemset/problem/2014/E) | 1800 | Run Dijkstra from two sources with a speed-changing state after taking a horse |
| 38 | [1715E — Long Way Home](https://codeforces.com/problemset/problem/1715/E) | 2200 | Repeated Dijkstra combined with a structured all-pairs shortcut transition |
| 39 | [715B — Complete The Graph](https://codeforces.com/problemset/problem/715/B) | 2200 | Repeated Dijkstra while assigning unknown edge weights to meet an exact shortest-path target |
| 40 | [1650G — Counting Shortcuts](https://codeforces.com/problemset/problem/1650/G) | 2200 | Shortest-path distances plus counting paths at distance d or d+1 |
| 41 | [1422D — Returning Home](https://codeforces.com/problemset/problem/1422/D) | 2300 | Compressed graph and Dijkstra over special-coordinate transitions |
| 42 | [1473E — Minimum Path](https://codeforces.com/problemset/problem/1473/E) | 2400 | Layered-state Dijkstra with one free edge and one doubled edge |

**What you should get from this section:** Understand what the heap is ordering, why the top element is the next safe choice, and how updates or stale entries are handled without breaking correctness.

## **6. Heap-based graph construction: Prim, Kruskal and MST hybrids**

6 problems

1600–2000

| **#** | **Problem** | **Rating** | **Concepts to learn** |
| ----- | --------- | ---------- | -------------------- |
| 43 | [1245D — Shichikuji and Power Grid](https://codeforces.com/problemset/problem/1245/D) | 1600 | MST with a virtual source; practice Prim using a min-heap as an alternative to Kruskal |
| 44 | [1095F — Make It Connected](https://codeforces.com/problemset/problem/1095/F) | 1800 | MST with cheap implicit edges; compare heap-based Prim with the optimized Kruskal solution |
| 45 | [1468J — Road Reform](https://codeforces.com/problemset/problem/1468/J) | 1600 | MST/Kruskal and threshold reasoning; understand where a priority queue can maintain candidate edges |
| 46 | [1513D — GCD and MST](https://codeforces.com/problemset/problem/1513/D) | 1800 | Greedy MST construction using sorted local edges, DSU and priority ordering |
| 47 | [609E — Minimum spanning tree for each edge](https://codeforces.com/problemset/problem/609/E) | 2000 | MST construction plus path-maximum queries; compare edge ordering with heap-based Prim |
| 48 | [160D — Edges in MST](https://codeforces.com/problemset/problem/160/D) | 1900 | Equal-weight Kruskal batches and classifying edges as critical, optional or useless |

**What you should get from this section:** Understand what the heap is ordering, why the top element is the next safe choice, and how updates or stale entries are handled without breaking correctness.

## **7. Advanced priority queues and K-th path exploration**

2 problems

2200–2300

| **#** | **Problem** | **Rating** | **Concepts to learn** |
| ----- | --------- | ---------- | -------------------- |
| 49 | [1196F — K-th Path](https://codeforces.com/problemset/problem/1196/F) | 2200 | K-th smallest pairwise shortest distance; sparse shortest-path processing and best-first/heap exploration variants |
| 50 | [1442C — Graph Transpositions](https://codeforces.com/problemset/problem/1442/C) | 2300 | Shortest path with transition costs depending on the number of transpositions; Dijkstra over a transformed state |

**What you should get from this section:** Understand what the heap is ordering, why the top element is the next safe choice, and how updates or stale entries are handled without breaking correctness.


## **8. Lazy Deletion, Stale Entries and Two-Heap Patterns**

2 new problems

2200–2600

| **#** | **Problem** | **Rating** | **Concepts to learn** |
| ----- | --------- | ---------- | -------------------- |
| 51 | [1542D — Priority Queue](https://codeforces.com/problemset/problem/1542/D) | 2200 | Model insert and delete-min operations on every subsequence; priority-queue semantics combined with DP and combinatorics |
| 52 | [1416D — Graph and Queries](https://codeforces.com/problemset/problem/1416/D) | 2600 | Reverse edge deletions with DSU; maintain component elements and repeatedly extract the maximum using an auxiliary ordered structure or heap with stale-entry handling |

**Existing problems to revisit for lazy deletion and stale entries:** #1 `681C — Heap Operations`, #4 `923B — Producing Snow`, and #7 `899E — Segments Removal`. The last two are especially useful for understanding expiration, merged segments and invalidated heap entries.

**Two-heaps median maintenance:** Codeforces has relatively few canonical tasks whose intended solution is exactly a max-heap for the lower half plus a min-heap for the upper half. Do this as a separate implementation drill: support insertion, median query, and deletion (using IDs/frequency counters and lazy cleanup). Do not mistake every median problem for a two-heaps problem.

**What you should get from this section:** Distinguish stale-entry cleanup from arbitrary deletion, and understand when two heaps can maintain a rank boundary such as a median.

## **9. Greedy with Regret and Heap-Based Graph Algorithms**

No additional unique problems; use the following cross-references from the original 50.

| **Pattern** | **Problems already in this sheet** | **What to learn** |
| ----------- | ---------------------------------- | ----------------- |
| Greedy with regret / undoing an earlier choice | #18 `865D — Buy Low Sell High` | Push a candidate, later replace an earlier decision when it improves the global result |
| Marginal-gain greedy | #11–13 `1399E1`, `1399E2`, `1428E` | Repeatedly take the largest available reduction/gain; update the candidate's new priority |
| Dijkstra with lazy stale-state removal | #27–34 `20C`, `938D`, `449B`, `545E`, `1076D`, `1433G`, `567E`, `1915G` | Push improved distances and ignore stale heap entries when popped |
| Expanded-state / transformed Dijkstra | #35–42 `1486E`, `1520G`, `2014E`, `1715E`, `715B`, `1650G`, `1422D`, `1473E` | Heap states must contain every property that affects future transitions |
| Prim / Kruskal and MST edge ordering | #43–48 `1245D`, `1095F`, `1468J`, `1513D`, `609E`, `160D` | Understand Prim's priority queue frontier versus Kruskal's sorting + DSU |

**What you should get from this section:** A heap is not the greedy proof. It is the data structure that exposes the next candidate. Prove why that candidate is safe, and for regret-greedy problems explain precisely how a later choice can revise an earlier one.

## **10. Slope Trick, Mergeable Heaps and Small-to-Large Merging**

6 new problems

2000–2400 + Gym

| **#** | **Problem** | **Rating** | **Concepts to learn** |
| ----- | --------- | ---------- | -------------------- |
| 53 | [713C — Sonya and Problem Without a Legend](https://codeforces.com/problemset/problem/713/C) | 2300 | Canonical slope-trick DP: maintain breakpoints of a convex piecewise-linear cost function with heaps |
| 54 | [102331F — Fast Spanning Tree (Gym)](https://codeforces.com/problemset/gymProblem/102331/F) | Unrated | DSU components with component-local priority queues; merge heaps small-to-large and process newly eligible edges |
| 55 | [600E — Lomsat gelral](https://codeforces.com/problemset/problem/600/E) | 2000 | DSU on Tree / small-to-large frequency-container merging; this is a mergeable-container pattern, not a meldable priority queue |
| 56 | [1009F — Dominant Indices](https://codeforces.com/problemset/problem/1009/F) | 2000 | Small-to-large merging of depth-frequency arrays; retain the largest subtree structure |
| 57 | [741D — Arpa's letter-marked tree and Mehrdad's Dokhtar-kosh paths](https://codeforces.com/problemset/problem/741/D) | 2200 | DSU on Tree, small-to-large subtree processing and XOR parity masks |
| 58 | [2001E1 — Deterministic Heap (Easy Version)](https://codeforces.com/problemset/problem/2001/E1) | 2400 | Combinatorics and tree DP over deterministic binary-heap structure; heap-shape reasoning, not a meldable-heap implementation |

**Important coverage note:** `713C` is the strongest standard Codeforces slope-trick example. Codeforces has a very small pool of direct slope-trick problems; do not pad this section with unrelated heap problems. `102331F` is the direct mergeable-priority-queue example. `600E`, `1009F` and `741D` teach the closely related small-to-large / DSU-on-Tree family, but their containers are frequency structures rather than heaps.

**What you should get from this section:** Learn to represent convex DP functions by slope breakpoints, merge component-local priority queues efficiently, and distinguish meldable heaps from the broader small-to-large merging technique.

## **Suggested solving progression**

Solve in order. Learn the heap invariant first, then add lazy deletion, regret-greedy, graph frontiers, slope trick and mergeable-container techniques. The final sections are advanced extensions; the Gym task is unrated.

## **Your Heap completion plan**

1. **Stage 1 — Problems 1–7**

   Heap operations, min/max priority queues, tie-breaking, lazy invalidation and linked-structure updates.

   Learn to maintain a correct priority ordering under insertions and removals.
2. **Stage 2 — Problems 8–18**

   Top-K selection, bounded heaps, keep-the-best-k and split-gain optimization.

   Learn to discard the worst candidate when a new choice improves the solution.
3. **Stage 3 — Problems 19–26**

   Scheduling, resource allocation, deadlines and priority-driven simulations.

   Learn to choose the next task/event based on a changing priority.
4. **Stage 4 — Problems 27–34**

   Dijkstra with a min-heap, stale entries and shortest-path reconstruction.

   Understand why extracting the smallest tentative distance is safe.
5. **Stage 5 — Problems 35–42**

   Dijkstra on expanded states, portals, edge transformations and constrained shortest paths.

   Learn to include every relevant property in the state and heap key.
6. **Stage 6 — Problems 43–48**

   Prim, Kruskal comparisons, MST edge classification and path queries.

   Distinguish the role of a heap in Prim from DSU's role in Kruskal.
7. **Stage 7 — Problems 49–50**

   K-th path exploration and advanced graph-state ordering.

   Learn best-first processing and transformed shortest-path states.
8. **Stage 8 — Problems 51–52**

   Priority-queue operation sequences, reverse DSU and component maximum extraction.

   Learn stale-entry cleanup and offline processing.
9. **Stage 9 — Problems 53–58**

   Slope trick, mergeable priority queues, small-to-large tree containers and heap-structure DP.

   Learn which structure is being merged; a meldable heap, a frequency map and a DSU-on-tree sack are related but not interchangeable.

## **How to approach each problem**

| **Step** | **Your task** |
| -------- | ------------- |
| 1 | Decide whether the next operation needs the minimum, maximum, or a specific priority among candidates. |
| 2 | Define the heap key completely, including tie-breakers. |
| 3 | State what each heap element represents and when it becomes stale. |
| 4 | For greedy problems, prove why extracting the top element is safe; for regret greedy, explain how a later choice can replace an earlier one. |
| 5 | For Dijkstra, distinguish tentative distance from finalized distance and ignore stale heap entries. |
| 6 | For Top-K, state exactly which k candidates are retained and why removing the root is correct. |
| 7 | Implement in C++ with `priority_queue`, custom comparators and safe handling of duplicates. |
| 8 | Analyze total pushes/pops; aim for O((n + m) log n) in graph settings where appropriate. |
| 9 | Re-solve after 2–3 days without seeing your code. |

## **Core heap and priority-queue patterns to recognize**

- **Min-heap / max-heap:** repeatedly extract the smallest or largest key.
- **Custom comparator and tie-breaking:** order by multiple fields, such as value then index.
- **Lazy deletion / stale entries:** push updated versions and discard obsolete entries when they reach the top.
- **Heap + linked list / DSU:** update neighboring segments while the heap selects the next valid segment.
- **Top-K / bounded heap:** keep only the best k or smallest k candidates.
- **Greedy split / marginal gain:** repeatedly apply the operation with the largest benefit or greatest reduction in cost.
- **Scheduling and event simulation:** process the next event by time, deadline, cost or priority.
- **Heap-based load balancing:** assign work to the least-loaded resource.
- **Regret / retroactive greedy:** use a heap to revise an earlier choice when a better future option appears.
- **Dijkstra:** min-heap frontier of tentative distances; handle stale distance entries.
- **Expanded-state Dijkstra:** include additional state dimensions in the heap key.
- **Prim's MST:** min-heap of frontier edges; contrast with Kruskal + DSU.
- **K-th / best-first exploration:** generate candidate states in increasing cost/order and stop when the required rank is reached.
- **Lazy deletion:** mark an entry invalid in an external array/map and discard it only when it reaches the heap top; use unique IDs when equal values coexist.
- **Two-heaps median:** keep the lower half in a max-heap and upper half in a min-heap; rebalance sizes and boundary values after updates. For deletion, combine IDs/frequency counters with lazy cleanup.
- **Regret greedy:** store the opportunity to undo/replace an earlier decision; prove why the heap's replacement operation preserves an optimal partial solution.
- **Slope trick:** maintain a convex piecewise-linear DP function through its slope-change points, typically represented by one or two heaps.
- **Meldable / mergeable heaps:** merge two component-local priority queues without reinserting every element; small-to-large merging is one practical strategy.
- **Small-to-large subtree merging:** merge the smaller frequency structure into the larger one; this is related to mergeable heaps but is not itself a heap algorithm.
- **When not to use a heap:** arbitrary k-th deletion, range queries and ordered traversal may require Fenwick trees, segment trees, balanced BSTs or sorting instead.

