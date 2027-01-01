# **Codeforces Practice Sheet — Greedy Algorithms**

130 unique problems

1000–2200 rating

Codeforces

## **1. Greedy fundamentals: local choices, parity and feasibility**

13 problems

1000–1400

| **#** | **Problem** | **Rating** | **Concepts to learn** |
| ----- | --------- | ---------- | -------------------- |
| 1 | [230A — Dragons](https://codeforces.com/problemset/problem/230/A) | 1000 | Sort requirements, choose the next feasible opponent and update resources |
| 2 | [158B — Taxi](https://codeforces.com/problemset/problem/158/B) | 1100 | Greedy bin packing with small fixed capacity; count groups |
| 3 | [1118A — Water Buying](https://codeforces.com/problemset/problem/1118/A) | 1000 | Compare unit and bundle costs; local minimum-cost choice |
| 4 | [1342A — Road To Zero](https://codeforces.com/problemset/problem/1342/A) | 1000 | Compare independent and paired operations; cost minimization |
| 5 | [1263A — Sweet Problem](https://codeforces.com/problemset/problem/1263/A) | 1000 | Greedy pairing of the largest remaining categories |
| 6 | [1294A — Collecting Coins](https://codeforces.com/problemset/problem/1294/A) | 1100 | Equalization, maximum deficit and divisibility feasibility |
| 7 | [1399B — Gifts Fixing](https://codeforces.com/problemset/problem/1399/B) | 1100 | Normalize each coordinate to its minimum and minimize total operations |
| 8 | [1859B — Olya and Game with Arrays](https://codeforces.com/problemset/problem/1859/B) | 1000 | Choose local minima and one global minimum; exchange-style reasoning |
| 9 | [1849B — Monsters](https://codeforces.com/problemset/problem/1849/B) | 1000 | Sort by normalized health/remainder and process ties carefully |
| 10 | [1914C — Quests](https://codeforces.com/problemset/problem/1914/C) | 1100 | Choose a repeated best task after satisfying one-time prerequisites |
| 11 | [2014C — Robin Hood in Town](https://codeforces.com/problemset/problem/2014/C) | 1200 | Greedy threshold reasoning and feasibility from total resources |
| 12 | [2051E — Best Price](https://codeforces.com/problemset/problem/2051/E) | 1200 | Sort price thresholds, maintain buyer counts and maximize revenue |
| 13 | [1037B — Reach Median](https://codeforces.com/problemset/problem/1037/B) | 1300 | Move values toward a target median with minimum total changes |

**What you should get from this section:** Identify the local decision, define the invariant it preserves, and prove why choosing the current best option does not block an optimal global solution.

## **2. Sorting, exchange arguments and greedy matching**

13 problems

1000–1600

| **#** | **Problem** | **Rating** | **Concepts to learn** |
| ----- | --------- | ---------- | -------------------- |
| 14 | [1353B — Two Arrays and Swaps](https://codeforces.com/problemset/problem/1353/B) | 1100 | Sort opposite directions and exchange only beneficial elements |
| 15 | [1400B — RPG Protagonist](https://codeforces.com/problemset/problem/1400/B) | 1400 | Enumerate which capacity carries which item; greedy fill the remainder |
| 16 | [1490E — Accidental Victory](https://codeforces.com/problemset/problem/1490/E) | 1400 | Sort values, build prefix reachability and identify surviving candidates |
| 17 | [1539C — Stable Groups](https://codeforces.com/problemset/problem/1539/C) | 1400 | Sort adjacent gaps and spend a limited budget to merge groups |
| 18 | [1607D — Blue-Red Permutation](https://codeforces.com/problemset/problem/1607/D) | 1300 | Transform values into intervals, sort and greedily assign distinct targets |
| 19 | [1690E — Price Maximization](https://codeforces.com/problemset/problem/1690/E) | 1400 | Pair remainders greedily after extracting complete bundles |
| 20 | [1722D — Line](https://codeforces.com/problemset/problem/1722/D) | 1400 | Compute each position's gain, sort gains and apply the best flips first |
| 21 | [1895A — Diamond Miner](https://codeforces.com/problemset/problem/1895/A) | 1000 | Sort distances on each axis and pair smallest with largest |
| 22 | [1951C — Ticket Hoarding](https://codeforces.com/problemset/problem/1951/C) | 1400 | Buy cheapest available tickets while accounting for day-dependent price increases |
| 23 | [1038C — Gambling](https://codeforces.com/problemset/problem/1038/C) | 1300 | Sort both players' values and greedily choose the best remaining move |
| 24 | [545C — Woodcutters](https://codeforces.com/problemset/problem/545/C) | 1500 | Greedily place each tree left, right or upright while preserving space |
| 25 | [1157C2 — Increasing Subsequence (hard version)](https://codeforces.com/problemset/problem/1157/C2) | 1500 | Greedily take the smaller valid endpoint and handle equal-endpoint termination |
| 26 | [1827B — Range Sorting](https://codeforces.com/problemset/problem/1827/B) | 1600 | Use interval structure and sorted constraints to count/optimize operations |

**What you should get from this section:** Identify the local decision, define the invariant it preserves, and prove why choosing the current best option does not block an optimal global solution.

## **3. Interval scheduling, coverage and deadline optimization**

13 problems

1200–1900

| **#** | **Problem** | **Rating** | **Concepts to learn** |
| ----- | --------- | ---------- | -------------------- |
| 27 | [1304C — Air Conditioner](https://codeforces.com/problemset/problem/1304/C) | 1400 | Propagate a feasible temperature interval between time constraints |
| 28 | [1041D — Glider](https://codeforces.com/problemset/problem/1041/D) | 1700 | Sort intervals and maintain a moving window under a total-gap budget |
| 29 | [1282C — Petya and Exam](https://codeforces.com/problemset/problem/1282/C) | 1700 | Sort deadlines, process easy/hard tasks and maximize solved tasks |
| 30 | [939C — Convenient For Everybody](https://codeforces.com/problemset/problem/939/C) | 1600 | Evaluate circular time windows with prefix contribution changes |
| 31 | [1191C — Tokitsukaze and Discard Items](https://codeforces.com/problemset/problem/1191/C) | 1400 | Greedy batch deletion while accounting for shifted positions |
| 32 | [1223C — Save the Nature](https://codeforces.com/problemset/problem/1223/C) | 1600 | Combine periodic discounts and binary search for the minimum feasible prefix |
| 33 | [1530C — Pursuit](https://codeforces.com/problemset/problem/1530/C) | 1200 | Add optimal scores greedily until the score threshold is reached |
| 34 | [1606C — Banknotes](https://codeforces.com/problemset/problem/1606/C) | 1400 | Greedily spend a bounded amount at each denomination before moving upward |
| 35 | [1742E — Scuza](https://codeforces.com/problemset/problem/1742/E) | 1200 | Prefix maximum reachability and answer each query with a precomputed prefix |
| 36 | [1873E — Building an Aquarium](https://codeforces.com/problemset/problem/1873/E) | 1200 | Binary search on height with a greedy water-cost feasibility check |
| 37 | [1873F — Money Trees](https://codeforces.com/problemset/problem/1873/F) | 1400 | Longest valid interval under adjacent divisibility and sum constraints |
| 38 | [1883D — In Love](https://codeforces.com/problemset/problem/1883/D) | 1300 | Maintain interval extremes with an ordered multiset to test separation |
| 39 | [1117C — Magic Ship](https://codeforces.com/problemset/problem/1117/C) | 1600 | Binary search on time and use periodic movement plus Manhattan distance |

**What you should get from this section:** Identify the local decision, define the invariant it preserves, and prove why choosing the current best option does not block an optimal global solution.

## **4. Two pointers, windows and pair-counting greedies**

13 problems

1000–1900

| **#** | **Problem** | **Rating** | **Concepts to learn** |
| ----- | --------- | ---------- | -------------------- |
| 40 | [1354B — Ternary String](https://codeforces.com/problemset/problem/1354/B) | 1200 | Shrink a window to find the shortest segment containing all symbols |
| 41 | [1692E — Binary Deque](https://codeforces.com/problemset/problem/1692/E) | 1200 | Keep the longest subarray with target sum; minimize deletions at both ends |
| 42 | [660C — Hard Process](https://codeforces.com/problemset/problem/660/C) | 1600 | Longest binary window with at most k zero replacements |
| 43 | [616D — Longest k-Good Segment](https://codeforces.com/problemset/problem/616/D) | 1500 | Maintain at most k distinct values with a frequency map |
| 44 | [580B — Kefa and Company](https://codeforces.com/problemset/problem/580/B) | 1500 | Sort by wealth and keep a window with bounded difference |
| 45 | [1413C — Perform Easily](https://codeforces.com/problemset/problem/1413/C) | 1900 | Merge sorted candidate values and minimize the range covering every list |
| 46 | [1462E2 — Close Tuples (hard version)](https://codeforces.com/problemset/problem/1462/E2) | 1600 | Sort, maintain a bounded window and count combinations modulo a prime |
| 47 | [1399C — Boats Competition](https://codeforces.com/problemset/problem/1399/C) | 1200 | Enumerate target pair sums and count compatible pairs |
| 48 | [1538C — Number of Pairs](https://codeforces.com/problemset/problem/1538/C) | 1400 | Sort and count pairs whose sum lies in a target interval |
| 49 | [2051D — Counting Pairs](https://codeforces.com/problemset/problem/2051/D) | 1200 | Sort and use two pointers to count pairs inside sum bounds |
| 50 | [1156C — Match Points](https://codeforces.com/problemset/problem/1156/C) | 1500 | Sort and greedily form disjoint pairs with a minimum difference |
| 51 | [1729D — Friends and the Restaurant](https://codeforces.com/problemset/problem/1729/D) | 1200 | Transform values, sort and pair extremes under a nonnegative-sum condition |
| 52 | [1006C — Three Parts of the Array](https://codeforces.com/problemset/problem/1006/C) | 1200 | Two pointers compare prefix and suffix sums to find equal partitions |

**What you should get from this section:** Identify the local decision, define the invariant it preserves, and prove why choosing the current best option does not block an optimal global solution.

## **5. Greedy with heaps, priority queues and resource allocation**

13 problems

1100–1800

| **#** | **Problem** | **Rating** | **Concepts to learn** |
| ----- | --------- | ---------- | -------------------- |
| 53 | [1526C1 — Potions (easy version)](https://codeforces.com/problemset/problem/1526/C1) | 1500 | Greedily keep positive total health; discard the most harmful potion when needed |
| 54 | [1526C2 — Potions (hard version)](https://codeforces.com/problemset/problem/1526/C2) | 1600 | Use a min-heap to maintain the maximum feasible subsequence |
| 55 | [808E — Selling Souvenirs](https://codeforces.com/problemset/problem/808/E) | 1700 | Sort by weight class and combine prefix bests under capacity |
| 56 | [799C — Fountains](https://codeforces.com/problemset/problem/799/C) | 1600 | Sort by cost and keep best beauty prefixes for each currency |
| 57 | [913C — Party Lemonade](https://codeforces.com/problemset/problem/913/C) | 1300 | Compare bundle sizes and greedily upgrade partial purchases |
| 58 | [1154C — Gourmet Cat](https://codeforces.com/problemset/problem/1154/C) | 1400 | Simulate weekly cycles and greedily complete the remaining days |
| 59 | [1626C — Monsters and Spells](https://codeforces.com/problemset/problem/1626/C) | 1700 | Merge overlapping attack intervals and pay for their union |
| 60 | [1891C — Smilo and Monsters](https://codeforces.com/problemset/problem/1891/C) | 1500 | Pair large piles and greedily maximize the number of removed monsters |
| 61 | [1876A — Helmets in Night Light](https://codeforces.com/problemset/problem/1876/A) | 1400 | Sort broadcast costs and distribute remaining people at minimum price |
| 62 | [1665B — Array Cloning Technique](https://codeforces.com/problemset/problem/1665/B) | 1400 | Double the largest frequency greedily and count required operations |
| 63 | [1676E — Eating Queries](https://codeforces.com/problemset/problem/1676/E) | 1400 | Sort/prefix-sum item values and answer minimum-count queries |
| 64 | [1921C — Sending Messages](https://codeforces.com/problemset/problem/1921/C) | 1100 | Compare continuous battery drain against the cost of turning the phone off |
| 65 | [1919B — Plus-Minus Split](https://codeforces.com/problemset/problem/1919/B) | 1100 | Greedily balance plus/minus contributions while preserving prefix choices |

**What you should get from this section:** Identify the local decision, define the invariant it preserves, and prove why choosing the current best option does not block an optimal global solution.

## **6. Greedy on strings, brackets and local sequence transformations**

13 problems

1000–1900

| **#** | **Problem** | **Rating** | **Concepts to learn** |
| ----- | --------- | ---------- | -------------------- |
| 66 | [1374C — Move Brackets](https://codeforces.com/problemset/problem/1374/C) | 1000 | Track prefix balance and count the minimum required moves |
| 67 | [1399D — Binary String To Subsequences](https://codeforces.com/problemset/problem/1399/D) | 1500 | Greedily assign each character to a compatible subsequence using queues |
| 68 | [1405C — Balanced Bitstring](https://codeforces.com/problemset/problem/1405/C) | 1400 | Propagate periodic constraints and greedily check unknown positions |
| 69 | [1348C — Phoenix and Distribution](https://codeforces.com/problemset/problem/1348/C) | 1300 | Sort characters and construct the lexicographically smallest distribution |
| 70 | [1551B2 — Wonderful Coloring 2](https://codeforces.com/problemset/problem/1551/B2) | 1600 | Allocate colors while limiting each value's contribution |
| 71 | [1660C — Get an Even String](https://codeforces.com/problemset/problem/1660/C) | 1200 | Greedily retain adjacent equal pairs and delete the rest |
| 72 | [1907C — Removal of Unattractive Pairs](https://codeforces.com/problemset/problem/1907/C) | 1200 | Use character frequencies to determine the minimum remaining length |
| 73 | [1969B — Shifts and Sorting](https://codeforces.com/problemset/problem/1969/B) | 1200 | Count the forced operations from the first inversion pattern |
| 74 | [1971D — Binary Cut](https://codeforces.com/problemset/problem/1971/D) | 1200 | Count monotonic binary blocks and use one merge when necessary |
| 75 | [1986C — Update Queries](https://codeforces.com/problemset/problem/1986/C) | 1200 | Sort replacement positions and assign the smallest required characters |
| 76 | [1889A — Qingshan Loves Strings 2](https://codeforces.com/problemset/problem/1889/A) | 1300 | Construct an alternating string by inserting pairs while maintaining parity |
| 77 | [1326D2 — Prefix-Suffix Palindrome (hard version)](https://codeforces.com/problemset/problem/1326/D2) | 1800 | Greedily retain the longest matching outer shell and solve the middle string |
| 78 | [5C — Longest Regular Bracket Sequence](https://codeforces.com/problemset/problem/5/C) | 1900 | Use stack/prefix balance to find the longest valid bracket substring |

**What you should get from this section:** Identify the local decision, define the invariant it preserves, and prove why choosing the current best option does not block an optimal global solution.

## **7. Permutation, array and constructive greedy patterns**

13 problems

1100–1700

| **#** | **Problem** | **Rating** | **Concepts to learn** |
| ----- | --------- | ---------- | -------------------- |
| 79 | [1256B — Minimize the Permutation](https://codeforces.com/problemset/problem/1256/B) | 1400 | Greedily move the smallest available value left using adjacent swaps |
| 80 | [1385C — Make It Good](https://codeforces.com/problemset/problem/1385/C) | 1400 | Find the longest suffix with a bitonic/nondecreasing-decreasing structure |
| 81 | [1417C — k-Amazing Numbers](https://codeforces.com/problemset/problem/1417/C) | 1500 | Use occurrence gaps to determine the smallest window for each value |
| 82 | [1455D — Sequence and Swaps](https://codeforces.com/problemset/problem/1455/D) | 1600 | Repeatedly swap the first misplaced value when it creates progress |
| 83 | [1579B — Shifting Sort](https://codeforces.com/problemset/problem/1579/B) | 1300 | Select the minimum remaining element and perform one segment rotation |
| 84 | [1624C — Division by Two and Permutation](https://codeforces.com/problemset/problem/1624/C) | 1400 | Greedily reduce values by powers of two to fill missing permutation positions |
| 85 | [1746C — Permutation Operations](https://codeforces.com/problemset/problem/1746/C) | 1300 | Construct operations from the right while preserving already-fixed positions |
| 86 | [1772C — Different Differences](https://codeforces.com/problemset/problem/1772/C) | 1200 | Allocate increasing gaps greedily to maximize distinct differences |
| 87 | [1790D — Matryoshkas](https://codeforces.com/problemset/problem/1790/D) | 1200 | Sort and group consecutive values while respecting frequency counts |
| 88 | [1821B — Sort the Subarray](https://codeforces.com/problemset/problem/1821/B) | 1100 | Find the minimal interval where two arrays differ and validate its sorted result |
| 89 | [1927E — Klever Permutation](https://codeforces.com/problemset/problem/1927/E) | 1400 | Arrange low/high values so every fixed-length window has the same sum |
| 90 | [1857C — Assembly via Minimums](https://codeforces.com/problemset/problem/1857/C) | 1200 | Reconstruct an array by sorting pairwise minimums and selecting repeated values |
| 91 | [1899C — Yarik and Array](https://codeforces.com/problemset/problem/1899/C) | 1100 | Greedily maintain a maximum subarray under an adjacent parity constraint |

**What you should get from this section:** Identify the local decision, define the invariant it preserves, and prove why choosing the current best option does not block an optimal global solution.

## **8. Greedy + binary search, math and feasibility**

13 problems

1000–2100

| **#** | **Problem** | **Rating** | **Concepts to learn** |
| ----- | --------- | ---------- | -------------------- |
| 92 | [1613C — Poisoned Dagger](https://codeforces.com/problemset/problem/1613/C) | 1200 | Binary search the minimum damage with a greedy interval-sum check |
| 93 | [1370D — Odd-Even Subsequence](https://codeforces.com/problemset/problem/1370/D) | 2000 | Binary search the minimum maximum value and greedily test alternating positions |
| 94 | [1674E — Breaking the Wall](https://codeforces.com/problemset/problem/1674/E) | 2000 | Reduce to a small set of greedy attack patterns and minimize operations |
| 95 | [1763C — Another Array Problem](https://codeforces.com/problemset/problem/1763/C) | 2000 | Use operation reachability to derive a small greedy set of candidate outcomes |
| 96 | [1901C — Add, Divide and Floor](https://codeforces.com/problemset/problem/1901/C) | 1400 | Choose floor/ceil operations greedily from endpoint parity |
| 97 | [2104D — Array and GCD](https://codeforces.com/problemset/problem/2104/D) | 1400 | Sort values and greedily match them against a growing prime sequence |
| 98 | [1476A — K-divisible Sum](https://codeforces.com/problemset/problem/1476/A) | 1000 | Find the minimum array maximum from divisibility and ceiling arithmetic |
| 99 | [1474B — Different Divisors](https://codeforces.com/problemset/problem/1474/B) | 1000 | Greedily choose the next smallest prime-separated divisors |
| 100 | [1875C — Jellyfish and Green Apple](https://codeforces.com/problemset/problem/1875/C) | 1400 | Use gcd reduction and binary fractions to determine the minimum splits |
| 101 | [2169D2 — Removal of a Sequence (Hard Version)](https://codeforces.com/problemset/problem/2169/D2) | 2100 | Binary search/greedy counting over a recursively defined removal process |
| 102 | [2068C — Ads](https://codeforces.com/problemset/problem/2068/C) | 2100 | Greedy interval optimization combined with two pointers and binary search |
| 103 | [2217E — Definitely Larger](https://codeforces.com/problemset/problem/2217/E) | 2100 | Use a greedy growth strategy with sorted constraints and binary search |
| 104 | [2145E — Predicting Popularity](https://codeforces.com/problemset/problem/2145/E) | 2100 | Combine sorted threshold events, data structures and greedy selection |

**What you should get from this section:** Identify the local decision, define the invariant it preserves, and prove why choosing the current best option does not block an optimal global solution.

## **9. Greedy with DP, graphs, trees and DSU**

13 problems

1200–2100

| **#** | **Problem** | **Rating** | **Concepts to learn** |
| ----- | --------- | ---------- | -------------------- |
| 105 | [698A — Vacations](https://codeforces.com/problemset/problem/698/A) | 1200 | Greedy state choices with a small DP over the previous activity |
| 106 | [706C — Hard Problem](https://codeforces.com/problemset/problem/706/C) | 1600 | Choose whether to reverse each string using a two-state DP |
| 107 | [711C — Coloring Trees](https://codeforces.com/problemset/problem/711/C) | 1900 | DP over positions and color groups with minimum-cost transitions |
| 108 | [1398D — Colored Rectangles](https://codeforces.com/problemset/problem/1398/D) | 1800 | Greedy pairing choices encoded in a three-dimensional DP |
| 109 | [1437C — Chef Monocarp](https://codeforces.com/problemset/problem/1437/C) | 1800 | Sort target times and use DP to assign tasks optimally |
| 110 | [1689C — Infected Tree](https://codeforces.com/problemset/problem/1689/C) | 1600 | Choose a leaf-removal strategy using tree DP |
| 111 | [449B — Jzzhu and Cities](https://codeforces.com/problemset/problem/449/B) | 2000 | Use shortest paths and greedily remove redundant special edges |
| 112 | [999E — Reachability from the Capital](https://codeforces.com/problemset/problem/999/E) | 2000 | Condense reachability and greedily add the minimum number of edges |
| 113 | [545E — Paths and Trees](https://codeforces.com/problemset/problem/545/E) | 1900 | Build a shortest-path tree with careful tie-breaking |
| 114 | [1513D — GCD and MST](https://codeforces.com/problemset/problem/1513/D) | 1800 | Greedily connect cheap adjacent values using gcd structure and DSU |
| 115 | [1468J — Road Reform](https://codeforces.com/problemset/problem/1468/J) | 1600 | Build an MST while minimizing the maximum edge-cost deviation |
| 116 | [321C — Ciel the Commander](https://codeforces.com/problemset/problem/321/C) | 2100 | Use centroid decomposition to greedily assign hierarchical labels |
| 117 | [353E — Antichain](https://codeforces.com/problemset/problem/353/E) | 2200 | Use bipartite matching/poset structure to find a maximum antichain |

**What you should get from this section:** Identify the local decision, define the invariant it preserves, and prove why choosing the current best option does not block an optimal global solution.

## **10. Advanced greedy: exchange proofs, games and high-difficulty hybrids**

13 problems

1600–2200

| **#** | **Problem** | **Rating** | **Concepts to learn** |
| ----- | --------- | ---------- | -------------------- |
| 118 | [1509C — The Sports Festival](https://codeforces.com/problemset/problem/1509/C) | 1800 | Sort the array and use interval DP to minimize accumulated range costs |
| 119 | [1328D — Carousel](https://codeforces.com/problemset/problem/1328/D) | 1800 | Greedily color a cycle using the minimum number of colors |
| 120 | [1396B — Stoned Game](https://codeforces.com/problemset/problem/1396/B) | 1800 | Analyze the maximum pile and parity to determine the greedy game outcome |
| 121 | [478C — Table Decorations](https://codeforces.com/problemset/problem/478/C) | 1800 | Balance three resources and derive the maximum number of complete groups |
| 122 | [1651C — Fault-tolerant Network](https://codeforces.com/problemset/problem/1651/C) | 1800 | Choose minimum-cost connections between endpoint pairs using a small candidate set |
| 123 | [2140D — A Cruel Segment's Thesis](https://codeforces.com/problemset/problem/2140/D) | 2000 | Sort intervals and greedily pair endpoints to optimize the total |
| 124 | [2063D — Game With Triangles](https://codeforces.com/problemset/problem/2063/D) | 2000 | Choose triangle operations using sorted geometric contributions and greedy pairing |
| 125 | [2062E1 — The Game (Easy Version)](https://codeforces.com/problemset/problem/2062/E1) | 2000 | Reason about reachable game states with greedy tree traversal |
| 126 | [2061E — Kevin and And](https://codeforces.com/problemset/problem/2061/E) | 2000 | Combine bitwise operations, sorting and greedy allocation of limited operations |
| 127 | [2141E — Perfect Cut](https://codeforces.com/problemset/problem/2141/E) | 2100 | Use an exchange argument and DP/greedy state compression to maximize valid cuts |
| 128 | [2115B — Gellyfish and Camellia Japonica](https://codeforces.com/problemset/problem/2115/B) | 2100 | Propagate constraints backward and greedily reconstruct values |
| 129 | [2208D2 — Tree Orientation (Hard Version)](https://codeforces.com/problemset/problem/2208/D2) | 2200 | Use DSU, sorting and greedy choices to orient a tree under constraints |
| 130 | [2305H — Tool Rental](https://codeforces.com/problemset/problem/2305/H) | 2200 | Combine bitmask/DP state compression with greedy resource selection |

**What you should get from this section:** Identify the local decision, define the invariant it preserves, and prove why choosing the current best option does not block an optimal global solution.

## **Suggested solving progression**

Solve the sheet in order. The progression moves from simple local decisions to proof-heavy greedy algorithms and advanced greedy combinations.

## **Your Greedy completion plan**

1. **Stage 1 — Problems 1–13**

   Basic local choices, parity, resource balancing and feasibility.

   Learn to recognize when the current best move is forced.
2. **Stage 2 — Problems 14–26**

   Sorting, exchange arguments, pairing and matching.

   Learn to justify why swapping the order of choices improves or preserves the answer.
3. **Stage 3 — Problems 27–39**

   Intervals, deadlines, coverage and scheduling.

   Learn to order events and maintain a feasible prefix or interval.
4. **Stage 4 — Problems 40–52**

   Two pointers, sliding windows and pair counting.

   Learn how sorting creates monotonic decisions and how to count all compatible choices.
5. **Stage 5 — Problems 53–65**

   Heaps, priority queues and resource allocation.

   Learn to keep the best feasible set and replace a previous choice when a better option appears.
6. **Stage 6 — Problems 66–78**

   Strings, brackets and local sequence transformations.

   Learn to maintain prefix invariants and greedily repair invalid states.
7. **Stage 7 — Problems 79–91**

   Permutations, rearrangement and constructive greedy.

   Learn to fix positions or values one at a time without damaging completed work.
8. **Stage 8 — Problems 92–104**

   Binary search, mathematical feasibility and greedy checking.

   Learn to prove a monotonic feasibility condition and design a linear checker.
9. **Stage 9 — Problems 105–117**

   Greedy combined with DP, shortest paths, trees and DSU.

   Learn to identify the greedy component inside a larger algorithm.
10. **Stage 10 — Problems 118–130**

    Advanced exchange arguments, games and 1800–2200 hybrids.

    Focus on proof quality, counterexamples and amortized reasoning.

## **How to approach each problem**

| **Step** | **Your task** |
| -------- | ------------- |
| 1 | Write down the objective and all constraints precisely. |
| 2 | Identify the candidate greedy decision: smallest, largest, earliest, cheapest, or highest gain. |
| 3 | Test the choice on small examples and try to construct a counterexample. |
| 4 | State the invariant that remains true after each greedy step. |
| 5 | Prove correctness using an exchange argument, an invariant, a cut argument, or stays-ahead reasoning. |
| 6 | Analyze whether sorting, a heap, two pointers, a prefix structure, or binary search is required. |
| 7 | Implement in C++ and analyze time/space complexity. |
| 8 | Re-solve after 2–3 days without seeing your code. |

## **Core greedy patterns to recognize**

- **Local optimum / incremental choice:** commit to the best currently feasible action.
- **Sorting + exchange argument:** sort by deadline, cost, value, ratio, endpoint or another proven key.
- **Interval scheduling:** earliest finish, latest start, merging, covering and selecting non-overlapping intervals.
- **Two pointers + greedy:** pair extremes, maintain a bounded window or count compatible pairs.
- **Heap / priority queue:** keep the best feasible subset and replace the worst choice when needed.
- **Prefix/suffix greedy:** make one side optimal and combine contributions from the other side.
- **Resource allocation:** spend limited capacity where marginal benefit is largest.
- **Greedy construction:** build an array, permutation, string, graph or operation sequence while preserving invariants.
- **Binary search on answer + greedy check:** test whether a candidate value can be achieved with a linear or near-linear greedy process.
- **Greedy + DP:** use greedy ordering to reduce or structure the DP state space.
- **Greedy + graphs/DSU:** choose safe edges, remove redundant edges or build a spanning structure.
- **Game greedy:** compare move structure, parity, maximum pile and invariant-preserving responses.
- **Exchange proof:** show that any optimal solution can be transformed to include the greedy choice without worsening it.
- **Stays-ahead proof:** after each step, show the greedy solution is at least as good as any competing partial solution.

