# **Codeforces Practice Sheet — Disjoint Set Union (DSU)**

65 unique problems

Core coverage: DSU fundamentals through advanced offline/dynamic variants

Codeforces + Codeforces Gym

## **How this sheet is organized**

This sheet covers ordinary Union-Find, DSU metadata, parity/potential constraints, Kruskal/MST, offline queries, successor DSU, rollback DSU, and DSU on Tree.

**Important distinction:** DSU on Tree (also called sack or small-to-large subtree processing) is not the same data structure as Disjoint Set Union. It is included in its own section because it is commonly grouped with DSU in competitive-programming learning paths.

## **1. DSU fundamentals: connectivity, components and cycle detection**

11 problems

1000–1800

| **#** | **Problem** | **Rating** | **Concepts to learn** |
| ----- | --------- | ---------- | -------------------- |
| 1 | [217A — Ice Skating](https://codeforces.com/problemset/problem/217/A) | 1200 | Connected components in a geometric graph; minimum edges to connect all components |
| 2 | [277A — Learning Languages](https://codeforces.com/problemset/problem/277/A) | 1400 | Bipartite person-language graph, component counting and global connectivity |
| 3 | [1167C — News Distribution](https://codeforces.com/problemset/problem/1167/C) | 1400 | Union groups, component sizes and answering membership-size queries |
| 4 | [755C — PolandBall and Forest](https://codeforces.com/problemset/problem/755/C) | 1200 | Detect connected components in a graph that represents a forest |
| 5 | [25D — Roads not only in Berland](https://codeforces.com/problemset/problem/25/D) | 1800 | Detect redundant edges/cycles and reconnect components with minimum changes |
| 6 | [445B — DZY Loves Chemistry](https://codeforces.com/problemset/problem/445/B) | 1100 | Component sizes and multiplicative contribution of independent components |
| 7 | [977E — Cyclic Components](https://codeforces.com/problemset/problem/977/E) | 1500 | Classify components by edge/vertex degree structure |
| 8 | [771A — Bear and Friendship Condition](https://codeforces.com/problemset/problem/771/A) | 1500 | Component edge counts, component sizes and complete-graph validation |
| 9 | [1829E — The Lakes](https://codeforces.com/problemset/problem/1829/E) | 1100 | Grid connected components, component aggregation and maximum component sum |
| 10 | [1249B1 — Books Exchange (easy version)](https://codeforces.com/problemset/problem/1249/B1) | 1000 | Permutation cycles, component size and repeated mapping |
| 11 | [1249B2 — Books Exchange (hard version)](https://codeforces.com/problemset/problem/1249/B2) | 1200 | Cycle decomposition and component-size queries |

**What you should get from this section:** Understand which DSU variant is being maintained, what information belongs to each component/root, and what invariant makes a merge safe.

## **2. Structural DSU: component metadata, ordering and equivalence classes**

7 problems

1100–1600

| **#** | **Problem** | **Rating** | **Concepts to learn** |
| ----- | --------- | ---------- | -------------------- |
| 12 | [1609D — Social Network](https://codeforces.com/problemset/problem/1609/D) | 1600 | Maintain component sizes, merge largest components and answer online connectivity statistics |
| 13 | [1131F — Asya And Kittens](https://codeforces.com/problemset/problem/1131/F) | 1500 | Maintain component sequence/order while merging adjacent groups |
| 14 | [500B — New Year Permutation](https://codeforces.com/problemset/problem/500/B) | 1600 | Use graph components to determine which positions can exchange values |
| 15 | [939D — Love Rescue](https://codeforces.com/problemset/problem/939/D) | 1600 | Merge character-equivalence classes and minimize replacement operations |
| 16 | [1263D — Secret Passwords](https://codeforces.com/problemset/problem/1263/D) | 1400 | Build character-word connectivity and count connected groups |
| 17 | [886C — Petya and Catacombs](https://codeforces.com/problemset/problem/886/C) | 1300 | Identify first visits and reuse component/representative information |
| 18 | [2008D — Sakurako's Hobby](https://codeforces.com/problemset/problem/2008/D) | 1100 | Permutation cycles, component aggregation and counting marked positions |

**What you should get from this section:** Understand which DSU variant is being maintained, what information belongs to each component/root, and what invariant makes a merge safe.

## **3. Structural & Weighted DSU: parity, potentials and constraint merging**

7 problems

1400–2000

| **#** | **Problem** | **Rating** | **Concepts to learn** |
| ----- | --------- | ---------- | -------------------- |
| 19 | [1131D — Gourmet Choice](https://codeforces.com/problemset/problem/1131/D) | 2000 | Merge equality constraints, compress variables and build a DAG for inequalities |
| 20 | [1850H — The Third Letter](https://codeforces.com/problemset/problem/1850/H) | 1700 | Difference constraints; weighted/potential DSU can track relative offsets and contradictions |
| 21 | [1594D — The Number of Imposters](https://codeforces.com/problemset/problem/1594/D) | 1800 | Parity constraints, contradiction detection and maximum bipartition contribution |
| 22 | [1702E — Split Into Two Sets](https://codeforces.com/problemset/problem/1702/E) | 1600 | Degree-two graph structure, component cycles and bipartite assignment |
| 23 | [468B — Two Sets](https://codeforces.com/problemset/problem/468/B) | 1600 | Build two complementary assignment constraints and reason by connected components |
| 24 | [1332C — K-Complete Word](https://codeforces.com/problemset/problem/1332/C) | 1500 | Union symmetric/periodic string positions into equivalence classes |
| 25 | [1559D1 — Mocha and Diana (Easy Version)](https://codeforces.com/problemset/problem/1559/D1) | 1400 | Maintain two independent DSUs and add edges that are safe in both forests |

**What you should get from this section:** Understand which DSU variant is being maintained, what information belongs to each component/root, and what invariant makes a merge safe.

## **4. Kruskal, Minimum Spanning Trees and DSU on weighted graphs**

10 problems

1600–2100

| **#** | **Problem** | **Rating** | **Concepts to learn** |
| ----- | --------- | ---------- | -------------------- |
| 26 | [1468J — Road Reform](https://codeforces.com/problemset/problem/1468/J) | 1600 | Kruskal, spanning-tree connectivity and minimizing maximum edge-weight deviation |
| 27 | [1095F — Make It Connected](https://codeforces.com/problemset/problem/1095/F) | 1800 | Virtual/special vertex, edge sorting and Kruskal with an optimized edge set |
| 28 | [1513D — GCD and MST](https://codeforces.com/problemset/problem/1513/D) | 1800 | Process values in increasing order, connect while gcd permits and use DSU for Kruskal |
| 29 | [1242B — 0-1 MST](https://codeforces.com/problemset/problem/1242/B) | 1800 | MST on the complement graph, component discovery and DSU |
| 30 | [1508C — Complete the MST](https://codeforces.com/problemset/problem/1508/C) | 1900 | Use missing edges/complement structure and DSU to finish an MST |
| 31 | [160D — Edges in MST](https://codeforces.com/problemset/problem/160/D) | 1900 | Classify edges as in every/some/no MST by processing equal-weight batches |
| 32 | [609E — Minimum spanning tree for each edge](https://codeforces.com/problemset/problem/609/E) | 2000 | Build an MST, then answer forced-edge MST costs using tree path maxima |
| 33 | [1213G — Path Queries](https://codeforces.com/problemset/problem/1213/G) | 1800 | Sort edges and queries; each union contributes the product of component sizes |
| 34 | [1857G — Counting Graphs](https://codeforces.com/problemset/problem/1857/G) | 1800 | Kruskal order, component-size products and combinatorial counting of valid edges |
| 35 | [1108F — MST Unification](https://codeforces.com/problemset/problem/1108/F) | 2100 | Process equal-weight edge groups and count changes needed to make the MST unique |

**What you should get from this section:** Understand which DSU variant is being maintained, what information belongs to each component/root, and what invariant makes a merge safe.

## **5. Offline Queries & Auxiliary Data Structures**

9 problems

1300–2500

| **#** | **Problem** | **Rating** | **Concepts to learn** |
| ----- | --------- | ---------- | -------------------- |
| 36 | [722C — Destroying Array](https://codeforces.com/problemset/problem/722/C) | 1600 | Reverse deletions into insertions; DSU maintains active segment sums |
| 37 | [920F — SUM and REPLACE](https://codeforces.com/problemset/problem/920/F) | 2000 | Successor DSU skips stable positions while a segment tree maintains sums |
| 38 | [899E — Segments Removal](https://codeforces.com/problemset/problem/899/E) | 2000 | Merge neighboring equal-value segments with DSU and a priority queue |
| 39 | [875B — Sorting the Coins](https://codeforces.com/problemset/problem/875/B) | 1500 | Maintain active intervals/components as positions become activated |
| 40 | [292D — Connected Components](https://codeforces.com/problemset/problem/292/D) | 1900 | Answer edge-range deletion queries using prefix/suffix spanning forests |
| 41 | [1416D — Make Them Equal](https://codeforces.com/problemset/problem/1416/D) | 1900 | Reverse edge deletions, DSU component merges and an auxiliary structure for maximum extraction |
| 42 | [1706E — Qpwoeirut and Vertices](https://codeforces.com/problemset/problem/1706/E) | 2300 | Offline connectivity thresholds, DSU over edge prefixes and divide-and-conquer/query processing |
| 43 | [1575J — Jeopardy of Dropped Balls](https://codeforces.com/problemset/problem/1575/J) | 1500 | Successor-style DSU skips consecutive cells already converted to downward movement |
| 44 | [1253F — Cheap Robot](https://codeforces.com/problemset/problem/1253/F) | 2500 | Shortest paths plus Kruskal reconstruction tree/DSU for bottleneck-style queries |

**What you should get from this section:** Understand which DSU variant is being maintained, what information belongs to each component/root, and what invariant makes a merge safe.

## **6. Dynamic & Rollback DSU**

6 problems

2200–2600 + Gym

| **#** | **Problem** | **Rating** | **Concepts to learn** |
| ----- | --------- | ---------- | -------------------- |
| 45 | [1444C — Team-Building](https://codeforces.com/problemset/problem/1444/C) | 2500 | Bipartite constraints by group pairs; rollback/parity DSU while testing consistency |
| 46 | [891C — Envy](https://codeforces.com/problemset/problem/891/C) | 2300 | Offline MST edge-set queries; temporarily merge equal-weight groups and rollback |
| 47 | [1140F — Extending Set of Points](https://codeforces.com/problemset/problem/1140/F) | 2600 | Dynamic insert/delete points, convert lifetimes to time intervals and use rollback DSU |
| 48 | [1681F — Unique Occurrences](https://codeforces.com/problemset/problem/1681/F) | 2300 | Offline divide-and-conquer/tree processing with DSU-style state maintenance |
| 49 | [2222F — Building Tree](https://codeforces.com/problemset/problem/2222/F) | 2600 | Divide and conquer over edge weights, Kruskal-style processing and rollback DSU |
| 50 | [100551A — Connect and Disconnect (Codeforces Gym)](https://codeforces.com/gym/100551/problem/A) | Unrated | Classic offline dynamic connectivity: segment tree over time plus rollback DSU |

**What you should get from this section:** Understand which DSU variant is being maintained, what information belongs to each component/root, and what invariant makes a merge safe.

## **7. DSU on Tree: sack technique and small-to-large subtree merging**

7 problems

1900–2300

| **#** | **Problem** | **Rating** | **Concepts to learn** |
| ----- | --------- | ---------- | -------------------- |
| 51 | [570D — Tree Requests](https://codeforces.com/problemset/problem/570/D) | 1900 | Sack/DSU-on-tree, depth parity masks and subtree frequency queries |
| 52 | [208E — Blood Cousins](https://codeforces.com/problemset/problem/208/E) | 1900 | Euler tour, ancestor grouping and subtree counting; small-to-large alternatives |
| 53 | [246E — Blood Cousins Return](https://codeforces.com/problemset/problem/246/E) | 2000 | Distinct colors by depth in subtrees using sack/small-to-large merging |
| 54 | [375D — Tree and Queries](https://codeforces.com/problemset/problem/375/D) | 2000 | Subtree frequency queries with DSU on Tree and frequency-of-frequency tracking |
| 55 | [1009F — Dominant Indices](https://codeforces.com/problemset/problem/1009/F) | 2000 | Merge depth-frequency vectors small-to-large and find the dominant depth |
| 56 | [741D — Arpa's letter-marked tree and Mehrdad's Dokhtar-kosh paths](https://codeforces.com/problemset/problem/741/D) | 2200 | DSU on Tree with XOR parity masks to find the longest valid path in a subtree |
| 57 | [600E — Lomsat gelral](https://codeforces.com/problemset/problem/600/E) | 2300 | Classic sack technique: merge smaller subtree data into the largest and maintain color frequencies |

**What you should get from this section:** Understand which DSU variant is being maintained, what information belongs to each component/root, and what invariant makes a merge safe.

## **8. Recent and advanced DSU hybrids**

8 problems

1100–2100

| **#** | **Problem** | **Rating** | **Concepts to learn** |
| ----- | --------- | ---------- | -------------------- |
| 58 | [2290D — Letters Down](https://codeforces.com/problemset/problem/2290/D) | 1100 | Merge character/position equivalence classes and maintain connected groups |
| 59 | [2257C — Spying on the Beaver](https://codeforces.com/problemset/problem/2257/C) | 1200 | Tree/graph component structure and DSU-based connectivity reasoning |
| 60 | [2171D — Rae Taylor and Trees (Easy Version)](https://codeforces.com/problemset/problem/2171/D) | 1400 | Tree connectivity, component construction and DSU with a greedy invariant |
| 61 | [2171F — Rae Taylor and Trees (Hard Version)](https://codeforces.com/problemset/problem/2171/F) | 1600 | Extend the easy construction with stronger constraints and DSU/greedy processing |
| 62 | [2234C — Vessels, Heights and Two Versions (Easy Version)](https://codeforces.com/problemset/problem/2234/C) | 1200 | Successor DSU to skip already processed positions in a circular structure |
| 63 | [2234F — Vessels, Heights and Two Versions (Hard Version)](https://codeforces.com/problemset/problem/2234/F) | 2000 | Advanced successor/component maintenance with greedy and two-pointer structure |
| 64 | [2249C — Double-Rift Dial](https://codeforces.com/problemset/problem/2249/C) | 2100 | Maintain consecutive-value blocks with DSU while processing cyclic prefixes |
| 65 | [2292F — Pink-Black](https://codeforces.com/problemset/problem/2292/F) | 2000 | Connected components with edge colors; characterize alternating closed walks inside components |

**What you should get from this section:** Understand which DSU variant is being maintained, what information belongs to each component/root, and what invariant makes a merge safe.

## **Suggested solving progression**

Follow this sequence. Do not start with rollback or DSU on Tree before the ordinary DSU invariants are automatic.

## **Your DSU completion plan**

1. **Stage 1 — Problems 1–11**

   `find`, `unite`, path compression, union by size/rank, component count and cycle detection.

   Build a correct and reusable DSU implementation.
2. **Stage 2 — Problems 12–18**

   Component metadata, component ordering, equivalence classes and permutation cycles.

   Learn what extra information must be merged when two roots unite.
3. **Stage 3 — Problems 19–25**

   Structural constraints, parity relations, weighted/potential relations and multiple DSUs.

   Learn to store relative information between a vertex and its component representative.
4. **Stage 4 — Problems 26–35**

   Kruskal, MST variants, equal-weight edge batches and complement-graph connectivity.

   Learn to use DSU as the connectivity engine inside a sorted-edge algorithm.
5. **Stage 5 — Problems 36–44**

   Reverse processing, successor DSU, offline range queries, segment merging and reconstruction trees.

   Learn when preprocessing or reversing operations converts a hard update into a simple union.
6. **Stage 6 — Problems 45–50**

   Rollback DSU, temporary unions, segment tree over time and offline dynamic connectivity.

   Learn why rollback DSU normally avoids path compression and uses snapshots/history.
7. **Stage 7 — Problems 51–57**

   DSU on Tree, sack, small-to-large subtree data and frequency aggregation.

   Keep this separate from ordinary Union-Find; the merge direction and state lifetime are different.
8. **Stage 8 — Problems 58–65**

   Recent DSU hybrids with strings, trees, successor structures, cyclic intervals and colored graphs.

   Practice identifying the DSU role inside a larger solution.

## **How to approach each problem**

| **Step** | **Your task** |
| -------- | ------------- |
| 1 | Identify what each DSU component represents. |
| 2 | Define the root invariant: size, sum, minimum, maximum, color, parity, potential, or another aggregate. |
| 3 | Prove what changes when two different roots are merged. |
| 4 | Decide whether path compression is valid; for rollback DSU, normally use union by size without path compression. |
| 5 | Check repeated unions, self-component edges, disconnected vertices and contradictory constraints. |
| 6 | For offline tasks, decide whether to reverse operations, sort queries, use a segment tree over time, or build a reconstruction tree. |
| 7 | Implement in C++ and analyze complexity, including the cost of auxiliary structures. |
| 8 | Re-solve after 2–3 days without seeing your code. |

## **Core DSU patterns to recognize**

- **Basic Union-Find:** path compression + union by size/rank; connectivity and cycle checks.
- **Component metadata:** size, sum, minimum, maximum, frequency maps, order or representative data stored at roots.
- **Multiple DSUs:** maintain connectivity under two or more independent constraint systems.
- **Parity DSU:** store xor/parity from a node to its root; handle bipartite and opposite/same-color constraints.
- **Weighted / potential DSU:** store a relative difference or potential from a node to its root; detect inconsistent equations.
- **DSU over equivalence classes:** merge positions, characters, indices or variables that must become equivalent.
- **Kruskal DSU:** process edges by weight and merge components to build or analyze MSTs.
- **Complement-graph DSU:** efficiently discover components when edges are defined by absence of original edges.
- **Reverse-time DSU:** turn deletions into insertions by processing operations backward.
- **Successor DSU:** link a processed position to the next unprocessed position so future scans skip it.
- **Offline queries + auxiliary structures:** prefix/suffix forests, segment trees, heaps, Fenwick/segment trees or reconstruction trees alongside DSU.
- **Rollback DSU:** log every changed field, take snapshots and undo unions when leaving a recursive/time segment.
- **DSU on Tree / sack:** keep the largest child's data, merge smaller subtrees and answer subtree frequency queries; this is a separate tree technique, not Union-Find.

## **Important implementation rules**

- Ordinary DSU: path compression and union by size/rank are compatible and give near-constant amortized operations.
- Rollback DSU: do not use ordinary path compression unless every parent rewrite is also logged; the standard implementation uses union by size and a history stack.
- Weighted/parity DSU: update the stored relation carefully when roots are swapped during union by size.
- Component metadata: update it only after confirming the roots are different.
- Successor DSU: use a sentinel position `n + 1` or equivalent so the final skip is safe.
- DSU on Tree: small-to-large refers to merging subtree data structures; it is not the same as unioning graph vertices.



