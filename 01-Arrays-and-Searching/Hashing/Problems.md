# **Codeforces Practice Sheet — 08. Hashing**

50 unique problems

1000–2000 rating

Codeforces

## **1. Frequency counting, hash maps, sets and key-value lookup**

7 problems

1100–1700

| **#** | **Problem** | **Rating** | **Concepts to learn** |
| ----- | --------- | ---------- | --------------------- |
| 1 | [525A — Vitaliy and Pie](https://codeforces.com/problemset/problem/525/A) | 1100 | Character frequency, counting available keys, greedy lookup |
| 2 | [4C — Registration System](https://codeforces.com/problemset/problem/4/C) | 1300 | String keys, frequency maps, maintaining occurrence counts |
| 3 | [1899D — Yarik and Musical Notes](https://codeforces.com/problemset/problem/1899/D) | 1300 | Frequency counting, value grouping, mathematical case reduction |
| 4 | [1451C — String Equality](https://codeforces.com/problemset/problem/1451/C) | 1400 | Character-frequency arrays, grouped resources, greedy conversion |
| 5 | [2A — Winner](https://codeforces.com/problemset/problem/2/A) | 1500 | Per-key aggregation, running scores, chronological tie-breaking |
| 6 | [733D — Kostya the Sculptor](https://codeforces.com/problemset/problem/733/D) | 1600 | Pair-key hashing, canonicalizing dimensions, best-value lookup |
| 7 | [82B — Sets](https://codeforces.com/problemset/problem/82/B) | 1700 | Set representation, grouping equivalent elements, map-based matching |

**What you should get from this section:** Become comfortable choosing a key that represents an object or state, storing its frequency or best value, and retrieving information in near-constant expected time. Learn when a frequency array is enough and when an `unordered_map` or `unordered_set` is more suitable.

## **2. Pair counting, transformed keys and mathematical hashing**

7 problems

1200–1900

| **#** | **Problem** | **Rating** | **Concepts to learn** |
| ----- | --------- | ---------- | --------------------- |
| 8 | [1520D — Same Differences](https://codeforces.com/problemset/problem/1520/D) | 1200 | Algebraic key transformation, grouping equal differences, pair counting |
| 9 | [1895C — Torn Lucky Ticket](https://codeforces.com/problemset/problem/1895/C) | 1400 | Digit sums, length-based grouping, complementary-key counting |
| 10 | [1133D — Zero Quantity Maximization](https://codeforces.com/problemset/problem/1133/D) | 1500 | Normalizing ratios, sign handling, gcd reduction, canonical direction keys |
| 11 | [1468F — Full Turn](https://codeforces.com/problemset/problem/1468/F) | 1700 | Vector normalization, opposite-direction matching, geometry with hashing |
| 12 | [1500A — Going Home](https://codeforces.com/problemset/problem/1500/A) | 1800 | Pair-sum hashing, collision handling, four distinct indices |
| 13 | [1225D — Power Products](https://codeforces.com/problemset/problem/1225/D) | 1800 | Prime-exponent signatures, complementary keys, number theory and frequency maps |
| 14 | [1470B — Strange Definition](https://codeforces.com/problemset/problem/1470/B) | 1900 | Square-free kernels, canonical number representations, frequency aggregation |

**Important:** The main skill here is not simply storing values in a map. Transform the original condition into a canonical key first. Equal keys should represent exactly the objects that can form a valid pair. Be careful with zero values, negative signs, gcd normalization and complementary signatures.

## **3. Prefix states, subarray counting and contribution hashing**

8 problems

1500–1900

| **#** | **Problem** | **Rating** | **Concepts to learn** |
| ----- | --------- | ---------- | --------------------- |
| 15 | [1536C — Diluc and Kaeya](https://codeforces.com/problemset/problem/1536/C) | 1500 | Prefix-frequency ratios, normalized states, first occurrence of a prefix state |
| 16 | [1527C — Sequence Pair Weight](https://codeforces.com/problemset/problem/1527/C) | 1600 | Previous occurrences, contribution counting, prefix accumulation |
| 17 | [1792D — Fixed Prefix Permutations](https://codeforces.com/problemset/problem/1792/D) | 1700 | Permutation-prefix signatures, prefix matching, map-based lookup |
| 18 | [1731C — Even Subarrays](https://codeforces.com/problemset/problem/1731/C) | 1700 | Prefix XOR, frequency maps, counting subarrays with a target XOR |
| 19 | [2275F — Tea Blend](https://codeforces.com/problemset/problem/2275/F) | 1800 | Prefix products, prime-exponent parity, number-theoretic state counting |
| 20 | [1729F — Kirei and the Linear Function](https://codeforces.com/problemset/problem/1729/F) | 1900 | Prefix sums modulo a base, substring signatures, positional lookup |
| 21 | [2014H — Robin Hood Archery](https://codeforces.com/problemset/problem/2014/H) | 1900 | Randomized XOR hashing, parity fingerprints, range queries and Mo's algorithm |
| 22 | [1704D — Magical Array](https://codeforces.com/problemset/problem/1704/D) | 1900 | Weighted-sum invariants, difference signatures, identifying an exceptional state |

This section connects hashing with prefix sums, prefix XOR, contribution counting and offline queries. Focus on the state that represents a prefix or range. For range equality or parity conditions, learn why combining two prefix states isolates the information belonging to the queried subarray.

## **4. Bitmask, parity and structured-signature hashing**

7 problems

1600–1900

| **#** | **Problem** | **Rating** | **Concepts to learn** |
| ----- | --------- | ---------- | --------------------- |
| 23 | [1045I — Palindrome Pairs](https://codeforces.com/problemset/problem/1045/I) | 1600 | Parity masks, Hamming distance at most one, pair counting |
| 24 | [1360F — Spy-string](https://codeforces.com/problemset/problem/1360/F) | 1700 | Candidate generation, string signatures, hash-set lookup, Hamming distance |
| 25 | [1735D — Meta-set](https://codeforces.com/problemset/problem/1735/D) | 1700 | Complement construction, vector signatures, combinatorial counting |
| 26 | [1800F — Dasha and Nightmares](https://codeforces.com/problemset/problem/1800/F) | 1900 | Character parity masks, missing-character signatures, bitmask pair counting |
| 27 | [1950G — Shuffling Songs](https://codeforces.com/problemset/problem/1950/G) | 1900 | String-to-ID compression, compatibility graph, bitmask DP |
| 28 | [2002D1 — DFS Checker (Easy Version)](https://codeforces.com/problemset/problem/2002/D1) | 1900 | Tree-order validation, subtree structure, maintaining local validity after swaps |
| 29 | [1681D — Required Length](https://codeforces.com/problemset/problem/1681/D) | 1700 | State-space search, visited-state hashing, BFS/shortest-path modeling |

**What you should get from this section:** Learn to encode a set of properties as a compact integer or tuple. Parity masks are especially useful when only odd/even frequencies matter. For state-space problems, understand how hashing prevents revisiting equivalent states and how to design a collision-safe representation.

## **5. String hashing, substring matching and prefix-suffix patterns**

14 problems

1200–2000

| **#** | **Problem** | **Rating** | **Concepts to learn** |
| ----- | --------- | ---------- | --------------------- |
| 30 | [1800D — Remove Two Letters](https://codeforces.com/problemset/problem/1800/D) | 1200 | Adjacent-substring signatures, duplicate outcomes, string pattern counting |
| 31 | [182D — Common Divisors](https://codeforces.com/problemset/problem/182/D) | 1400 | String periods, divisor lengths, repeated-block equality |
| 32 | [1326D1 — Prefix-Suffix Palindrome (Easy version)](https://codeforces.com/problemset/problem/1326/D1) | 1500 | Longest matching prefix and suffix, palindrome borders, string matching |
| 33 | [1137B — Camp Schedule](https://codeforces.com/problemset/problem/1137/B) | 1600 | Binary-string matching, prefix-function ideas, overlap and greedy construction |
| 34 | [126B — Password](https://codeforces.com/problemset/problem/126/B) | 1700 | Prefix-suffix matching, internal occurrences, Z-function/prefix-function or hashing |
| 35 | [2010C2 — Message Transmission Error (Hard Version)](https://codeforces.com/problemset/problem/2010/C2) | 1700 | Prefix-suffix equality, substring occurrence checks, string hashing and borders |
| 36 | [316G1 — Good Substrings](https://codeforces.com/problemset/problem/316/G1) | 1700 | Substring identity across strings, rolling hashes, occurrence constraints |
| 37 | [1326D2 — Prefix-Suffix Palindrome (Hard version)](https://codeforces.com/problemset/problem/1326/D2) | 1800 | Longest palindromic prefix/suffix, rolling-hash comparison, string matching |
| 38 | [1109B — Sasha and One More Name](https://codeforces.com/problemset/problem/1109/B) | 1800 | Cyclic string rotations, substring equality, repeated-pattern detection |
| 39 | [1200E — Compress Words](https://codeforces.com/problemset/problem/1200/E) | 2000 | Rolling hash, longest suffix-prefix overlap, incremental string construction |
| 40 | [514C — Watto and Mechanism](https://codeforces.com/problemset/problem/514/C) | 2000 | Polynomial string hashes, dictionary lookup, exactly-one-character mismatch |
| 41 | [1624E — Masha-forgetful](https://codeforces.com/problemset/problem/1624/E) | 2000 | Short-substring dictionary, hash lookup, DP segmentation and reconstruction |
| 42 | [1943B — Non-Palindromic Substring](https://codeforces.com/problemset/problem/1943/B) | 2000 | Substring properties, palindrome constraints, prefix information and hashing |
| 43 | [1984D — ''a'' String Problem](https://codeforces.com/problemset/problem/1984/D) | 2000 | Run-length structure, substring matching, periodicity and string hashing |

This section is the core string-hashing track. Learn polynomial rolling hash, prefix hashes, substring extraction, reverse hashes, collision probability and how to combine hashing with KMP, Z-function, borders, binary search and DP. Do not rely on a single modulus without understanding collision risk.

## **6. Hashing combined with data structures, graphs, matrices and geometry**

7 problems

1600–2000

| **#** | **Problem** | **Rating** | **Concepts to learn** |
| ----- | --------- | ---------- | --------------------- |
| 44 | [1849C — Binary String Copying](https://codeforces.com/problemset/problem/1849/C) | 1600 | Query normalization, canonical interval states, deduplication with sets |
| 45 | [1840E — Character Blocking](https://codeforces.com/problemset/problem/1840/E) | 1600 | Dynamic string equality, mismatch tracking, updates and temporary blocking |
| 46 | [1980E — Permutation of Rows and Columns](https://codeforces.com/problemset/problem/1980/E) | 1600 | Matrix row/column signatures, permutation matching, canonical representation |
| 47 | [242C — King's Path](https://codeforces.com/problemset/problem/242/C) | 1800 | Coordinate-pair hashing, sparse-grid representation, BFS |
| 48 | [724C — Ray Tracing](https://codeforces.com/problemset/problem/724/C) | 1800 | Modular geometry, repeated states, cycle detection with hashing |
| 49 | [54B — Cutting Jigsaw Puzzle](https://codeforces.com/problemset/problem/54/B) | 1800 | 2D pattern representation, piece matching, hashing and implementation |
| 50 | [1574D — The Strongest Build](https://codeforces.com/problemset/problem/1574/D) | 2000 | Tuple hashing, visited configurations, priority queue and best-first search |


