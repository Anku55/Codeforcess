# **05 — Graphs and Trees: BFS-DFS**

## **4. Connected Components & Implicit Grid Flood Fill**

| # | Rating | Codeforces Problem | Why It Fits |
|---:|---:|---|---|
| 1 | 1200 | [217A — Ice Skating](https://codeforces.com/problemset/problem/217/A) | Model snowdrifts sharing an x- or y-coordinate as connected vertices and count connected components using DFS. |
| 2 | 1400 | [445B — DZY Loves Chemistry](https://codeforces.com/problemset/problem/445/B) | Identify connected components in the chemical reaction graph and use their sizes to calculate the maximum danger. |
| 3 | 1600 | [377A — Maze](https://codeforces.com/problemset/problem/377/A) | Traverse the connected region of empty grid cells and mark selected cells as walls while preserving connectivity. |
| 4 | 1600 | [616C — The Labyrinth](https://codeforces.com/problemset/problem/616/C) | Precompute connected components of empty grid cells using DFS and use their sizes to answer queries for obstacle cells. |
| 5 | 1700 | [598D — Igor in the Museum](https://codeforces.com/problemset/problem/598/D) | Flood-fill each connected component of empty cells and precompute its total number of adjacent walls containing pictures. |

### **Learning Outcomes**

- Connected-component counting and traversal.
- Implicit graph modelling and grid flood fill.
- Component sizes and component-based preprocessing.

## **5. Multi-Source BFS & 0-1 BFS**

**Focus areas:**

- Multiple-source initialisation and simultaneous expansion.
- BFS layers and repeated rounds.
- Deque-based 0-1 BFS for edge weights in {0, 1}.
- BFS on implicit graphs.

| # | Rating | Codeforces Problem | Why It Fits |
|---:|---:|---|---|
| 1 | 1500 | [35C — Fire Again](https://codeforces.com/problemset/problem/35/C) | Start BFS simultaneously from all initially burning grid cells to determine the cell that catches fire last. |
| 2 | 1600 | [1593E — Gardener and Tree](https://codeforces.com/problemset/problem/1593/E) | Initialize a queue with all tree leaves and simulate simultaneous leaf-removal rounds using BFS-style layer processing. |
| 3 | 1800 | [1064D — Labyrinth](https://codeforces.com/problemset/problem/1064/D) | Apply 0-1 BFS to minimize the number of left moves and use horizontal displacement to determine the number of right moves. |
| 4 | 1800 | [1063B — Labyrinth](https://codeforces.com/problemset/problem/1063/B) | Model grid movement using a 0-1 shortest-path formulation to identify all cells reachable within the permitted horizontal-movement limits. |
| 5 | 1800 | [1283D — Christmas Trees](https://codeforces.com/problemset/problem/1283/D) | Run multi-source BFS from every Christmas tree on an implicit infinite integer line, expanding outward to select the nearest unoccupied positions. |

### **Learning Outcomes**

- Multiple-source initialisation and simultaneous expansion.
- BFS layers and repeated rounds.
- Deque-based 0-1 BFS for edge weights in {0, 1}.
- BFS on implicit graphs.

## **6. Bipartite Checking & 2-Coloring**

**Focus areas:**

- BFS/DFS two-coloring and odd-cycle detection.
- Opposite-color constraints and vertex partitions.
- Parity-based partitions and graph orientation.

| # | Rating | Codeforces Problem | Why It Fits |
|---:|---:|---|---|
| 1 | 1400 | [862B — Mahmoud and Ehab and the bipartiteness](https://codeforces.com/problemset/problem/862/B) | Use DFS or BFS to divide a tree into two independent color classes and calculate the maximum number of additional cross-partition edges. |
| 2 | 1500 | [687A — NP-Hard Problem](https://codeforces.com/problemset/problem/687/A) | Apply two-coloring to an undirected graph and determine whether its vertices can be divided into two disjoint vertex covers. |
| 3 | 1600 | [1702E — Split Into Two Sets](https://codeforces.com/problemset/problem/1702/E) | Construct a graph from domino pairs and determine whether its connected components can be two-colored without violating the assignment constraints. |
| 4 | 1700 | [1176E — Cover it!](https://codeforces.com/problemset/problem/1176/E) | Use BFS to divide vertices by their distance parity in a BFS tree and choose the smaller parity class to construct a valid covering set. |
| 5 | 1700 | [1144F — Graph Without Long Directed Paths](https://codeforces.com/problemset/problem/1144/F) | Use DFS-based two-coloring to partition vertices into source and sink groups, then orient every edge consistently between the groups. |

### **Learning Outcomes**

- BFS/DFS two-coloring and odd-cycle detection.
- Opposite-color constraints and vertex partitions.
- Parity-based partitions and graph orientation.

## **7. Cycle Detection & Reconstruction**

**Focus areas:**

- DFS cycle detection and parent tracking.
- Cycle components and unicyclic graph properties.
- Extracting cycle vertices and computing BFS distances from them.

| # | Rating | Codeforces Problem | Why It Fits |
|---:|---:|---|---|
| 1 | 1500 | [510B — Fox And Two Dots](https://codeforces.com/problemset/problem/510/B) | Use DFS with parent tracking to detect a cycle consisting of at least four adjacent cells containing the same character. |
| 2 | 1500 | [977E — Cyclic Components](https://codeforces.com/problemset/problem/977/E) | Traverse connected components and identify those in which every vertex has degree exactly two. |
| 3 | 1500 | [103B — Cthulhu](https://codeforces.com/problemset/problem/103/B) | Use DFS to verify connectivity and the edge-count condition for a connected unicyclic graph. |
| 4 | 1600 | [1833E — Round Dance](https://codeforces.com/problemset/problem/1833/E) | Model remembered neighbours as an undirected graph and analyse its connected components and cycle structures using graph traversal. |
| 5 | 1700 | [1873H — Mad City](https://codeforces.com/problemset/problem/1873/H) | Identify the cycle in a connected unicyclic graph and use BFS distances from the cycle to analyse the movement of both players. |

### **Learning Outcomes**

- DFS cycle detection and parent tracking.
- Cycle components and unicyclic graph properties.
- Extracting cycle vertices and computing BFS distances from them.

## **8. Topological Sort & DP on DAGs**

**Focus areas:**

- Indegree calculation and Kahn's algorithm.
- Queue-based topological ordering and directed-cycle detection.
- Longest-path or dependency DP in topological order.
- Indegree peeling in functional graphs.

| # | Rating | Codeforces Problem | Why It Fits |
|---:|---:|---|---|
| 1 | 1600 | [510C — Fox And Names](https://codeforces.com/problemset/problem/510/C) | Build a directed alphabet precedence graph from adjacent strings and use topological sorting to construct a valid character ordering or detect impossibility. |
| 2 | 1700 | [919D — Substring](https://codeforces.com/problemset/problem/919/D) | Use Kahn's algorithm to detect directed cycles and perform dynamic programming over the resulting topological order to calculate maximum character frequency along a path. |
| 3 | 1700 | [1573C — Book](https://codeforces.com/problemset/problem/1573/C) | Build prerequisite dependencies, use topological processing to detect cycles, and calculate the minimum number of reading passes using DAG DP. |
| 4 | 1800 | [1572A — Book](https://codeforces.com/problemset/problem/1572/A) | Process book dependencies using indegree-based topological ordering and calculate the minimum number of sequential reading rounds. |
| 5 | 1800 | [1872F — Selling a Menagerie](https://codeforces.com/problemset/problem/1872/F) | Apply Kahn-style indegree-zero removal to process acyclic portions of a functional directed graph before handling its remaining cycles. |

### **Learning Outcomes**

- Indegree calculation and Kahn's algorithm.
- Queue-based topological ordering and directed-cycle detection.
- Longest-path or dependency DP in topological order.
- Indegree peeling in functional graphs.

## **9. Complement Graph Traversal**

**Focus areas:**

- Complement graph representation and BFS on missing edges.
- Traversal without explicitly constructing the complement.
- Using a set of unvisited vertices for efficient complement-component discovery.

| # | Rating | Codeforces Problem | Why It Fits |
|---:|---:|---|---|
| 1 | 1600 | [601A — The Two Routes](https://codeforces.com/problemset/problem/601/A) | Find shortest paths in the railway graph and its complement road graph using BFS; this is a basic complement-traversal exercise, although its small constraints do not require the optimized std::set technique. |

### **Learning Outcomes**

- Complement graph representation and BFS on missing edges.
- Traversal without explicitly constructing the complement.
- Using a set of unvisited vertices for efficient complement-component discovery.

**Note on `1176E — Cover it!`:** It uses BFS-tree parity partitioning; it does not require the original graph itself to be bipartite. It is included as a parity-partition application, not as an odd-cycle detection exercise.

**Why the complement section has only one problem:** The strict complement-traversal requirement is particularly restrictive within the 1200–1850 rating range.

The following problems are excluded because they fall outside the requested range or violate the stated algorithmic boundaries:
- `920E — Connected Components?` — rated 2100.
- `190E — Counter Attack` — rated 2100.
- `1242B — 0-1 MST` — rated 1900 and uses an MST/DSU-oriented solution.

---

## **Final Collection Summary**

| Category | Problems |
|---|---:|
| 4. Connected Components & Implicit Grid Flood Fill | 5 |
| 5. Multi-Source BFS & 0-1 BFS | 5 |
| 6. Bipartite Checking & 2-Coloring | 5 |
| 7. Cycle Detection & Reconstruction | 5 |
| 8. Topological Sort & DP on DAGs | 5 |
| 9. Complement Graph Traversal | 1 |
| **Total** | **26** |

---

## **Suggested Solving Order**

1. **Connected Components & Implicit Grid Flood Fill** — establish traversal fundamentals and component preprocessing.
2. **Multi-Source BFS & 0-1 BFS** — learn simultaneous expansion, BFS layers, and deque-based shortest paths.
3. **Bipartite Checking & 2-Coloring** — practise coloring constraints and parity-based partitions.
4. **Cycle Detection & Reconstruction** — learn parent tracking, cycle structures, and unicyclic graph properties.
5. **Topological Sort & DP on DAGs** — move to directed dependencies and DAG dynamic programming.
6. **Complement Graph Traversal** — study traversal over missing edges and complement-graph representation.

For every problem:

1. Identify the graph model and define its vertices and edges.
2. Determine whether the graph is directed, undirected, implicit, or a grid.
3. Choose BFS or DFS based on the required information.
4. Track parent, color, indegree, distance, or component metadata only when needed.
5. State the invariant maintained by the traversal.
6. Analyse time and space complexity.
7. Record the core observation and why the chosen traversal is correct.

---
