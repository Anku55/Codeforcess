# **05 — Graphs and Trees: Shortest Paths**

---

## **10. Standard Dijkstra & Path Reconstruction**


| # | Rating | Codeforces Problem | Why It Fits |
|---:|---:|---|---|
| 1 | 1800 | [1076D — Edge Deletion](https://codeforces.com/problemset/problem/1076/D) | Run Dijkstra from vertex 1 and retain up to `k` predecessor edges from the resulting shortest-path tree so that as many vertices as possible preserve their optimal distance. |
| 2 | 1900 | [20C — Dijkstra?](https://codeforces.com/problemset/problem/20/C) | Apply Dijkstra to a non-negative weighted undirected graph and reconstruct the shortest path from vertex 1 to vertex `n` using predecessor information. |
| 3 | 1900 | [144D — Missile Silos](https://codeforces.com/problemset/problem/144/D) | Run single-source Dijkstra and use the final distances to count vertices and interior road positions lying at an exact shortest-path distance from the source. |
| 4 | 2000 | [545E — Paths and Trees](https://codeforces.com/problemset/problem/545/E) | Build a shortest-path tree from the source while selecting minimum-weight incoming edges among edges that preserve each vertex's shortest distance. |

### **Learning Outcomes**

After completing this category, you should be comfortable with:

- Implementing Dijkstra with a min-priority queue.
- Correctly handling stale priority-queue entries.
- Storing predecessor edges or vertices.
- Reconstructing a shortest path.
- Building a shortest-path tree and reasoning about shortest-distance equality.
- Using distances to answer geometric or edge-interior queries.

---

## **11. State-Space / Layered Graph Dijkstra**

**Focus areas:**

- Expanding a graph state from `node` to `(node, state)`.
- Tracking a speed, transport mode, or resource state.
- Modelling whether a special action has been used.
- Running Dijkstra over an expanded state graph.
- Dominance between states at the same original vertex.
- Modelling constrained movement without treating it as ordinary single-state Dijkstra.

| # | Rating | Codeforces Problem | Why It Fits |
|---:|---:|---|---|
| 1 | 1800 | [2014E — Rendez-vous de Marian et Robin](https://codeforces.com/problemset/problem/2014/E) | Model each traveller's state by the current vertex and whether a horse has been acquired, since using a horse halves every remaining edge cost. |
| 2 | 1800 | [1915G — Bicycles](https://codeforces.com/problemset/problem/1915/G) | Run Dijkstra over states containing both the current city and the best bicycle speed acquired so far, because the cost of future edges depends on that state. |
| 3 | 1800 | [1725M — Moving Both Hands](https://codeforces.com/problemset/problem/1725/M) | Transform the directed graph into layered shortest-path states to model the two-hand movement process and compute the required minimum travel times. |
| 4 | 2100 | [1801D — The way home](https://codeforces.com/problemset/problem/1801/D) | Augment the current city with the best earning rate encountered so far, since the money available for future flights depends on the path history. |

### **Learning Outcomes**

After completing this category, you should be comfortable with:

- Identifying when the current vertex alone is not a sufficient state.
- Defining a compact state such as `(vertex, horse-used)` or `(vertex, current-speed)`.
- Designing transitions between expanded states.
- Running Dijkstra over the expanded state space.
- Avoiding invalid state compression when different histories produce different future costs.

---

## **12. Reverse Graph & Multi-Endpoint Dijkstra**

**Focus areas:**

- Reversing directed edges to answer many-to-one shortest-path queries.
- Multi-source Dijkstra.
- Initializing Dijkstra with several starting distances.
- Virtual super-source modelling.
- Repeated Dijkstra runs from multiple endpoints.
- Building a smaller transfer graph from shortest-path reachability.

| # | Rating | Codeforces Problem | Why It Fits |
|---:|---:|---|---|
| 1 | 1900 | [95C — Volleyball](https://codeforces.com/problemset/problem/95/C) | Run weighted shortest paths from taxi locations to determine which destinations each taxi can serve, then solve the shortest path on the resulting taxi-transfer graph. |
| 2 | 2000 | [449B — Jzzhu and Cities](https://codeforces.com/problemset/problem/449/B) | Initialize Dijkstra with the capital and all train destinations to perform a multi-source shortest-path computation and identify redundant train routes. |
| 3 | 2000 | [938D — Buy a Ticket](https://codeforces.com/problemset/problem/938/D) | Treat every city's ticket price as an initial distance, equivalent to adding a virtual super-source, and run one multi-source Dijkstra to find the cheapest total cost for every city. |
| 4 | 2100 | [1433G — Reducing Delivery Cost](https://codeforces.com/problemset/problem/1433/G) | Compute shortest-path distances from multiple vertices and test candidate roads as zero-cost replacements when minimizing the total cost of the requested journeys. |

### **Learning Outcomes**

After completing this category, you should be comfortable with:

- Reversing directed edges when many queries share a destination.
- Initializing Dijkstra from multiple sources.
- Modelling a virtual super-source without explicitly adding it.
- Running Dijkstra from several relevant endpoints.
- Building a transfer graph using shortest-path reachability or distance limits.

---

## **13. Shortest Paths on Implicit / Range Graphs**

**Focus areas:**

- Representing a large family of edges without explicitly storing every edge.
- Segment-tree graph construction.
- Connecting a vertex to an interval of vertices.
- Point-to-range and range-to-point graph transitions.
- Skipping already-processed vertices when expanding ranges.
- Integrating range structures with Dijkstra.

<badge color="warning">No strict in-range candidate verified</badge>

No problem is listed in this category. The canonical Codeforces problem `786B — Legacy` uses segment-tree graph construction for weighted range edges, but its rating is 2300, above the requested maximum. `1601B — Frog Traveler` is rated 1900 and has interval-like transitions, but it minimizes a number of equal-cost jumps and is solved as an unweighted traversal problem, so it violates the weighted-shortest-path boundary.

### **Learning Outcomes**

This category remains a required topic in the folder's learning plan, but it does not yet have a verified problem within the requested rating and algorithmic constraints.

---

## **14. Bellman-Ford, SPFA & Negative Cycles**

**Focus areas:**

- Relaxing edges repeatedly.
- Bellman-Ford with negative edge weights.
- Detecting negative cycles.
- Determining which vertices are affected by a reachable negative cycle.
- Bounded-edge shortest paths.
- Understanding when Dijkstra is invalid.

<badge color="warning">No strict in-range candidate verified</badge>

No problem is listed in this category. The search did not establish four Codeforces problems rated 1500–2100 whose intended solutions genuinely require Bellman-Ford/SPFA, negative-cycle handling, or a bounded-edge relaxation process. I have not substituted ordinary Dijkstra problems or unrelated DAG dynamic programming problems.

### **Learning Outcomes**

This category remains a required topic in the folder's learning plan, but the current verified Codeforces list does not contain a sufficiently strong in-range problem set.

---

## **15. Floyd-Warshall & Incremental Updates**

**Focus areas:**

- All-pairs shortest paths.
- Floyd-Warshall dynamic programming.
- Weighted distance matrices.
- Incremental edge insertions.
- Reverse-order vertex additions.
- Shortest-path updates after graph changes.
- APSP on a compressed graph.

| # | Rating | Codeforces Problem | Why It Fits |
|---:|---:|---|---|
| 1 | 1700 | [295B — Greg and Graph](https://codeforces.com/problemset/problem/295/B) | Process vertex deletions in reverse as vertex additions and maintain the sum of all-pairs shortest distances with Floyd-Warshall updates. |
| 2 | 1800 | [33B — String Problem](https://codeforces.com/problemset/problem/33/B) | Use Floyd-Warshall on a small weighted character-conversion graph to compute the cheapest conversion cost between every pair of letters. |
| 3 | 1900 | [25C — Roads in Berland](https://codeforces.com/problemset/problem/25/C) | Update an existing all-pairs shortest-distance matrix after each newly added weighted road using incremental Floyd-style relaxations. |
| 4 | 2000 | [400D — Dima and Bacteria](https://codeforces.com/problemset/problem/400/D) | Compress each bacterial type into a group and run Floyd-Warshall on the weighted graph of groups to answer minimum-cost reachability queries. |

### **Learning Outcomes**

After completing this category, you should be comfortable with:

- Implementing Floyd-Warshall with the intermediate vertex as the outer loop.
- Understanding the `O(n^3)` time and `O(n^2)` space requirements.
- Updating all-pairs distances after inserting a weighted edge.
- Processing vertex additions in reverse deletion order.
- Compressing a graph before performing APSP when the number of relevant groups is small.

---

## **16. System of Difference Constraints**

**Focus areas:**

- Translating inequalities into directed weighted edges.
- Representing `x_u - x_v <= w` as a graph constraint.
- Feasibility of systems of inequalities.
- Shortest-path bounds on variable differences.
- Detecting inconsistent constraints.
- Using shortest paths or DAG propagation when the constraint graph has additional structure.

| # | Rating | Codeforces Problem | Why It Fits |
|---:|---:|---|---|
| 1 | 1900 | [1842D — Tenzing and His Animal Friends](https://codeforces.com/problemset/problem/1842/D) | Convert the restrictions `|T_u - T_v| <= y` into a system of difference constraints represented by weighted edges, then use shortest-path distances to determine the maximum feasible schedule. |
| 2 | 2000 | [1131D — Gourmet Choice](https://codeforces.com/problemset/problem/1131/D) | Translate the `<`, `>`, and `=` relations into integer difference constraints, merge equality classes with DSU, and propagate strict inequalities through the resulting directed acyclic graph. |

**Algorithmic note:** `1131D` is included as a difference-constraint graph problem, but its standard solution uses DSU plus topological longest-path propagation rather than Bellman-Ford. It should not be treated as a negative-cycle/Bellman-Ford exercise.

### **Learning Outcomes**

After completing this category, you should be comfortable with:

- Translating variable inequalities into graph edges.
- Understanding how path lengths bound differences between variables.
- Detecting infeasible systems through contradictory constraints.
- Recognising when equality compression or DAG structure permits a simpler solution than Bellman-Ford.
- Distinguishing a general difference-constraints problem from an ordinary shortest-path problem.

---

## **Final Collection Summary**

| Category | Problems |
|---|---:|
| 10. Standard Dijkstra & Path Reconstruction | 4 |
| 11. State-Space / Layered Graph Dijkstra | 4 |
| 12. Reverse Graph & Multi-Endpoint Dijkstra | 4 |
| 13. Shortest Paths on Implicit / Range Graphs | 0 |
| 14. Bellman-Ford, SPFA & Negative Cycles | 0 |
| 15. Floyd-Warshall & Incremental Updates | 4 |
| 16. System of Difference Constraints | 2 |
| **Total strictly mapped entries** | **18** |
| **Requested total** | **28** |

---

## **Suggested Solving Order**

1. **Standard Dijkstra** — establish the non-negative weighted shortest-path foundation and path reconstruction.
2. **State-Space Dijkstra** — learn how to expand vertices when the future cost depends on the path's accumulated state.
3. **Reverse and Multi-Source Dijkstra** — practise virtual sources, multiple initial distances, and multi-endpoint preprocessing.
4. **Floyd-Warshall** — learn all-pairs shortest paths and incremental distance updates.
5. **Difference Constraints** — convert inequalities into graph edges and derive feasible variable assignments from path bounds.
6. **Bellman-Ford and Negative Cycles** — study separately using a source with an appropriate negative-edge/negative-cycle problem set.
7. **Implicit and Range Graphs** — study segment-tree graph construction separately, starting with the canonical out-of-range reference problem.

For every problem:

1. Identify whether the graph has non-negative, negative, or state-dependent transition costs.
2. Define the exact state represented by each Dijkstra vertex.
3. Decide whether a single source, multiple sources, reversed edges, or all-pairs distances are needed.
4. State the relaxation rule and the invariant maintained by the algorithm.
5. Analyse time and space complexity, including any expanded state factor.
6. Reconstruct the required path or assignment from predecessor/constraint information.
7. Record why the chosen shortest-path formulation is correct.

---
