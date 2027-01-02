# **05 — Graphs and Trees: Graph Fundamentals**


---

## **1. Graph Representation & Degree Properties**


| # | Rating | Codeforces Problem | Why It Fits |
|---:|---:|---|---|
| 1 | 1100 | [1255B — Fridge Lockers](https://codeforces.com/problemset/problem/1255/B) | Construct a multigraph satisfying minimum distinct-neighbour requirements using degree constraints and graph construction. |
| 2 | 1300 | [707B — Bakery](https://codeforces.com/problemset/problem/707/B) | Practice edge-list representation by scanning roads and finding the minimum-weight edge connecting storage and non-storage vertices without shortest-path algorithms. |
| 3 | 1300 | [1711B — Party](https://codeforces.com/problemset/problem/1711/B) | Apply degree parity and the handshaking lemma to reason about the parity of edges inside a selected vertex subset. |
| 4 | 1300 | [1829F — Forever Winter](https://codeforces.com/problemset/problem/1829/F) | Identify the structure of a snowflake graph by analysing its vertex-degree distribution. |
| 5 | 1300 | [1534C — Little Alawn's Puzzle](https://codeforces.com/problemset/problem/1534/C) | Model the puzzle as a 2-regular undirected multigraph whose connected pieces are cycles, and count them through cycle traversal. |
| 6 | 1400 | [107A — Dorm Water Supply](https://codeforces.com/problemset/problem/107/A) | Use in-degree and out-degree constraints to identify source-to-sink directed paths and follow their unique successors. |
| 7 | 1400 | [1475C — Ball in Berland](https://codeforces.com/problemset/problem/1475/C) | Model boys and girls as a bipartite graph and count valid pair combinations using vertex degrees on both sides. |
| 8 | 1400 | [1548A — Web of Lies](https://codeforces.com/problemset/problem/1548/A) | Maintain local adjacency counts based on vertex labels while dynamically inserting and removing undirected edges. |
| 9 | 1400 | [1579D — Productive Meeting](https://codeforces.com/problemset/problem/1579/D) | Construct a multigraph from prescribed vertex-degree budgets by repeatedly connecting vertices with the largest remaining degrees. |
| 10 | 1500 | [1325C — Ehab and Path-etic MEXs](https://codeforces.com/problemset/problem/1325/C) | Use tree-degree observations to identify a vertex with at least three neighbours and construct an optimal edge labelling without tree traversal. |

### **Learning Outcomes**

After completing this category, you should be comfortable with:

- Choosing an appropriate graph representation.
- Counting vertex degrees and understanding degree distributions.
- Applying the handshaking lemma and degree-parity arguments.
- Recognising simple graph structures from degree information.
- Modelling bipartite relationships.
- Constructing graphs under degree and adjacency constraints.

---

## **2. Functional Graphs (Successor Graphs)**

**Focus areas:**

- Representing directed edges using `next[u]`.
- Every vertex having one successor.
- Permutation cycles.
- Cycle detection through repeated successor steps.
- Cycle length calculation.
- Rho-shaped path and cycle structures.
- Periodic movement and repeated transitions.
- Handling successor paths that eventually terminate.

| # | Rating | Codeforces Problem | Why It Fits |
|---:|---:|---|---|
| 1 | 1000 | [1020B — Badge](https://codeforces.com/problemset/problem/1020/B) | The fundamental successor-graph problem where following `next[u]` eventually reaches an already visited vertex, revealing the cycle entry. |
| 2 | 1000 | [1249B1 — Books Exchange (easy version)](https://codeforces.com/problemset/problem/1249/B1) | Model the permutation as a successor graph and calculate the cycle length containing each starting vertex. |
| 3 | 1100 | [1472C — Long Jumps](https://codeforces.com/problemset/problem/1472/C) | Model each array position as a vertex with one forward successor, then accumulate path scores using simple reverse-order DP. |
| 4 | 1100 | [2008D — Sakurako's Hobby](https://codeforces.com/problemset/problem/2008/D) | Decompose a permutation into cycles and calculate the number of black vertices reachable from every starting vertex. |
| 5 | 1300 | [1968D — Permutation Game](https://codeforces.com/problemset/problem/1968/D) | Analyse movement along permutation cycles and calculate maximum achievable prefix scores without binary lifting. |
| 6 | 1400 | [1670C — Where is the Pizza?](https://codeforces.com/problemset/problem/1670/C) | Build a successor permutation from two given permutations and use cycle decomposition to count independent choices under fixed-position constraints. |
| 7 | 1400 | [2033E — Sakurako, Kosuke, and the Permutation](https://codeforces.com/problemset/problem/2033/E) | Use permutation-cycle lengths to determine the minimum swaps required to transform every cycle into fixed points or 2-cycles. |

### **Learning Outcomes**

After completing this category, you should be comfortable with:

- Modelling a one-successor-per-vertex system.
- Following successor pointers and identifying cycles.
- Computing cycle lengths in permutations.
- Understanding the path-plus-cycle structure of functional graphs.
- Applying cycle decomposition to repeated transitions and permutation problems.

---

## **3. Tournament & Special Graph Properties**

**Focus areas:**

- Complete directed graphs.
- Tournament construction.
- Constructive graph building.
- Star graph construction.
- Directed cycle properties.
- Hamiltonian path construction in special graphs.
- Graph diameter through structural observations.
- Bipartite graph edge-counting arguments.
- Minimum and maximum edge configurations.
- Vertex-cover observations and edge-count bounds.

| # | Rating | Codeforces Problem | Why It Fits |
|---:|---:|---|---|
| 1 | 1200 | [1428B — Belted Rooms](https://codeforces.com/problemset/problem/1428/B) | Analyse a directed cycle containing one-way and two-way edges using local direction and circular connectivity observations. |
| 2 | 1200 | [1433D — Districts Connection](https://codeforces.com/problemset/problem/1433/D) | Construct a connected graph using edges between different colour groups, exploiting a representative vertex and star-like construction. |
| 3 | 1200 | [1559C — Mocha and Hiking](https://codeforces.com/problemset/problem/1559/C) | Construct a Hamiltonian path in a directed graph by strategically inserting its additional vertex into the fixed chain. |
| 4 | 1200 | [1581B — Diameter of Graph](https://codeforces.com/problemset/problem/1581/B) | Determine graph feasibility and construct suitable complete or star-like structures using edge counts and diameter observations. |
| 5 | 1300 | [1065B — Vasya and Isolated Vertices](https://codeforces.com/problemset/problem/1065/B) | Derive minimum and maximum possible isolated-vertex counts using extremal edge-count arguments. |
| 6 | 1400 | [417C — Football](https://codeforces.com/problemset/problem/417/C) | Construct a regular tournament by orienting complete-graph edges so that every team achieves the required number of wins. |
| 7 | 1400 | [1764C — Doremy's City Construction](https://codeforces.com/problemset/problem/1764/C) | Maximise the number of edges under a forbidden monotonic two-edge path condition using structural graph observations and edge counting. |
| 8 | 1500 | [1169B — Pairs](https://codeforces.com/problemset/problem/1169/B) | Determine whether two vertices can cover every edge of an undirected graph using a structural observation about candidate endpoints. |
| 9 | 1500 | [1487C — Minimum Ties](https://codeforces.com/problemset/problem/1487/C) | Construct tournament outcomes for every pair of teams while minimising ties through cyclic orientation and symmetry. |

### **Learning Outcomes**

After completing this category, you should be comfortable with:

- Recognising structural properties of directed and undirected graphs.
- Constructing connected graphs using representative vertices.
- Building Hamiltonian paths in specially structured graphs.
- Reasoning about graph diameter and edge-count constraints.
- Applying extremal arguments to isolated vertices and edge configurations.
- Constructing tournaments through cyclic orientation and symmetry.

---

