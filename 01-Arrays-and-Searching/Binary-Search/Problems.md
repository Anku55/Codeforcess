# **Codeforces Practice Sheet — 01. Binary Search**

80 unique problems

1000–2000 rating

Codeforces

## **1. Direct search, boundaries, rank, and search-path simulation**

12 problems

1000–1800

| **#** | **Problem** | **Rating** | **Concepts to learn** |
| ----- | --------- | ---------- | --------------------- |
| 1 | [978C — Letters](https://codeforces.com/problemset/problem/978/C) | 1000 | Prefix sums + `upper_bound` to map a global position to its segment. |
| 2 | [706B — Interesting drink](https://codeforces.com/problemset/problem/706/B) | 1100 | Sort + count elements less than or equal to each query. |
| 3 | [474B — Worms](https://codeforces.com/problemset/problem/474/B) | 1200 | Prefix sums + `lower_bound` to find the containing pile. |
| 4 | [600B — Queries about less or equal elements](https://codeforces.com/problemset/problem/600/B) | 1300 | Repeated rank/count queries with `upper_bound`. |
| 5 | [975C — Valhalla Siege](https://codeforces.com/problemset/problem/975/C) | 1400 | Prefix damage + first prefix crossing a threshold. |
| 6 | [91B — Queue](https://codeforces.com/problemset/problem/91/B) | 1500 | Find the rightmost qualifying position; combine ordered search with range information. |
| 7 | [978F — Mentors](https://codeforces.com/problemset/problem/978/F) | 1500 | Sorting + count strictly smaller values while handling equal values. |
| 8 | [1436C — Binary Search](https://codeforces.com/problemset/problem/1436/C) | 1500 | Simulate the binary-search path + combinatorics on valid permutations. |
| 9 | [75C — Modified GCD](https://codeforces.com/problemset/problem/75/C) | 1600 | Number theory + search among sorted divisors inside a query interval. |
| 10 | [940D — Alena And The Heater](https://codeforces.com/problemset/problem/940/D) | 1600 | Derive a valid interval from local constraints; reason about boundary updates. |
| 11 | [1006C — Three Parts of the Array](https://codeforces.com/problemset/problem/1006/C) | 1200 | Prefix/suffix sums + search for equal partition values. |
| 12 | [448D — Multiplication Table](https://codeforces.com/problemset/problem/448/D) | 1800 | K-th smallest in an implicit sorted matrix + count values `<= mid`. |

**What you should get from this section:** You should become comfortable selecting the correct boundary: first value `>= x`, first value `> x`, last valid position, or the k-th element. Pay attention to how prefix sums turn a position query into a search over cumulative values.

## **2. Monotonic predicates and introductory binary search on the answer**

13 problems

1100–1500

| **#** | **Problem** | **Rating** | **Concepts to learn** |
| ----- | --------- | ---------- | --------------------- |
| 13 | [1042A — Benches](https://codeforces.com/problemset/problem/1042/A) | 1100 | Feasibility of a candidate maximum after distributing additions. |
| 14 | [1011B — Planning The Expedition](https://codeforces.com/problemset/problem/1011/B) | 1200 | Maximum group size + frequency-based feasibility check. |
| 15 | [1873E — Building an Aquarium](https://codeforces.com/problemset/problem/1873/E) | 1100 | Maximum achievable height + monotonic water-cost check. |
| 16 | [1850E — Cardboard for Pictures](https://codeforces.com/problemset/problem/1850/E) | 1100 | Monotonic quadratic cost + safe bounds and integer arithmetic. |
| 17 | [1613C — Poisoned Dagger](https://codeforces.com/problemset/problem/1613/C) | 1200 | Minimum attack duration + total-damage feasibility. |
| 18 | [1352C — K-th Not Divisible by n](https://codeforces.com/problemset/problem/1352/C) | 1200 | K-th valid number / rank inversion; derive the count predicate. |
| 19 | [1907D — Jumping Through Segments](https://codeforces.com/problemset/problem/1907/D) | 1400 | Minimum jump radius + reachable-interval feasibility. |
| 20 | [1840D — Wooden Toy Festival](https://codeforces.com/problemset/problem/1840/D) | 1400 | Minimize maximum distance + greedy interval placement. |
| 21 | [1701C — Schedule Management](https://codeforces.com/problemset/problem/1701/C) | 1400 | Minimum completion time + greedy workload allocation. |
| 22 | [670D1 — Magic Powder - 1](https://codeforces.com/problemset/problem/670/D1) | 1400 | Maximum production + ingredient feasibility. |
| 23 | [670D2 — Magic Powder - 2](https://codeforces.com/problemset/problem/670/D2) | 1500 | Resource accounting + monotonic production check. |
| 24 | [604B — More Cowbell](https://codeforces.com/problemset/problem/604/B) | 1400 | Minimum box capacity + greedy pairing from both ends. |
| 25 | [812C — Sagheer and Nubian Market](https://codeforces.com/problemset/problem/812/C) | 1500 | Search the number selected + sort adjusted costs for feasibility. |

**What you should get from this section:** You should learn to convert an optimization question into a yes/no decision. For every candidate answer, define the feasibility check clearly and prove why feasibility changes in only one direction.

## **3. Greedy feasibility, resource allocation, and optimization**

13 problems

1500–2000

| **#** | **Problem** | **Rating** | **Concepts to learn** |
| ----- | --------- | ---------- | --------------------- |
| 26 | [760B — Frodo and pillows](https://codeforces.com/problemset/problem/760/B) | 1500 | Maximize a peak value + arithmetic-series feasibility. |
| 27 | [991C — Candies](https://codeforces.com/problemset/problem/991/C) | 1500 | Monotonic simulation; prove that a larger first removal cannot hurt. |
| 28 | [1610C — Keshi Is Throwing a Party](https://codeforces.com/problemset/problem/1610/C) | 1600 | Maximum feasible selection size + greedy ordering. |
| 29 | [1623C — Balanced Stone Heaps](https://codeforces.com/problemset/problem/1623/C) | 1600 | Maximize the minimum heap + reverse greedy resource transfer. |
| 30 | [371C — Hamburgers](https://codeforces.com/problemset/problem/371/C) | 1600 | Maximum production + multi-resource cost calculation. |
| 31 | [1041D — Glider](https://codeforces.com/problemset/problem/1041/D) | 1700 | Prefix gaps + maximum feasible interval; compare binary search with two pointers. |
| 32 | [1041C — Coffee Break](https://codeforces.com/problemset/problem/1041/C) | 1600 | Sorting + successor search / ordered-set scheduling. |
| 33 | [609D — Gadgets for Dollars and Pounds](https://codeforces.com/problemset/problem/609/D) | 1700 | Minimum day + cheapest exchange rates + greedy purchase feasibility. |
| 34 | [1251D — Salary Changing](https://codeforces.com/problemset/problem/1251/D) | 1900 | Maximize the median + sorted greedy feasibility under salary bounds. |
| 35 | [1370D — Odd-Even Subsequence](https://codeforces.com/problemset/problem/1370/D) | 2000 | Minimize a subsequence threshold + greedy construction under parity choices. |
| 36 | [1288D — Minimax Problem](https://codeforces.com/problemset/problem/1288/D) | 2000 | Maximize a minimum + binary search on the answer and bitmask pairing. |
| 37 | [535C — Tavas and Karafs](https://codeforces.com/problemset/problem/535/C) | 1900 | Arithmetic progression constraints + maximum feasible number of terms. |
| 38 | [483B — Friends and Presents](https://codeforces.com/problemset/problem/483/B) | 1800 | Minimum integer range + divisibility / LCM counting predicate. |

**What you should get from this section:** These problems strengthen nontrivial feasibility checks. Practice designing greedy checks, proving their correctness, handling resource constraints, and choosing safe search bounds.

## **4. Sorting, two pointers, windows, and range structures**

13 problems

1500–2000

| **#** | **Problem** | **Rating** | **Concepts to learn** |
| ----- | --------- | ---------- | --------------------- |
| 39 | [51C — Three Base Stations](https://codeforces.com/problemset/problem/51/C) | 1800 | Continuous radius search + greedy coverage of sorted points. |
| 40 | [954E — Water Taps](https://codeforces.com/problemset/problem/954/E) | 2000 | Sort by temperature + greedy balancing under a target average. |
| 41 | [954G — Castle Defense](https://codeforces.com/problemset/problem/954/G) | 2000 | Binary search on added defense + greedy range updates / difference array. |
| 42 | [965D — Single-use Stones](https://codeforces.com/problemset/problem/965/D) | 1900 | Capacity search + greedy flow across consecutive positions. |
| 43 | [580B — Kefa and Company](https://codeforces.com/problemset/problem/580/B) | 1500 | Sorting + maximum valid wealth window; compare lower-bound and two-pointer solutions. |
| 44 | [493C — Vasya and Basketball](https://codeforces.com/problemset/problem/493/C) | 1600 | Sort scores + boundary counting for multiple scoring rules. |
| 45 | [939C — Convenient For Everybody](https://codeforces.com/problemset/problem/939/C) | 1600 | Prefix sums + circular window boundaries. |
| 46 | [1166C — A Tale of Two Lands](https://codeforces.com/problemset/problem/1166/C) | 1500 | Absolute values + sorted pair counting with binary search / two pointers. |
| 47 | [1462E1 — Close Tuples (easy version)](https://codeforces.com/problemset/problem/1462/E1) | 1500 | Sorted combinations + binary search for the right boundary. |
| 48 | [1462E2 — Close Tuples (hard version)](https://codeforces.com/problemset/problem/1462/E2) | 1700 | Combinatorics + sorting + efficient boundary counting. |
| 49 | [487B — Strip](https://codeforces.com/problemset/problem/487/B) | 2000 | Binary search / two pointers + range min-max structure + DP. |
| 50 | [514D — R2D2 and Droid Army](https://codeforces.com/problemset/problem/514/D) | 2000 | Longest feasible window + range maximum queries / sparse table. |
| 51 | [527C — Glass Carving](https://codeforces.com/problemset/problem/527/C) | 1500 | Ordered cut positions + multiset maintenance of segment lengths. |

**What you should get from this section:** This section connects binary search with sorted data, two pointers, windows, prefix sums, and range-query structures. Learn when binary search is the simplest boundary finder and when a linear two-pointer scan is better.

## **5. Data structures, DP, hashing, bitmasks, and newer hybrid problems**

13 problems

1300–2000

| **#** | **Problem** | **Rating** | **Concepts to learn** |
| ----- | --------- | ---------- | --------------------- |
| 52 | [547B — Mike and Feet](https://codeforces.com/problemset/problem/547/B) | 1900 | Window minima + DSU / monotonic structure; reason about value-length boundaries. |
| 53 | [567C — Geometric Progression](https://codeforces.com/problemset/problem/567/C) | 1700 | Frequency maps + count valid previous/next values. |
| 54 | [474E — Pillars](https://codeforces.com/problemset/problem/474/E) | 2000 | DP + coordinate compression / ordered search over valid previous states. |
| 55 | [514C — Watto and Mechanism](https://codeforces.com/problemset/problem/514/C) | 2000 | String hashing + ordered candidate search / one-character mismatch handling. |
| 56 | [567D — One-Dimensional Battle Ships](https://codeforces.com/problemset/problem/567/D) | 1700 | Binary search over the first invalidating shot + segment counting. |
| 57 | [2290G2 — Lakeside Trail (Hard Version)](https://codeforces.com/problemset/problem/2290/G2) | 1900 | Binary search + DP/greedy feasibility on a circular structure. |
| 58 | [2290G1 — Lakeside Trail (Easy Version)](https://codeforces.com/problemset/problem/2290/G1) | 1700 | Build the feasibility intuition on the easier constraints. |
| 59 | [2259G — Index Removal](https://codeforces.com/problemset/problem/2259/G) | 1900 | Search combined with data-structure and counting invariants. |
| 60 | [2292E — Blush](https://codeforces.com/problemset/problem/2292/E) | 1700 | Bitmask / greedy feasibility + monotonic search. |
| 61 | [2295F — Monkey Jumps](https://codeforces.com/problemset/problem/2295/F) | 1900 | Graph/shortest-path reasoning combined with binary search and two pointers. |
| 62 | [2301C — Learning Bitwise Operations](https://codeforces.com/problemset/problem/2301/C) | 1300 | Bitmasks + divide-and-conquer reasoning with binary search. |
| 63 | [2300C — Between Neighbors](https://codeforces.com/problemset/problem/2300/C) | 1500 | Data structures + divide and conquer + ordered search. |
| 64 | [2285D — Reverse Partition](https://codeforces.com/problemset/problem/2285/D) | 1800 | Combinatorics + data structures + binary-search decisions. |

**What you should get from this section:** These are deliberate mixed-technique problems. Focus on how binary search interacts with DP states, hashing, bitmasks, graphs, DSU, trees, and data structures rather than treating each technique in isolation.

## **6. Interactive binary search and hidden information**

8 problems

1600–2000

| **#** | **Problem** | **Rating** | **Concepts to learn** |
| ----- | --------- | ---------- | --------------------- |
| 65 | [1019B — The hat](https://codeforces.com/problemset/problem/1019/B) | 2000 | Interactive binary search using a parity / opposite-position invariant. |
| 66 | [1010B — Rocket](https://codeforces.com/problemset/problem/1010/B) | 1800 | Interactive search with constrained feedback and query strategy. |
| 67 | [1479A — Searching Local Minimum](https://codeforces.com/problemset/problem/1479/A) | 1700 | Find a local minimum using neighboring comparisons. |
| 68 | [1520F1 — Guess the K-th Zero (easy version)](https://codeforces.com/problemset/problem/1520/F1) | 1600 | Interactive binary search + prefix count of zeros. |
| 69 | [1486C1 — Guessing the Greatest (easy version)](https://codeforces.com/problemset/problem/1486/C1) | 1600 | Interactive range search + hidden maximum reasoning. |
| 70 | [1486C2 — Guessing the Greatest (hard version)](https://codeforces.com/problemset/problem/1486/C2) | 1900 | Optimize the query strategy while preserving the hidden-maximum invariant. |
| 71 | [1698D — Fixed Point Guessing](https://codeforces.com/problemset/problem/1698/D) | 1600 | Parity invariant + interactive binary search. |
| 72 | [1103B — Game with modulo](https://codeforces.com/problemset/problem/1103/B) | 2000 | Interactive probing + exponential range expansion + binary search. |

**What you should get from this section:** Interactive problems require a query strategy, not just a normal binary search loop. Track the information each query reveals, preserve the invariant, and respect the query budget.

## **7. Continuous search, number theory, and tricky variants**

8 problems

1200–2000

| **#** | **Problem** | **Rating** | **Concepts to learn** |
| ----- | --------- | ---------- | --------------------- |
| 73 | [492B — Vanya and Lanterns](https://codeforces.com/problemset/problem/492/B) | 1200 | Minimum covering radius on a line; compare direct gap analysis with continuous search. |
| 74 | [492D — Vanya and Computer Game](https://codeforces.com/problemset/problem/492/D) | 1800 | Time-based event comparison + integer search / arithmetic reasoning. |
| 75 | [939E — Maximize!](https://codeforces.com/problemset/problem/939/E) | 1800 | Maintain an optimum under updates; binary search / unimodal structure and prefix reasoning. |
| 76 | [1010A — Fly](https://codeforces.com/problemset/problem/1010/A) | 1500 | Sequential fuel transformation + mathematical feasibility. |
| 77 | [780B — The Meeting Place Cannot Be Changed](https://codeforces.com/problemset/problem/780/B) | 1600 | Continuous binary search on time + intersection of reachable intervals. |
| 78 | [68B — Energy exchange](https://codeforces.com/problemset/problem/68/B) | 1600 | Floating-point binary search + conservation / feasibility check. |
| 79 | [1029F — Multicolored Markers](https://codeforces.com/problemset/problem/1029/F) | 2000 | Number theory + factor pairs + constrained dimension search. |
| 80 | [2146C — Wrong Binary Search](https://codeforces.com/problemset/problem/2146/C) | 1300 | Constructive reasoning about the exact path and constraints of binary search. |

## **How to approach each problem**

Use the same solving discipline throughout the sheet:

| **Step** | **Your task** |
| -------- | ------------- |
| 1 | Attempt independently for 25–40 minutes. |
| 2 | Write down a brute-force approach and its complexity. |
| 3 | Identify the ordered search space or monotonic condition. |
| 4 | Define the invariant or `check(mid)` precisely. |
| 5 | Prove why discarding one half is always safe. |
| 6 | Implement in C++ and analyze time and space complexity. |
| 7 | Record the reusable pattern in the relevant `Techniques/` file. |
| 8 | Re-solve after 2–3 days without looking at your previous code. |

