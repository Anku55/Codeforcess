# Codeforces Practice Sheet — 05. Graphs and Trees / Advanced Graph

**1800–2800 rating**

---

## 21. Bridges, Articulation Points & Bridge Tree

**6 problems**

**1900–2800**

| **#** | **Problem ID & Name** | **Rating** | **Key Idea & Sub-Topic Fit** |
|---:|---|---:|---|
| 1 | [1986F — Non-academic Problem](https://codeforces.com/problemset/problem/1986/F) | 1900 | Identify bridges and determine how removing one bridge changes the number and sizes of connected components. |
| 2 | [118E — Bertown Roads](https://codeforces.com/problemset/problem/118/E) | 2000 | Use low-link bridge detection to determine whether an undirected connected graph can be oriented to become strongly connected. |
| 3 | [1000E — We Need More Bosses](https://codeforces.com/problemset/problem/1000/E) | 2100 | Compress 2-edge-connected components into a bridge tree and find its diameter. |
| 4 | [652E — Pursuit For Artifacts](https://codeforces.com/problemset/problem/652/E) | 2300 | Contract bridge-connected components and reason about paths in the resulting bridge tree to answer artifact-reachability queries. |
| 5 | [732F — Tourist Reform](https://codeforces.com/problemset/problem/732/F) | 2300 | Decompose the graph into 2-edge-connected components and orient the graph to maximize the minimum reachability. |
| 6 | [555E — Case of Computer Network](https://codeforces.com/problemset/problem/555/E) | 2800 | Build the bridge tree and determine whether all required directed path constraints can be satisfied by orienting its components. |

**What you should get from this section:** Master Tarjan's low-link algorithm, bridge detection, 2-edge-connected components, bridge-tree construction, and graph orientation. Pay particular attention to the distinction between bridges and articulation points.

---

## 22. Block-Cut Tree (Biconnected Components)

**1 verified problem**

**2300**

| **#** | **Problem ID & Name** | **Rating** | **Key Idea & Sub-Topic Fit** |
|---:|---|---:|---|
| 1 | [1045C — Hyperspace Highways](https://codeforces.com/problemset/problem/1045/C) | 2300 | Build vertex-biconnected components using Tarjan's algorithm, construct the Block-Cut Tree, and answer distance queries using LCA. |


---

## 23. Strongly Connected Components (SCC) & Condensation Graph

**6 problems**

**1900–2200**

| **#** | **Problem ID & Name** | **Rating** | **Key Idea & Sub-Topic Fit** |
|---:|---|---:|---|
| 1 | [427C — Checkposts](https://codeforces.com/problemset/problem/427/C) | 1900 | Decompose the directed graph into SCCs and independently calculate the minimum installation cost and number of choices in each component. |
| 2 | [999E — Reachability from the Capital](https://codeforces.com/problemset/problem/999/E) | 2000 | Compress SCCs into a condensation DAG and count the source components that must become reachable from the capital. |
| 3 | [894E — Ralph and Mushrooms](https://codeforces.com/problemset/problem/894/E) | 2100 | Compress directed cycles into SCCs, calculate the optimal collectible value inside each component, and perform DP on the condensation DAG. |
| 4 | [1547G — How Many Paths?](https://codeforces.com/problemset/problem/1547/G) | 2100 | Identify cyclic SCCs to detect infinitely many paths and process the remaining reachable DAG structure to classify path counts. |
| 5 | [1900E — Transitive Graph](https://codeforces.com/problemset/problem/1900/E) | 2100 | Use SCC condensation to reduce the transitive directed graph to a DAG and optimize the required path selection. |
| 6 | [1137C — Museums Tour](https://codeforces.com/problemset/problem/1137/C) | 2200 | Condense strongly connected components and combine cyclic movement with DP over the resulting component structure. |

**What you should get from this section:** Become proficient with Kosaraju's and Tarjan's algorithms, SCC condensation, source and sink components, cyclic-component reasoning, and DP on a DAG.

---

## 24. 2-SAT (Boolean Satisfiability)

**6 problems**

**1900–2200**

| **#** | **Problem ID & Name** | **Rating** | **Key Idea & Sub-Topic Fit** |
|---:|---|---:|---|
| 1 | [780D — Innokenty and a Football League](https://codeforces.com/problemset/problem/780/D) | 1900 | Represent the two possible short-name choices for every team as Boolean variables and use implication constraints to prevent conflicting assignments. |
| 2 | [468B — Two Sets](https://codeforces.com/problemset/problem/468/B) | 2000 | Form Boolean assignment constraints for membership in two sets and solve the resulting implication structure using 2-SAT. |
| 3 | [776D — The Door Problem](https://codeforces.com/problemset/problem/776/D) | 2000 | Model switch states as Boolean variables and encode each door's required state as implications between its controlling switches. |
| 4 | [875C — National Property](https://codeforces.com/problemset/problem/875/C) | 2100 | Translate adjacent lexicographical ordering constraints into Boolean implications describing whether each letter is uppercase or lowercase. |
| 5 | [1971H — ±1](https://codeforces.com/problemset/problem/1971/H) | 2100 | Convert the conditions on signed variables into 2-SAT clauses and check satisfiability through SCC decomposition. |
| 6 | [1635E — Cars](https://codeforces.com/problemset/problem/1635/E) | 2200 | Model orientation and relative-position choices as Boolean constraints and derive a consistent assignment through an implication graph. |

---

## 25. Eulerian Paths & Circuits (Hierholzer’s Algorithm)

**6 problems**

**1800–2600**

| **#** | **Problem ID & Name** | **Rating** | **Key Idea & Sub-Topic Fit** |
|---:|---|---:|---|
| 1 | [1334D — Minimum Euler Cycle](https://codeforces.com/problemset/problem/1334/D) | 1800 | Work with an Eulerian cycle in a complete directed graph and exploit its structured construction to output a requested segment. |
| 2 | [267B — Dominoes](https://codeforces.com/problemset/problem/267/B) | 2000 | Model domino numbers as vertices and individual dominoes as undirected edges; find an Eulerian trail that uses every tile exactly once. |
| 3 | [723E — One-Way Reform](https://codeforces.com/problemset/problem/723/E) | 2200 | Add auxiliary connections to handle odd degrees and orient Eulerian tours so that as many vertices as possible have equal indegree and outdegree. |
| 4 | [1634E — Fair Share](https://codeforces.com/problemset/problem/1634/E) | 2400 | Construct an auxiliary multigraph and use an Eulerian circuit to distribute occurrences into two equal multisets while satisfying per-array balance. |
| 5 | [508D — Tanya and Password](https://codeforces.com/problemset/problem/508/D) | 2500 | Construct a directed de Bruijn-style graph from overlapping three-character strings and recover the original password using an Eulerian trail. |
| 6 | [527E — Data Center Drama](https://codeforces.com/problemset/problem/527/E) | 2600 | Pair incident edges and orient cables consistently by making connected components Eulerian and traversing their circuits. |

---

## 26. Bipartite Matching & König’s Theorem

**6 problems**

**1900–2800**

| **#** | **Problem ID & Name** | **Rating** | **Key Idea & Sub-Topic Fit** |
|---:|---|---:|---|
| 1 | [1423B — Valuable Paper](https://codeforces.com/problemset/problem/1423/B) | 1900 | Combine binary search with maximum bipartite matching to find the minimum feasible edge-weight threshold for a perfect assignment. |
| 2 | [498C — Array and Operations](https://codeforces.com/problemset/problem/498/C) | 2100 | Split prime-factor occurrences into two sides and use bipartite maximum matching to maximize valid pairings. |
| 3 | [510E — Fox And Dinner](https://codeforces.com/problemset/problem/510/E) | 2300 | Build a bipartite graph from odd and even integers and use maximum matching / flow to construct disjoint cycles with prime-sum neighbors. |
| 4 | [1139E — Maximize Mex](https://codeforces.com/problemset/problem/1139/E) | 2400 | Maintain maximum bipartite matching as candidates are removed and determine which distinct values can be assigned. |
| 5 | [387D — George and Interesting Graph](https://codeforces.com/problemset/problem/387/D) | 2700 | Use bipartite matching between required indegree and outdegree slots to minimize graph modifications around a chosen center. |
| 6 | [1404E — Bricks](https://codeforces.com/problemset/problem/1404/E) | 2800 | Convert the grid optimization into a bipartite graph problem and apply maximum matching / minimum vertex cover through König's theorem. |

---

## 27. Max-Flow & Min-Cut (Dinic’s Algorithm)

**6 problems**

**2100–2400**

| **#** | **Problem ID & Name** | **Rating** | **Key Idea & Sub-Topic Fit** |
|---:|---|---:|---|
| 1 | [546E — Soldier and Traveling](https://codeforces.com/problemset/problem/546/E) | 2100 | Construct a flow network representing soldier supplies, city demands, and allowed movements to test whether the required distribution is feasible. |
| 2 | [653D — Delivery Bears](https://codeforces.com/problemset/problem/653/D) | 2200 | Binary-search the amount each bear can transport and use maximum flow to test whether all bears can complete their deliveries. |
| 3 | [311E — Biologist](https://codeforces.com/problemset/problem/311/E) | 2300 | Model the reward and penalty decisions as a maximum-weight closure / minimum-cut network. |
| 4 | [362E — Petya and Pipes](https://codeforces.com/problemset/problem/362/E) | 2300 | Optimize the maximum flow between source and sink under a limited total edge-capacity increase budget. |
| 5 | [1082G — Petya and Graph](https://codeforces.com/problemset/problem/1082/G) | 2400 | Transform maximum-weight subgraph selection into a maximum-closure problem solved through minimum cut. |
| 6 | [808F — Card Game](https://codeforces.com/problemset/problem/808/F) | 2400 | Combine binary search and a flow/min-cut feasibility construction to select a sufficiently powerful set while respecting incompatible card pairs. |


---

## 28. Dynamic Connectivity (Offline D&C on Time)

**3 problems**

**2400–2600**

| **#** | **Problem ID & Name** | **Rating** | **Key Idea & Sub-Topic Fit** |
|---:|---|---:|---|
| 1 | [1444C — Team-Building](https://codeforces.com/problemset/problem/1444/C) | 2400 | Apply DSU with rollback while testing combinations of color classes for bipartiteness; an adjacent rollback-connectivity application rather than the standard time-segment-tree template. |
| 2 | [1140F — Extending Set of Points](https://codeforces.com/problemset/problem/1140/F) | 2600 | Model points as edges in a bipartite graph and process active time intervals offline with a segment tree over time and rollback DSU. |
| 3 | [813F — Bipartite Checking](https://codeforces.com/problemset/problem/813/F) | 2600 | Answer dynamic edge-addition and edge-deletion bipartiteness queries using a segment tree over time and a rollback parity DSU. |

**What you should get from this section:** Understand edge-active intervals, segment trees over time, rollback DSU, parity DSU, snapshot and restore operations, and offline divide-and-conquer for graph updates.

---

## How to Approach Each Problem

Use the same solving discipline throughout the sheet:

| **Step** | **Your task** |
|---|---|
| 1 | Attempt independently for 35–50 minutes before reading the editorial. |
| 2 | Write down the brute-force approach and identify why it fails under the constraints. |
| 3 | Identify the structural property: low-link values, SCCs, Boolean implications, Eulerian degree conditions, matching, cuts, or time intervals. |
| 4 | Determine the required graph transformation: bridge tree, Block-Cut Tree, condensation DAG, implication graph, bipartite graph, flow network, or time segment tree. |
| 5 | State the invariant precisely and prove why the transformation preserves the original problem's constraints. |
| 6 | Prove the correctness of the core algorithm, especially component compression, matching augmentation, residual-flow updates, or DSU rollback. |
| 7 | Implement in C++ and analyze time and space complexity. |
| 8 | Test disconnected graphs, parallel edges where permitted, self-loops, isolated vertices, repeated operations, and boundary cases. |
| 9 | Record the reusable pattern in the relevant `Techniques/` file. |
| 10 | Re-solve after 2–3 days without looking at your previous implementation. |

---
