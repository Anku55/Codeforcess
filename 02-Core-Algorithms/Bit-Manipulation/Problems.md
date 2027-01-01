# **Codeforces Practice Sheet — Bit Manipulation**

98 unique problems

1000–2000 rating

Codeforces

## **1. Binary representation, bit properties and fundamentals**

10 problems

1000–1600

| **#** | **Problem** | **Rating** | **Concepts to learn** |
| ----- | --------- | ---------- | -------------------- |
| 1 | [579A — Raising Bacteria](https://codeforces.com/problemset/problem/579/A) | 1000 | Binary representation, set-bit count and repeated doubling |
| 2 | [1567B — MEXor Mixup](https://codeforces.com/problemset/problem/1567/B) | 1000 | Prefix XOR pattern, XOR parity and case analysis |
| 3 | [1632B — Roof Construction](https://codeforces.com/problemset/problem/1632/B) | 1000 | Bitwise AND/OR structure, constructive ordering |
| 4 | [1594B — Special Numbers](https://codeforces.com/problemset/problem/1594/B) | 1100 | Binary decomposition of an integer and positional powers |
| 5 | [1840B — Binary Cafe](https://codeforces.com/problemset/problem/1840/B) | 1100 | Number of representable choices, powers of two and bit length |
| 6 | [1842B — Tenzing and Books](https://codeforces.com/problemset/problem/1842/B) | 1100 | Bitwise OR accumulation and stopping conditions |
| 7 | [2072C — Creating Keys for StORages Has Become My Main Skill](https://codeforces.com/problemset/problem/2072/C) | 1200 | Construct an array with a target bitwise AND |
| 8 | [2094E — Boneca Ambalabu](https://codeforces.com/problemset/problem/2094/E) | 1200 | Bit contribution counting, XOR over pairs and per-bit reasoning |
| 9 | [1634B — Fortune Telling](https://codeforces.com/problemset/problem/1634/B) | 1400 | XOR parity invariant and distinguishing reachable states |
| 10 | [1567C — Carrying Conundrum](https://codeforces.com/problemset/problem/1567/C) | 1600 | Binary digit positions, carry independence and combinatorics |

**What you should get from this section:** Learn to reason about each bit independently, identify invariants under XOR/AND/OR, and recognize when a numeric or combinatorial problem can be represented as a bitmask.

## **2. XOR identities, prefix XOR and subarray XOR**

12 problems

1100–1900

| **#** | **Problem** | **Rating** | **Concepts to learn** |
| ----- | --------- | ---------- | -------------------- |
| 11 | [1944B — Equal XOR](https://codeforces.com/problemset/problem/1944/B) | 1100 | XOR cancellation, equal-XOR partitioning and constructive reasoning |
| 12 | [2162C — Beautiful XOR](https://codeforces.com/problemset/problem/2162/C) | 1100 | Constructive XOR operations and bitwise difference |
| 13 | [2039C1 — Shohag Loves XOR (Easy Version)](https://codeforces.com/problemset/problem/2039/C1) | 1200 | XOR conditions, bounded enumeration and number properties |
| 14 | [2160C — Reverse XOR](https://codeforces.com/problemset/problem/2160/C) | 1300 | Recover values from XOR relationships and bit constraints |
| 15 | [2189C1 — XOR Convenience (Easy Version)](https://codeforces.com/problemset/problem/2189/C1) | 1300 | XOR structure, greedy construction and parity |
| 16 | [1847C — Vampiric Powers, anyone?](https://codeforces.com/problemset/problem/1847/C) | 1400 | Prefix XOR states, maximum subarray XOR and state reuse |
| 17 | [1918C — XOR-distance](https://codeforces.com/problemset/problem/1918/C) | 1400 | Choose bits greedily to optimize an XOR-based distance |
| 18 | [2189C2 — XOR Convenience (Hard Version)](https://codeforces.com/problemset/problem/2189/C2) | 1800 | Generalize XOR construction with stronger constraints |
| 19 | [2039C2 — Shohag Loves XOR (Hard Version)](https://codeforces.com/problemset/problem/2039/C2) | 1800 | XOR, brute-force bounds and number-theoretic observations |
| 20 | [1879D — Sum of XOR Functions](https://codeforces.com/problemset/problem/1879/D) | 1700 | Count subarray XOR contributions independently per bit |
| 21 | [1957D — A BIT of an Inequality](https://codeforces.com/problemset/problem/1957/D) | 1900 | XOR prefix/suffix contributions, bit counting and combinatorics |
| 22 | [1895D — XOR Construction](https://codeforces.com/problemset/problem/1895/D) | 1900 | Prefix XOR reconstruction, permutation properties and constructive output |

**What you should get from this section:** Learn to reason about each bit independently, identify invariants under XOR/AND/OR, and recognize when a numeric or combinatorial problem can be represented as a bitmask.

## **3. Bitwise AND, OR, masks and range conditions**

12 problems

1100–1900

| **#** | **Problem** | **Rating** | **Concepts to learn** |
| ----- | --------- | ---------- | -------------------- |
| 23 | [1682B — AND Sorting](https://codeforces.com/problemset/problem/1682/B) | 1100 | Common bitmask across movable positions and sorting feasibility |
| 24 | [1991B — AND Reconstruction](https://codeforces.com/problemset/problem/1991/B) | 1100 | Recover an array from adjacent bitwise AND constraints |
| 25 | [1903B — StORage room](https://codeforces.com/problemset/problem/1903/B) | 1200 | Reconstruct pairwise OR conditions using bitwise constraints |
| 26 | [1870B — Friendly Arrays](https://codeforces.com/problemset/problem/1870/B) | 1200 | Combine array-wide AND/OR/XOR information |
| 27 | [1669H — Maximal AND](https://codeforces.com/problemset/problem/1669/H) | 1300 | Greedily set bits under a limited operation budget |
| 28 | [1514B — AND 0, Sum Big](https://codeforces.com/problemset/problem/1514/B) | 1200 | Independent bit choices and combinatorial counting |
| 29 | [1513B — AND Sequences](https://codeforces.com/problemset/problem/1513/B) | 1400 | Minimum element's common bits, permutations and counting |
| 30 | [1878E — Iva & Pav](https://codeforces.com/problemset/problem/1878/E) | 1400 | Range AND queries, monotonicity and binary search |
| 31 | [1872E — Data Structures Fan](https://codeforces.com/problemset/problem/1872/E) | 1500 | XOR prefix arrays, range toggles and lazy query handling |
| 32 | [1775C — Interesting Sequence](https://codeforces.com/problemset/problem/1775/C) | 1600 | Bitwise AND/OR equations and greedy construction |
| 33 | [1903D1 — Maximum And Queries (easy version)](https://codeforces.com/problemset/problem/1903/D1) | 1700 | Bitwise greedy, operation budget and feasibility |
| 34 | [2211D — AND-array](https://codeforces.com/problemset/problem/2211/D) | 1900 | Bitwise AND constraints, combinatorics and counting |

**What you should get from this section:** Learn to reason about each bit independently, identify invariants under XOR/AND/OR, and recognize when a numeric or combinatorial problem can be represented as a bitmask.

## **4. Greedy bit construction and bitwise transformations**

12 problems

1100–2000

| **#** | **Problem** | **Rating** | **Concepts to learn** |
| ----- | --------- | ---------- | -------------------- |
| 35 | [1957B — A BIT of a Construction](https://codeforces.com/problemset/problem/1957/B) | 1100 | Construct values to maximize a bitwise objective |
| 36 | [1988C — Increasing Sequence with Fixed OR](https://codeforces.com/problemset/problem/1988/C) | 1300 | Construct a sequence while controlling cumulative OR |
| 37 | [2118C — Make It Beautiful](https://codeforces.com/problemset/problem/2118/C) | 1300 | Greedy bit upgrades under a budget |
| 38 | [1790E — Vlad and a Pair of Numbers](https://codeforces.com/problemset/problem/1790/E) | 1400 | Solve sum/XOR equations bit by bit |
| 39 | [2057C — Trip to the Olympiad](https://codeforces.com/problemset/problem/2057/C) | 1500 | Choose numbers in a range to optimize pairwise XOR |
| 40 | [1630A — And Matching](https://codeforces.com/problemset/problem/1630/A) | 1500 | Construct a perfect matching with a prescribed bitwise AND |
| 41 | [2146D1 — Max Sum OR (Easy Version)](https://codeforces.com/problemset/problem/2146/D1) | 1500 | Constructive bitwise OR maximization using interval structure |
| 42 | [2085C — Serval and The Formula](https://codeforces.com/problemset/problem/2085/C) | 1600 | Bitwise equations, constructive operations and greedy choice |
| 43 | [2245C — MEXOR](https://codeforces.com/problemset/problem/2245/C) | 1400 | MEX and XOR interaction, interval structure and construction |
| 44 | [2247D1 — XOR Sorting (Easy Version)](https://codeforces.com/problemset/problem/2247/D1) | 1500 | XOR-based sorting condition and greedy bit constraints |
| 45 | [2146D2 — Max Sum OR (Hard Version)](https://codeforces.com/problemset/problem/2146/D2) | 2000 | Advanced interval construction and maximizing OR contributions |
| 46 | [2247D2 — XOR Sorting (Hard Version)](https://codeforces.com/problemset/problem/2247/D2) | 2000 | Strengthened XOR sorting, greedy invariants and data structures |

**What you should get from this section:** Learn to reason about each bit independently, identify invariants under XOR/AND/OR, and recognize when a numeric or combinatorial problem can be represented as a bitmask.

## **5. Subset masks, set operations and combinatorics**

12 problems

1100–1900

| **#** | **Problem** | **Rating** | **Concepts to learn** |
| ----- | --------- | ---------- | -------------------- |
| 47 | [1882B — Sets and Union](https://codeforces.com/problemset/problem/1882/B) | 1300 | Represent sets as masks, enumerate excluded elements and count unions |
| 48 | [1775B — Gardener and the Array](https://codeforces.com/problemset/problem/1775/B) | 1300 | Bit coverage across multiple sets and frequency of set bits |
| 49 | [1778C — Flexible String](https://codeforces.com/problemset/problem/1778/C) | 1600 | Enumerate selected character masks and count matching substrings |
| 50 | [1926E — Vlad and an Odd Ordering](https://codeforces.com/problemset/problem/1926/E) | 1500 | Recursive power-of-two blocks and bitwise position structure |
| 51 | [2125C — Count Good Numbers](https://codeforces.com/problemset/problem/2125/C) | 1100 | Count numbers through bit properties and combinatorial reasoning |
| 52 | [2268B — What a SauSaGe! It's All Meat](https://codeforces.com/problemset/problem/2268/B) | 1500 | Bitmask states, brute-force combinations and data-structure counting |
| 53 | [1829H — Don't Blame Me](https://codeforces.com/problemset/problem/1829/H) | 1700 | DP over AND masks and counting subsequences |
| 54 | [2279B — Balanced Subsets](https://codeforces.com/problemset/problem/2279/B) | 1700 | Subset masks, combinatorics and DP over selected states |
| 55 | [1912K — Kim's Quest](https://codeforces.com/problemset/problem/1912/K) | 1800 | Combinatorial bitmask states and dynamic programming |
| 56 | [2294D — Drama](https://codeforces.com/problemset/problem/2294/D) | 1800 | Brute-force masks, DFS state exploration and DP |
| 57 | [1950G — Shuffling Songs](https://codeforces.com/problemset/problem/1950/G) | 1900 | Hamiltonian path over a bitmask DP state; strings and graph modeling |
| 58 | [1800F — Dasha and Nightmares](https://codeforces.com/problemset/problem/1800/F) | 1900 | Character parity masks, hashing and meet-in-the-middle |

**What you should get from this section:** Learn to reason about each bit independently, identify invariants under XOR/AND/OR, and recognize when a numeric or combinatorial problem can be represented as a bitmask.

## **6. Bitmask DP, state compression, graphs and trees**

12 problems

1300–2000

| **#** | **Problem** | **Rating** | **Concepts to learn** |
| ----- | --------- | ---------- | -------------------- |
| 59 | [1661B — Getting Zero](https://codeforces.com/problemset/problem/1661/B) | 1300 | Shortest path over modular states, BFS and compact state representation |
| 60 | [1703G — Good Key, Bad Key](https://codeforces.com/problemset/problem/1703/G) | 1600 | DP with a limited number of right shifts and greedy transitions |
| 61 | [1635D — Infinite Set](https://codeforces.com/problemset/problem/1635/D) | 1800 | Bitwise parent relations, DP and counting valid sequences |
| 62 | [1592C — Bakry and Partitioning](https://codeforces.com/problemset/problem/1592/C) | 1700 | Tree XOR, subtree aggregation and partition feasibility |
| 63 | [1582F1 — Korney Korneevich and XOR (easy version)](https://codeforces.com/problemset/problem/1582/F1) | 1800 | DP over reachable XOR values and greedy state compression |
| 64 | [1846G — Rudolf and CodeVid-23](https://codeforces.com/problemset/problem/1846/G) | 1900 | Bitmask state transitions, shortest paths and Dijkstra/BFS modeling |
| 65 | [1882D — Tree XOR](https://codeforces.com/problemset/problem/1882/D) | 1900 | Tree DP, XOR transformations and rerooting-style reasoning |
| 66 | [1777D — Score of a Tree](https://codeforces.com/problemset/problem/1777/D) | 1900 | Tree structure, bitwise depth contributions and combinatorics |
| 67 | [1680E — Moving Chips](https://codeforces.com/problemset/problem/1680/E) | 2000 | Dynamic programming on compact row states and bitmask interpretation |
| 68 | [2037G — Natlan Exploring](https://codeforces.com/problemset/problem/2037/G) | 2000 | Subset-related DP, number theory and data-structure optimization |
| 69 | [2041C — Cube](https://codeforces.com/problemset/problem/2041/C) | 2000 | Bitmask state graph, DFS/DP and counting valid configurations |
| 70 | [2138C2 — Maple and Tree Beauty (Hard Version)](https://codeforces.com/problemset/problem/2138/C2) | 2000 | Tree DP, bitmask/brute-force state compression and optimization |

**What you should get from this section:** Learn to reason about each bit independently, identify invariants under XOR/AND/OR, and recognize when a numeric or combinatorial problem can be represented as a bitmask.

## **7. XOR queries, tries, range structures and sequence patterns**

10 problems

1200–1900

| **#** | **Problem** | **Rating** | **Concepts to learn** |
| ----- | --------- | ---------- | -------------------- |
| 71 | [1731C — Even Subarrays](https://codeforces.com/problemset/problem/1731/C) | 1700 | Prefix XOR, perfect-square targets and frequency counting |
| 72 | [1720D1 — Xor-Subsequence (Easy Version)](https://codeforces.com/problemset/problem/1720/D1) | 1800 | XOR-based subsequence DP and bitwise compatibility |
| 73 | [1851F — Lisa and the Martians](https://codeforces.com/problemset/problem/1851/F) | 1800 | Choose a pair using bitwise AND/XOR structure and greedy bit reasoning |
| 74 | [1747D — Yet Another Problem](https://codeforces.com/problemset/problem/1747/D) | 1900 | Range XOR/sum/parity conditions and data-structure queries |
| 75 | [2036F — XORificator 3000](https://codeforces.com/problemset/problem/2036/F) | 1900 | Prefix XOR over integer ranges and bitwise number theory |
| 76 | [2093G — Shorten the Array](https://codeforces.com/problemset/problem/2093/G) | 1900 | Maximum subarray XOR, binary trie and range constraints |
| 77 | [1760G — SlavicG's Favorite Problem](https://codeforces.com/problemset/problem/1760/G) | 1700 | Tree path XOR, DFS and combining XOR states |
| 78 | [1624G — MinOr Tree](https://codeforces.com/problemset/problem/1624/G) | 1900 | Greedy bit removal, graph connectivity and DSU |
| 79 | [1847B — Hamon Odyssey](https://codeforces.com/problemset/problem/1847/B) | 1000 | AND over segments, greedy partitioning and two-pointer-style accumulation |
| 80 | [2064D — Eating](https://codeforces.com/problemset/problem/2064/D) | 1900 | Prefix XOR, greedy bit consumption and binary lifting/data structures |

**What you should get from this section:** Learn to reason about each bit independently, identify invariants under XOR/AND/OR, and recognize when a numeric or combinatorial problem can be represented as a bitmask.

## **8. Bitwise number theory, arithmetic and advanced identities**

10 problems

1200–2000

| **#** | **Problem** | **Rating** | **Concepts to learn** |
| ----- | --------- | ---------- | -------------------- |
| 81 | [1909B — Make Almost Equal With Mod](https://codeforces.com/problemset/problem/1909/B) | 1200 | Find a power-of-two modulus that separates parity classes |
| 82 | [1864C — Divisor Chain](https://codeforces.com/problemset/problem/1864/C) | 1300 | Factorization, powers of two and constructive reductions |
| 83 | [1875C — Jellyfish and Green Apple](https://codeforces.com/problemset/problem/1875/C) | 1400 | Binary fractions, gcd and modular arithmetic |
| 84 | [1646C — Factorials and Powers of Two](https://codeforces.com/problemset/problem/1646/C) | 1500 | Subset enumeration of factorials and greedy powers of two |
| 85 | [1615B — And It's Non-Zero](https://codeforces.com/problemset/problem/1615/B) | 1300 | Prefix bit counts and range optimization |
| 86 | [1632C — Strange Test](https://codeforces.com/problemset/problem/1632/C) | 1600 | Bitwise OR/AND transformations and bounded operation search |
| 87 | [1554C — Mikasa](https://codeforces.com/problemset/problem/1554/C) | 1800 | XOR and MEX, binary construction and highest differing bit |
| 88 | [1658D1 — 388535 (Easy Version)](https://codeforces.com/problemset/problem/1658/D1) | 1600 | Recover an XOR mask from a permuted interval |
| 89 | [2061D — Kevin and Numbers](https://codeforces.com/problemset/problem/2061/D) | 1600 | Bitwise splitting, multiset transformations and greedy matching |
| 90 | [2081A — Math Division](https://codeforces.com/problemset/problem/2081/A) | 1800 | Bitwise/number-theoretic structure and DP-style counting |

**What you should get from this section:** Learn to reason about each bit independently, identify invariants under XOR/AND/OR, and recognize when a numeric or combinatorial problem can be represented as a bitmask.

## **9. Interactive, games and difficult mixed bitwise patterns**

8 problems

1200–2000

| **#** | **Problem** | **Rating** | **Concepts to learn** |
| ----- | --------- | ---------- | -------------------- |
| 91 | [2218E — The 67th XOR Problem](https://codeforces.com/problemset/problem/2218/E) | 1200 | XOR constraints, brute force and binary-search reasoning |
| 92 | [1936A — Bitwise Operation Wizard](https://codeforces.com/problemset/problem/1936/A) | 1700 | Interactive comparisons using bitwise OR/AND/XOR |
| 93 | [1780D — Bit Guessing Game](https://codeforces.com/problemset/problem/1780/D) | 1800 | Interactive bit-count changes and reconstructing hidden state |
| 94 | [2246D — diss_quack and Array Game](https://codeforces.com/problemset/problem/2246/D) | 1900 | Bitmask game states, brute force and greedy game strategy |
| 95 | [2156D — Find the Last Number](https://codeforces.com/problemset/problem/2156/D) | 1900 | Interactive search, bitwise queries and constructive inference |
| 96 | [2222E — Seek the Truth](https://codeforces.com/problemset/problem/2222/E) | 2000 | Interactive bitmask queries and binary-search/constructive reasoning |
| 97 | [2296A — Arcade Lights](https://codeforces.com/problemset/problem/2296/A) | 1800 | Bitmask constraints combined with greedy and two pointers |
| 98 | [2301C — Learning Bitwise Operations](https://codeforces.com/problemset/problem/2301/C) | 1300 | Learn an unknown bitwise operator through binary search and divide-and-conquer |

**What you should get from this section:** Learn to reason about each bit independently, identify invariants under XOR/AND/OR, and recognize when a numeric or combinatorial problem can be represented as a bitmask.

## **Suggested solving progression**

Do not solve the sheet randomly. Move from direct bit reasoning to prefix/XOR patterns, then to subset states and advanced hybrids.

## **Your Bit Manipulation completion plan**

1. **Stage 1 — Problems 1–10**

   Binary representation, powers of two, set bits and basic bitwise identities.

   Become fluent with binary decomposition and bit positions.
2. **Stage 2 — Problems 11–22**

   XOR cancellation, prefix XOR, subarray XOR and contribution counting.

   Learn to separate the answer into independent bit contributions.
3. **Stage 3 — Problems 23–34**

   AND/OR constraints, range queries, bit counts and bitwise reconstruction.

   Understand monotonicity and how each bit constrains possible values.
4. **Stage 4 — Problems 35–46**

   Greedy bit construction, maximizing AND/OR/XOR and constructive operations.

   Build answers from the most significant bit when the objective permits it.
5. **Stage 5 — Problems 47–58**

   Subset masks, set operations, combinatorics and enumeration.

   Model a collection of selected features as a compact state.
6. **Stage 6 — Problems 59–70**

   Bitmask DP, shortest paths, graph states and tree XOR.

   Choose the state definition carefully and analyze transitions.
7. **Stage 7 — Problems 71–80**

   XOR queries, binary tries, range structures and sequence DP.

   Learn when a trie or prefix-state structure is better than brute force.
8. **Stage 8 — Problems 81–90**

   Number theory, powers of two, modular arithmetic and bitwise identities.

   Connect binary representation with arithmetic structure.
9. **Stage 9 — Problems 91–98**

   Interactive problems, games and advanced hybrid techniques.

   Combine bit reasoning with search, greedy strategy and state inference.

## **How to approach each problem**

| **Step** | **Your task** |
| -------- | ------------- |
| 1 | Write the relevant numbers in binary for a small example. |
| 2 | Identify whether the operation is XOR, AND, OR, NOT, shift, or a combination. |
| 3 | Analyze one bit position at a time instead of reasoning only with decimal values. |
| 4 | Look for invariants: parity, set-bit count, highest differing bit, prefix XOR or common mask. |
| 5 | Decide whether the state can be compressed into an integer mask or requires a trie/DP/data structure. |
| 6 | Implement in C++ with explicit integer types and safe shift operations. |
| 7 | Test zero, powers of two, all-ones masks, highest-bit boundaries and duplicate values. |
| 8 | Re-solve after 2–3 days without seeing your code. |

## **Core bit-manipulation patterns to recognize**

- **Bit tests and updates:** test, set, clear, toggle and isolate the lowest set bit.
- **Binary structure:** powers of two, highest set bit, bit length, popcount and parity.
- **XOR identities:** cancellation, prefix XOR, pair contributions and subarray XOR.
- **AND patterns:** common set bits, range AND, maximal AND and monotonic bit removal.
- **OR patterns:** bit coverage, OR reconstruction and maximizing OR over constructions.
- **Greedy bit building:** try to set bits from most significant to least significant while preserving feasibility.
- **Bitmask representation:** encode subsets, visited states, feature sets and compatibility.
- **Subset enumeration:** iterate submasks and supermasks; use meet-in-the-middle when the full state space is too large.
- **Bitmask DP:** transition between compressed states for subsets, permutations, graphs and scheduling.
- **XOR trie / binary trie:** answer maximum or minimum XOR queries efficiently.
- **Prefix bit counts:** answer range bit-frequency questions and optimize interval properties.
- **SOS / subset transforms:** aggregate information over all submasks or supermasks.
- **Bitwise + other techniques:** combine masks with greedy, DP, hashing, tries, binary search, graphs, trees and number theory.

