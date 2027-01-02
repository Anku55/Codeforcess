# **05-Graphs-and-Trees/Tree-Algorithms**


---

## **1. Tree Diameter, Centers & Basic DFS Properties**

**8 problems**

**1300–2000**

| **#** | **Problem** | **Rating** | **Concepts to learn** |
|---|---|---:|---|
| 1 | [1843D — Apple Tree](https://codeforces.com/problemset/problem/1843/D) | 1300 | Calculate the number of leaves in every rooted subtree using a DFS traversal and subtree aggregation. |
| 2 | [982C — Cut 'em all!](https://codeforces.com/problemset/problem/982/C) | 1500 | Use subtree sizes and parity to determine which edges can be removed to create even-sized components. |
| 3 | [763A — Timofey and a tree](https://codeforces.com/problemset/problem/763/A) | 1600 | Use rooted-tree properties to find a vertex that satisfies the required color condition for all adjacent components. |
| 4 | [1406C — Link Cut Centroids](https://codeforces.com/problemset/problem/1406/C) | 1700 | Find the centroid or centroids of a tree and construct an edge replacement that produces a unique centroid. |
| 5 | [1881F — Minimum Maximum Distance](https://codeforces.com/problemset/problem/1881/F) | 1700 | Find the tree vertex minimizing the maximum distance to a given set of marked vertices using diameter and DFS properties. |
| 6 | [1338B — Edge Weight Assignment](https://codeforces.com/problemset/problem/1338/B) | 1800 | Analyze leaf-to-leaf path lengths and their parity to determine the minimum and maximum possible distinct edge weights. |
| 7 | [1833G — Ksyusha and Chinchilla](https://codeforces.com/problemset/problem/1833/G) | 1800 | Use DFS and subtree sizes modulo three to identify edges that can be removed to obtain valid components. |
| 8 | [1294F — Three Paths on a Tree](https://codeforces.com/problemset/problem/1294/F) | 2000 | Find diameter endpoints and exploit their distance properties to construct three paths with maximum total length. |

**What you should get from this section:** Become comfortable with tree traversal, subtree properties, leaf counting, tree diameter, centroid identification, and structural properties of paths in trees.

---

## **2. Lowest Common Ancestor (LCA) & Binary Lifting**

**8 problems**

**1700–2200 + 1 additional challenge**

| **#** | **Problem** | **Rating** | **Concepts to learn** |
|---|---|---:|---|
| 1 | [1328E — Tree Queries](https://codeforces.com/problemset/problem/1328/E) | 1700 | Use ancestor relationships and root-to-node path properties to determine whether queried vertices can lie on a common path. |
| 2 | [1714G — Path Prefixes](https://codeforces.com/problemset/problem/1714/G) | 1700 | Maintain prefix sums along root-to-node paths and use ancestor searching to find the deepest valid prefix. |
| 3 | [832D — Misha, Grisha and Underground](https://codeforces.com/problemset/problem/832/D) | 1900 | Calculate distances using LCA and evaluate different arrangements of three vertices to maximize their common path contribution. |
| 4 | [1304E — 1-Trees and Queries](https://codeforces.com/problemset/problem/1304/E) | 2000 | Calculate tree distances using LCA and determine whether an additional edge can make a requested walk length possible. |
| 5 | [1702G2 — Passable Paths (hard version)](https://codeforces.com/problemset/problem/1702/G2) | 2000 | Use LCA and tree-path distance properties to determine whether all selected vertices belong to one simple path. |
| 6 | [519E — A and B and Lecture Rooms](https://codeforces.com/problemset/problem/519/E) | 2100 | Use LCA, distances, and subtree sizes to count vertices equidistant from two given vertices. |
| 7 | [1535E — Gold Transfer](https://codeforces.com/problemset/problem/1535/E) | 2200 | Use binary lifting to move through ancestors and greedily locate the nearest available resource satisfying a purchase query. |
| 8 | [613D — Kingdom and its Cities](https://codeforces.com/problemset/problem/613/D) | **2800 — Above target** | Construct a virtual tree using LCAs and perform DP on the compressed tree to solve the separation problem. |

**What you should get from this section:** Master binary lifting, ancestor queries, LCA, distance calculations, path membership, virtual tree construction, and the use of LCA in compressed-tree algorithms.

---

## **3. Tree Dynamic Programming (Subtree DP)**

**8 problems**

**1500–2000**

| **#** | **Problem** | **Rating** | **Concepts to learn** |
|---|---|---:|---|
| 1 | [1997D — Maximize the Root](https://codeforces.com/problemset/problem/1997/D) | 1500 | Use bottom-up tree DP to determine how much each subtree can contribute toward increasing the root value. |
| 2 | [1689C — Infected Tree](https://codeforces.com/problemset/problem/1689/C) | 1600 | Calculate the maximum number of surviving vertices using recursive states derived from each vertex's children. |
| 3 | [1740E — Hanging Hearts](https://codeforces.com/problemset/problem/1740/E) | 1800 | Combine child-subtree states to maximize the value obtained from the rooted tree structure. |
| 4 | [1388C — Uncle Bogdan and Country Happiness](https://codeforces.com/problemset/problem/1388/C) | 1800 | Aggregate population and happiness information from child subtrees to validate whether a configuration is possible. |
| 5 | [1856E1 — PermuTree (easy version)](https://codeforces.com/problemset/problem/1856/E1) | 1800 | Use subtree sizes and knapsack-style partition DP to maximize the contribution produced by each vertex. |
| 6 | [533B — Work Group](https://codeforces.com/problemset/problem/533/B) | 2000 | Maintain subtree DP states for selecting employees under the required parity constraints. |
| 7 | [855C — Helga Hufflepuff's Cup](https://codeforces.com/problemset/problem/855/C) | 2000 | Combine vertex-color states and subtree counts to calculate the number of valid tree colorings. |
| 8 | [1988D — The Omnipotent Monster Killer](https://codeforces.com/problemset/problem/1988/D) | 2000 | Apply multi-state tree DP to assign different rounds to adjacent vertices while minimizing the total cost. |

**What you should get from this section:** Learn how to define DP states on rooted trees, combine child contributions, handle subtree optimization, use knapsack-style transitions, and develop multi-state tree DP solutions.

---

## **4. Rerooting DP (All-Roots Tree DP)**

**8 problems**

**1700–2100 + 3 additional challenges**

| **#** | **Problem** | **Rating** | **Concepts to learn** |
|---|---|---:|---|
| 1 | [219D — Choosing Capital for Treeland](https://codeforces.com/problemset/problem/219/D) | 1700 | Calculate the reversal cost for one root and reroot across edges to obtain the answer for every possible capital. |
| 2 | [1324F — Maximum White Subtree](https://codeforces.com/problemset/problem/1324/F) | 1800 | Combine downward and upward contributions to calculate the maximum connected-subtree sum containing every vertex. |
| 3 | [1092F — Tree with Maximum Cost](https://codeforces.com/problemset/problem/1092/F) | 1900 | Calculate the weighted distance sum for one root, then update the answer when moving the root across an edge. |
| 4 | [852E — Casinos and travel](https://codeforces.com/problemset/problem/852/E) | 2100 | Use directional tree DP to calculate the number of valid configurations for each possible starting vertex. |
| 5 | [1187E — Tree Painting](https://codeforces.com/problemset/problem/1187/E) | 2100 | Derive the score for one initial root and reroot using subtree-size contributions to evaluate every possible starting vertex. |
| 6 | [543D — Road Improvement](https://codeforces.com/problemset/problem/543/D) | **2300 — Above target** | Use rerooting and directional DP states to calculate valid configurations for every possible capital. |
| 7 | [960E — Alternating Tree](https://codeforces.com/problemset/problem/960/E) | **2300 — Above target** | Calculate contributions of alternating-weight paths through subtree and outside-subtree DP aggregation. |
| 8 | [708C — Centroids](https://codeforces.com/problemset/problem/708/C) | **2300 — Above target** | Maintain subtree and complementary-component information to determine whether every vertex can be made a centroid. |

**What you should get from this section:** Understand how to calculate an answer for one root and efficiently transfer the required information across edges. Learn downward and upward DP states, contribution removal, prefix/suffix aggregation, and rerooting transitions.

---

## **5. Euler Tour Flattening (Subtree & Path Queries)**

**8 problems**

**1600–2100 + 1 additional challenge**

| **#** | **Problem** | **Rating** | **Concepts to learn** |
|---|---|---:|---|
| 1 | [1006E — Military Problem](https://codeforces.com/problemset/problem/1006/E) | 1600 | Flatten the tree using DFS preorder so that every subtree becomes a contiguous interval and answer k-th vertex queries. |
| 2 | [383C — Propagating tree](https://codeforces.com/problemset/problem/383/C) | 1900 | Convert alternating-depth subtree updates into Euler interval updates and answer point queries using a Fenwick tree. |
| 3 | [1076E — Vasya and a Tree](https://codeforces.com/problemset/problem/1076/E) | 1900 | Apply depth-limited additions to descendants using subtree intervals and depth-aware accumulation during DFS. |
| 4 | [1899G — Unusual Entertainment](https://codeforces.com/problemset/problem/1899/G) | 1900 | Use DFS ordering and Euler interval properties to answer offline queries about vertices satisfying ancestor relationships. |
| 5 | [208E — Blood Cousins](https://codeforces.com/problemset/problem/208/E) | 2100 | Combine binary lifting with Euler-tour subtree intervals to count descendants at a specified depth. |
| 6 | [877E — Danil and a Part-time Job](https://codeforces.com/problemset/problem/877/E) | 2000 | Represent subtree flips and sum queries as contiguous Euler intervals managed by a lazy segment tree. |
| 7 | [620E — New Year Tree](https://codeforces.com/problemset/problem/620/E) | 2100 | Represent subtree color assignments and distinct-color queries using Euler intervals and bitmask segment-tree nodes. |
| 8 | [916E — Jamie and Tree](https://codeforces.com/problemset/problem/916/E) | **2400 — Above target** | Translate changing-root subtree queries into one or two Euler-tour intervals using ancestor relationships. |

**What you should get from this section:** Master DFS entry and exit times, preorder flattening, subtree-to-interval transformations, Fenwick trees, segment trees, depth-aware updates, and offline subtree queries.

---

## **6. Small-to-Large Merging on Trees (DSU on Tree / Sack)**

**8 problems**

**2000–2200 + 6 additional challenges**

| **#** | **Problem** | **Rating** | **Concepts to learn** |
|---|---|---:|---|
| 1 | [1101D — GCD Counting](https://codeforces.com/problemset/problem/1101/D) | 2000 | Merge compressed GCD states from child subtrees to determine the longest path whose vertex values have GCD greater than one. |
| 2 | [570D — Tree Requests](https://codeforces.com/problemset/problem/570/D) | 2200 | Maintain depth-specific character parity information inside subtrees to answer palindrome-permutation queries. |
| 3 | [600E — Lomsat gelral](https://codeforces.com/problemset/problem/600/E) | **2300 — Above target** | Apply classic sack merging by retaining the heaviest child's color-frequency structure and merging smaller subtrees. |
| 4 | [1009F — Dominant Indices](https://codeforces.com/problemset/problem/1009/F) | **2300 — Above target** | Merge depth-frequency information small-to-large to find the most frequent depth in every subtree. |
| 5 | [375D — Tree and Queries](https://codeforces.com/problemset/problem/375/D) | **2400 — Above target** | Maintain subtree color frequencies using DSU on tree and answer queries about colors appearing at least a given frequency. |
| 6 | [246E — Blood Cousins Return](https://codeforces.com/problemset/problem/246/E) | **2400 — Above target** | Merge name-frequency structures by depth to answer distinct-name queries inside rooted subtrees. |
| 7 | [990G — GCD Counting](https://codeforces.com/problemset/problem/990/G) | **2400 — Above target** | Merge compressed GCD-counting states to count vertex pairs grouped by the GCD of their connecting paths. |
| 8 | [741D — Arpa's letter-marked tree and Mehrdad's Dokhtar-kosh paths](https://codeforces.com/problemset/problem/741/D) | **2900 — Above target** | Use DSU on tree with XOR parity masks to count paths whose vertex-label multiset can form a palindrome. |

**What you should get from this section:** Understand small-to-large merging, sack technique, subtree frequency aggregation, depth-based frequency structures, compressed states, and how DSU on Tree reduces repeated subtree processing.

---

## **7. Heavy-Light Decomposition (HLD)**

**8 problems**

**1900–2200 + 4 additional challenges**

| **#** | **Problem** | **Rating** | **Concepts to learn** |
|---|---|---:|---|
| 1 | [191C — Fools and Roads](https://codeforces.com/problemset/problem/191/C) | 1900 | Decompose queried paths into heavy-chain intervals, apply path-frequency updates, and retrieve the final usage count for every edge. |
| 2 | [343D — Water Tree](https://codeforces.com/problemset/problem/343/D) | 2100 | Combine subtree operations with root-to-vertex path operations, using HLD chains for the path updates. |
| 3 | [1296F — Berland Beauty](https://codeforces.com/problemset/problem/1296/F) | 2100 | Translate minimum-edge constraints on arbitrary paths into HLD chain intervals and segment-tree range operations. |
| 4 | [587C — Duff in the Army](https://codeforces.com/problemset/problem/587/C) | 2200 | Decompose arbitrary paths into heavy chains and maintain mergeable top-k vertex information in segment trees. |
| 5 | [1254D — Tree Queries](https://codeforces.com/problemset/problem/1254/D) | **2700 — Above target** | Combine tree decomposition with segment-tree information to handle updates and queries involving changing rooted-tree relationships. |
| 6 | [226E — Noble Knight's Path](https://codeforces.com/problemset/problem/226/E) | **2900 — Above target** | Apply advanced path decomposition and segment-tree techniques to process queries involving available vertices along tree paths. |
| 7 | [1017G — The Tree](https://codeforces.com/problemset/problem/1017/G) | **3200 — Above target** | Maintain dynamic tree states and answer vertex/path-related queries using heavy-path decomposition and segment-tree information. |
| 8 | [1172E — Nauuo and ODT](https://codeforces.com/problemset/problem/1172/E) | **3300 — Above target** | Use advanced path decomposition and data structures to maintain the total distinct-color contribution across tree paths under recoloring. |

**What you should get from this section:** Master heavy and light edge selection, heavy-chain decomposition, position assignment, path splitting, LCA through HLD, and integration with segment trees. Some problems also admit alternative solutions using LCA differences or Euler-tour techniques; they are included as HLD implementation exercises, not because HLD is always the only or simplest accepted approach.

---

## **8. Centroid Decomposition**

**8 problems**

**1800–2100 + 5 additional challenges**

| **#** | **Problem** | **Rating** | **Concepts to learn** |
|---|---|---:|---|
| 1 | [161D — Distance in Tree](https://codeforces.com/problemset/problem/161/D) | 1800 | Use centroid decomposition and depth-frequency counting to count pairs of vertices at exactly distance K. |
| 2 | [321C — Ciel the Commander](https://codeforces.com/problemset/problem/321/C) | 2100 | Recursively select centroids and assign labels according to the depth of each vertex in the centroid tree. |
| 3 | [766E — Mahmoud and a xor trip](https://codeforces.com/problemset/problem/766/E) | 2100 | Count XOR contributions of vertex pairs whose paths pass through each selected centroid. |
| 4 | [342E — Xenia and Tree](https://codeforces.com/problemset/problem/342/E) | **2400 — Above target** | Maintain the nearest marked vertex by checking centroid ancestors and minimizing the sum of centroid distances. |
| 5 | [914E — Palindromes in a Tree](https://codeforces.com/problemset/problem/914/E) | **2400 — Above target** | Combine centroid decomposition with XOR parity masks to count palindromic paths passing through every vertex. |
| 6 | [293E — Close Vertices](https://codeforces.com/problemset/problem/293/E) | **2700 — Above target** | Count pairs satisfying path-length and path-weight constraints by processing contributions across centroid components. |
| 7 | [716E — Digit Tree](https://codeforces.com/problemset/problem/716/E) | **2700 — Above target** | Use centroid decomposition and modular arithmetic to count ordered tree paths whose concatenated edge digits form divisible numbers. |
| 8 | [150E — Freezing with Style](https://codeforces.com/problemset/problem/150/E) | **3000 — Above target** | Combine binary search with centroid decomposition to find a path within a specified length interval whose edge-weight median is maximized. |

**What you should get from this section:** Understand centroid selection, decomposition into components, centroid-tree construction, distance aggregation, pair counting, path contribution processing, and the use of centroid ancestors for dynamic queries.

---

## **How to Approach Each Problem**

Use the same solving discipline throughout the sheet:

| **Step** | **Your task** |
|---|---|
| 1 | Attempt independently for 25–40 minutes. |
| 2 | Write down a brute-force approach and its complexity. |
| 3 | Identify the underlying tree property or query structure. |
| 4 | Determine whether DFS, LCA, subtree DP, rerooting, Euler flattening, DSU on Tree, HLD, or centroid decomposition is appropriate. |
| 5 | Define the required invariant, DP state, or decomposition rule precisely. |
| 6 | Prove why the selected tree transformation or recurrence is correct. |
| 7 | Implement in C++ and analyze time and space complexity. |
| 8 | Record the reusable pattern in the relevant `Techniques/` file. |
| 9 | Re-solve after 2–3 days without looking at your previous code. |

---

