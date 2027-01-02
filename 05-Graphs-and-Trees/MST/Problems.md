# Codeforces Practice Sheet — 05. Graphs and Trees / MST

**20 problems**

---

## 17. Kruskal’s & Prim’s MST

**7 problems**

**1600–1900**

| **#** | **Problem** | **Rating** | **Concepts to learn** |
|---|---|---:|---|
| 1 | [1133F1 — Spanning Tree with Maximum Degree](https://codeforces.com/problemset/problem/1133/F1) | 1600 | Construct a spanning tree maximizing the degree of a vertex; adjacent unweighted spanning-tree construction. |
| 2 | [1468J — Road Reform](https://codeforces.com/problemset/problem/1468/J) | 1800 | Construct an MST while minimizing the cost of adjusting selected edge weights relative to a threshold. |
| 3 | [436C — Dungeons and Candies](https://codeforces.com/problemset/problem/436/C) | 1800 | Build an MST over levels using Hamming distance between grid configurations and a virtual-source construction. |
| 4 | [472D — Design Tutorial: Inverse the Problem](https://codeforces.com/problemset/problem/472/D) | 1900 | Recover a weighted tree from a distance matrix using dense-graph MST construction and verify the resulting tree distances. |
| 5 | [1095F — Make It Connected](https://codeforces.com/problemset/problem/1095/F) | 1900 | Optimize an implicit complete graph whose ordinary edge costs are \(a_i+a_j\), alongside special edges. |
| 6 | [1245D — Shichikuji and Power Grid](https://codeforces.com/problemset/problem/1245/D) | 1900 | Model power stations using a virtual source and construct an MST with Manhattan-distance-based connection costs. |
| 7 | [1133F2 — Spanning Tree with One Fixed Degree](https://codeforces.com/problemset/problem/1133/F2) | 1900 | Construct a spanning tree with an exact prescribed degree at a specified vertex; adjacent constrained spanning-tree technique. |

---

## 18. Bottleneck Spanning Tree & Edge Replacement

**7 problems**

**1800–2100**

| **#** | **Problem** | **Rating** | **Concepts to learn** |
|---|---|---:|---|
| 1 | [1081D — Maximum Distance](https://codeforces.com/problemset/problem/1081/D) | 1800 | Minimize the maximum edge weight along paths connecting special vertices; apply the MST bottleneck property. |
| 2 | [1927F — Microcycle](https://codeforces.com/problemset/problem/1927/F) | 1900 | Use Kruskal and the spanning forest path to recover a cycle containing a globally minimum-weight edge. |
| 3 | [2117G — Omg Graph](https://codeforces.com/problemset/problem/2117/G) | 1900 | Minimize the sum of minimum and maximum edge weights on a path; adjacent edge-range and threshold-connectivity technique. |
| 4 | [1624G — MinOr Tree](https://codeforces.com/problemset/problem/1624/G) | 1900 | Construct a spanning tree minimizing the bitwise OR of selected edge weights through connectivity checks; adjacent bitwise bottleneck objective, not conventional sum-weight MST. |
| 5 | [1857G — Counting Graphs](https://codeforces.com/problemset/problem/1857/G) | 2000 | Count weighted graphs for which a given tree is the unique MST using the path maximum-edge condition. |
| 6 | [1108F — MST Unification](https://codeforces.com/problemset/problem/1108/F) | 2100 | Analyze equal-weight edges and cycles to determine the minimum changes required to make the MST unique. |
| 7 | [609E — Minimum Spanning Tree for Each Edge](https://codeforces.com/problemset/problem/609/E) | 2100 | Force each edge into an MST and replace the maximum-weight edge on the resulting cycle using path maximum queries. |

---

## 19. Kruskal Reconstruction Tree (Reachability Tree)

**3 problems**

**1800–2000**

| **#** | **Problem** | **Rating** | **Concepts to learn** |
|---|---|---:|---|
| 1 | [1213G — Path Queries](https://codeforces.com/problemset/problem/1213/G) | 1800 | Answer component-pair queries under a maximum path-edge threshold; directly models the merge history of Kruskal's algorithm. |
| 2 | [1805D — A Wide, Wide Graph](https://codeforces.com/problemset/problem/1805/D) | 1800 | Count connected components as a distance threshold changes; adjacent tree-threshold connectivity problem. |
| 3 | [1851G — Vlad and the Mountains](https://codeforces.com/problemset/problem/1851/G) | 2000 | Answer reachability queries using vertex-height activation and offline DSU connectivity; adjacent threshold-reachability application. |


---

## 20. Borůvka’s Algorithm & Manhattan / XOR MST

**3 problems**

**1900–2000**

| **#** | **Problem** | **Rating** | **Concepts to learn** |
|---|---|---:|---|
| 1 | [959E — Mahmoud and Ehab and the xor-MST](https://codeforces.com/problemset/problem/959/E) | 1900 | Calculate the MST of a complete graph whose edge weights are XOR values; exploit the structure of integer vertex labels. |
| 2 | [1242B — 0-1 MST](https://codeforces.com/problemset/problem/1242/B) | 1900 | Find the MST of an implicit complete graph with binary edge weights using complement-connectivity reasoning and DSU. |
| 3 | [1513D — GCD and MST](https://codeforces.com/problemset/problem/1513/D) | 2000 | Construct the MST of an implicit graph whose edge existence and weights depend on range GCD and minimum values. |


---

## How to Approach Each Problem

Use the same solving discipline throughout the sheet:

| **Step** | **Your task** |
|---|---|
| 1 | Attempt independently for 25–40 minutes. |
| 2 | Write down a brute-force approach and its complexity. |
| 3 | Identify the graph structure, edge-weight properties, and required spanning-tree objective. |
| 4 | Determine whether Kruskal, Prim, DSU, binary lifting, or an implicit-graph technique is appropriate. |
| 5 | Identify the relevant MST property, such as the cut property, cycle property, or bottleneck property. |
| 6 | Prove why the chosen greedy edge selection or connectivity transformation is correct. |
| 7 | Implement in C++ and analyze time and space complexity. |
| 8 | Record the reusable pattern in the relevant `Techniques/` file. |
| 9 | Re-solve after 2–3 days without looking at your previous code. |

---



