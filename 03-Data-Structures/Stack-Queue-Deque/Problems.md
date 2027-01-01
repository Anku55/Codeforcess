# **Codeforces Practice Sheet — Stack, Queue and Deque**

55 selected problems (54 with a listed Codeforces rating + 1 recent problem with rating not confirmed)

1000–2200+ rating

Codeforces

## **How this sheet is organized**

The sheet covers bracket matching, stack validation, monotonic stacks, stack-based reductions, queue simulation, topological sorting, BFS, 0–1 BFS, deque operations and monotonic deques.

**Important distinction:** BFS uses a queue as its frontier, but the main algorithmic topic is graph traversal. Monotonic stacks/deques are specialized patterns for maintaining nearest boundaries or window extrema. The sections keep these related ideas separate.

## **1. Bracket sequences, matching and stack validation**

12 problems

1000–2000

| **#** | **Problem** | **Rating** | **Concepts to learn** |
| ----- | --------- | ---------- | -------------------- |
| 1 | [26B — Regular Bracket Sequence](https://codeforces.com/problemset/problem/26/B) | 1000 | Greedy balance scan; minimum unmatched closing/opening brackets |
| 2 | [1374C — Move Brackets](https://codeforces.com/problemset/problem/1374/C) | 1000 | Prefix balance, unmatched closing brackets and minimum moves |
| 3 | [1095E — Almost Regular Bracket Sequence](https://codeforces.com/problemset/problem/1095/E) | 1600 | Prefix/suffix balance arrays and count positions whose flip makes the sequence regular |
| 4 | [5C — Longest Regular Bracket Sequence](https://codeforces.com/problemset/problem/5/C) | 1900 | Stack of indices / last invalid position; longest valid bracket substring and number of occurrences |
| 5 | [990C — Bracket Sequences Concatenation Problem](https://codeforces.com/problemset/problem/990/C) | 1700 | Reduce each sequence to total balance and minimum prefix; count compatible pairs |
| 6 | [380C — Sereja and Brackets](https://codeforces.com/problemset/problem/380/C) | 2000 | Segment-tree bracket monoid; matched pairs, unmatched opens/closes and range queries |
| 7 | [1097C — Yuhao and a Parenthesis](https://codeforces.com/problemset/problem/1097/C) | 1400 | Normalize bracket strings by balance; count compatible prefix/suffix classes |
| 8 | [1153C — Serval and Parenthesis Sequence](https://codeforces.com/problemset/problem/1153/C) | 1400 | Construct a regular bracket sequence while preserving fixed positions and prefix validity |
| 9 | [1709C — Recover an RBS](https://codeforces.com/problemset/problem/1709/C) | 1500 | Prefix-balance constraints, determine forced bracket assignments and validate uniqueness |
| 10 | [1837D — Bracket Coloring](https://codeforces.com/problemset/problem/1837/D) | 1400 | Split a bracket sequence into one or two regular subsequences using prefix balance |
| 11 | [1861C — Queries for the Array](https://codeforces.com/problemset/problem/1861/C) | 1700 | Validate a stack-like append/pop history with sortedness assertions |
| 12 | [1428C — ABBB](https://codeforces.com/problemset/problem/1428/C) | 1200 | Stack-style cancellation of adjacent patterns and greedy reduction |

**What you should get from this section:** Understand what information is stored, which end is updated, and what invariant allows an element to be pushed, popped, removed or permanently discarded.

## **2. Monotonic stack: next greater/smaller and nearest boundaries**

8 problems

1100–2100

| **#** | **Problem** | **Rating** | **Concepts to learn** |
| ----- | --------- | ---------- | -------------------- |
| 13 | [1862C — Flower City Fence](https://codeforces.com/problemset/problem/1862/C) | 1100 | Validate a histogram-like sequence using monotonic boundary structure |
| 14 | [547B — Mike and Feet](https://codeforces.com/problemset/problem/547/B) | 1900 | Previous/next smaller element; maximum of minimums for every window length |
| 15 | [1313C1 — Skyscrapers (easy version)](https://codeforces.com/problemset/problem/1313/C1) | 1500 | Build the maximum mountain profile by propagating prefix/suffix minima |
| 16 | [1313C2 — Skyscrapers (hard version)](https://codeforces.com/problemset/problem/1313/C2) | 1900 | Monotonic stack / prefix-suffix DP to optimize a mountain profile in linear time |
| 17 | [1691D — Max GEQ Sum](https://codeforces.com/problemset/problem/1691/D) | 1800 | Previous/next greater boundaries with prefix sums to detect a violating subarray |
| 18 | [777E — Hanoi Factory](https://codeforces.com/problemset/problem/777/E) | 1900 | Sort intervals/cylinders and use a monotonic stack or DP to find the best nesting chain |
| 19 | [1913D — Array Collapse](https://codeforces.com/problemset/problem/1913/D) | 2100 | Monotonic stack for next smaller positions, combined with prefix DP |
| 20 | [1827B — Range Sorting](https://codeforces.com/problemset/problem/1827/B) | 2000 | Count subarrays affected by sorting; exploit monotonic boundaries and combinatorial counting |

**What you should get from this section:** Understand what information is stored, which end is updated, and what invariant allows an element to be pushed, popped, removed or permanently discarded.

## **3. Stack-based transformations, parsing and sequence reduction**

5 problems

1100–1800

| **#** | **Problem** | **Rating** | **Concepts to learn** |
| ----- | --------- | ---------- | -------------------- |
| 21 | [1730C — Minimum Notation](https://codeforces.com/problemset/problem/1730/C) | 1400 | Monotonic digit stack; transform popped digits and construct the minimum string |
| 22 | [1660C — Get an Even String](https://codeforces.com/problemset/problem/1660/C) | 1200 | Greedy pair detection and deletion; stack interpretation of retained equal pairs |
| 23 | [1675E — Replace With the Previous, Minimize](https://codeforces.com/problemset/problem/1675/E) | 1400 | Greedy character-range reduction and monotonic transformation |
| 24 | [1905C — Largest Subsequence](https://codeforces.com/problemset/problem/1905/C) | 1500 | Suffix maximum scan and greedy deletion; stack-like monotonic filtering |
| 25 | [1263E — Editor](https://codeforces.com/problemset/problem/1263/E) | 2100 | Dynamic bracket-prefix balances; maintain global minimum/maximum prefix using a segment tree |

**What you should get from this section:** Understand what information is stored, which end is updated, and what invariant allows an element to be pushed, popped, removed or permanently discarded.

## **4. Queue simulation, event processing and topological ordering**

8 problems

1200–1900

| **#** | **Problem** | **Rating** | **Concepts to learn** |
| ----- | --------- | ---------- | -------------------- |
| 26 | [545D — Queue](https://codeforces.com/problemset/problem/545/D) | 1300 | Sort service times and greedily count customers served before their wait limit |
| 27 | [91B — Queue](https://codeforces.com/problemset/problem/91/B) | 1500 | For each position, find the nearest later smaller element; monotonic stack / segment-tree alternative |
| 28 | [1795C — Tea Tasting](https://codeforces.com/problemset/problem/1795/C) | 1400 | Difference events and prefix accumulation; simulate each tea's consecutive tasters without a literal queue |
| 29 | [1872F — Selling a Menagerie](https://codeforces.com/problemset/problem/1872/F) | 1800 | Kahn topological sorting with a queue; process indegree-zero vertices and then cycles |
| 30 | [1922D — Berserk Monsters](https://codeforces.com/problemset/problem/1922/D) | 1900 | Queue-based elimination in rounds; maintain only neighbors affected by deletions |
| 31 | [1705B — Mark the Dust Sweeps](https://codeforces.com/problemset/problem/1705/B) | 1200 | Greedy sweep of nonzero positions; accumulate operations as a queue-like left-to-right process |
| 32 | [1955C — Inhabitant of the Deep Sea](https://codeforces.com/problemset/problem/1955/C) | 1300 | Two-ended consumption simulation; process attacks from the front/back efficiently |
| 33 | [1832C — Contrast Value](https://codeforces.com/problemset/problem/1832/C) | 1100 | Compress consecutive monotonic runs; process from both ends and remove redundant interior values |

**What you should get from this section:** Understand what information is stored, which end is updated, and what invariant allows an element to be pushed, popped, removed or permanently discarded.

## **5. Queue in graph traversal: BFS, multi-source BFS and 0–1 BFS**

9 problems

1100–2200

| **#** | **Problem** | **Rating** | **Concepts to learn** |
| ----- | --------- | ---------- | -------------------- |
| 34 | [520B — Two Buttons](https://codeforces.com/problemset/problem/520/B) | 1400 | Shortest operations with BFS; state graph and visited-distance queue |
| 35 | [1272E — Nearest Opposite Parity](https://codeforces.com/problemset/problem/1272/E) | 1800 | Multi-source BFS from both parity classes; reverse edges and shortest distance |
| 36 | [601A — The Two Routes](https://codeforces.com/problemset/problem/601/A) | 1700 | Run BFS on the original graph or its complement depending on direct connectivity |
| 37 | [115A — Party](https://codeforces.com/problemset/problem/115/A) | 1500 | BFS/level computation on a parent forest; queue-based longest chain |
| 38 | [173B — Chamber of Secrets](https://codeforces.com/problemset/problem/173/B) | 1700 | 0–1 BFS with a deque; zero-cost and unit-cost transitions |
| 39 | [1063B — Labyrinth](https://codeforces.com/problemset/problem/1063/B) | 1800 | 0–1 BFS / deque formulation for left-right movement costs in a grid |
| 40 | [1829E — The Lakes](https://codeforces.com/problemset/problem/1829/E) | 1100 | Flood fill with BFS queue; connected-component aggregation on a grid |
| 41 | [59E — Shortest Path](https://codeforces.com/problemset/problem/59/E) | 2200 | BFS over expanded states that remember the last two vertices; forbidden triples |
| 42 | [510C — Fox And Names](https://codeforces.com/problemset/problem/510/C) | 1800 | Build precedence edges between adjacent words, then use Kahn's topological sort with a queue |

**What you should get from this section:** Understand what information is stored, which end is updated, and what invariant allows an element to be pushed, popped, removed or permanently discarded.

## **6. Deque operations, two-ended processing and construction**

7 problems

1000–1700

| **#** | **Problem** | **Rating** | **Concepts to learn** |
| ----- | --------- | ---------- | -------------------- |
| 43 | [1579E1 — Permutation Minimization by Deque](https://codeforces.com/problemset/problem/1579/E1) | 1000 | Insert each value at the front or back to obtain the lexicographically smallest deque |
| 44 | [1579E2 — Array Optimization by Deque](https://codeforces.com/problemset/problem/1579/E2) | 1700 | Choose front/back insertion to minimize inversions; count smaller/greater previous values |
| 45 | [1179A — Valeriy and Deque](https://codeforces.com/problemset/problem/1179/A) | 1500 | Simulate deque operations until the maximum reaches the front, then answer queries by periodicity |
| 46 | [1793C — Dora and Search](https://codeforces.com/problemset/problem/1793/C) | 1200 | Repeatedly remove the current minimum or maximum from either end |
| 47 | [1792C — Min Max Sort](https://codeforces.com/problemset/problem/1792/C) | 1200 | Track whether the smallest/largest remaining values are at the two ends; shrink the deque interval |
| 48 | [1833D — Flipper](https://codeforces.com/problemset/problem/1833/D) | 1600 | Choose a segment and reverse/rotate its effect using prefix/suffix maxima and deque-like endpoint reasoning |
| 49 | [2266H — Deque Malfunction](https://codeforces.com/problemset/problem/2266/H) | Recent contest | Recent deque construction with front/back insertion, endpoint deletion and arbitrary-position malfunction operations |

**What you should get from this section:** Understand what information is stored, which end is updated, and what invariant allows an element to be pushed, popped, removed or permanently discarded.

## **7. Monotonic deque and sliding-window extrema**

6 problems

1200–1700

| **#** | **Problem** | **Rating** | **Concepts to learn** |
| ----- | --------- | ---------- | -------------------- |
| 50 | [602B — Approximating a Constant Range](https://codeforces.com/problemset/problem/602/B) | 1400 | Maintain window minimum and maximum with two monotonic deques |
| 51 | [279B — Books](https://codeforces.com/problemset/problem/279/B) | 1400 | Variable-size window with a queue/two pointers; maintain the longest affordable consecutive segment |
| 52 | [1041D — Glider](https://codeforces.com/problemset/problem/1041/D) | 1700 | Sorted intervals, moving window and a fixed total gap budget |
| 53 | [660C — Hard Process](https://codeforces.com/problemset/problem/660/C) | 1600 | Longest binary window with at most k zero replacements; window state and boundary movement |
| 54 | [616D — Longest k-Good Segment](https://codeforces.com/problemset/problem/616/D) | 1600 | Frequency-map window with at most k distinct values; grow and shrink a valid interval |
| 55 | [701C — They Are Everywhere](https://codeforces.com/problemset/problem/701/C) | 1500 | Minimum window containing every distinct character; frequency counts and queue-like window maintenance |

**What you should get from this section:** Understand what information is stored, which end is updated, and what invariant allows an element to be pushed, popped, removed or permanently discarded.

## **Suggested solving progression**

Follow the sections in order. Learn basic stack invariants before monotonic stacks; learn ordinary BFS before 0–1 BFS; then move to deque and window structures.

## **Your Stack, Queue and Deque completion plan**

1. **Stage 1 — Problems 1–12**

   Bracket matching, prefix balance, stack validation and regular bracket sequence construction.

   Learn to maintain unmatched opens/closes and identify invalid prefixes.
2. **Stage 2 — Problems 13–20**

   Monotonic stacks, nearest smaller/greater elements and range contributions.

   Learn why popping an element is safe and how each element is pushed/popped at most once.
3. **Stage 3 — Problems 21–25**

   Stack-based transformations, parsing, reductions and dynamic prefix constraints.

   Learn when a stack is the right model and when a segment tree is required.
4. **Stage 4 — Problems 26–33**

   Queue simulation, event processing, topological sorting and elimination rounds.

   Learn FIFO processing, indegree updates and how to process only affected neighbors.
5. **Stage 5 — Problems 34–42**

   BFS, multi-source BFS, 0–1 BFS and expanded graph states.

   Learn why FIFO order works for unit edges and why a deque is needed for 0/1 edge weights.
6. **Stage 6 — Problems 43–49**

   Deque operations, endpoint removal, front/back insertion and two-ended greedy processing.

   Learn when to simulate a deque directly and when periodicity or interval-shrinking avoids simulation.
7. **Stage 7 — Problems 50–55**

   Monotonic deque and sliding-window extrema.

   Learn to maintain candidates in increasing/decreasing order and discard dominated elements.

## **How to approach each problem**

| **Step** | **Your task** |
| -------- | ------------- |
| 1 | Decide whether the operations are LIFO (stack), FIFO (queue), both ends (deque), or ordered by a monotonic key. |
| 2 | Define exactly what each stored index/value represents. |
| 3 | State the invariant before and after each push/pop. |
| 4 | For monotonic structures, explain why a popped element can never become useful again. |
| 5 | For BFS, prove the order in which states are finalized; for 0–1 BFS, push zero-cost transitions to the front and unit-cost transitions to the back. |
| 6 | Check duplicates, empty structures, single-element inputs and equal priorities. |
| 7 | Implement in C++ and analyze amortized complexity, not just per-operation complexity. |
| 8 | Re-solve after 2–3 days without seeing your code. |

## **Core patterns to recognize**

- **Bracket matching:** stack of opening positions or prefix-balance tracking.
- **Bracket concatenation:** total balance and minimum prefix as a compact sequence summary.
- **Stack simulation:** LIFO state, undoing the latest operation and validating histories.
- **Monotonic increasing/decreasing stack:** next greater/smaller element and nearest boundary queries.
- **Contribution counting:** assign each subarray to its minimum/maximum using previous/next smaller/greater boundaries.
- **Stack-based transformation:** cancel adjacent patterns, process digits or build a lexicographically optimal result.
- **Queue simulation:** process requests/events in arrival order.
- **Topological queue:** Kahn's algorithm; enqueue vertices when indegree becomes zero.
- **BFS queue:** shortest paths in unweighted graphs, grids and implicit state graphs.
- **Multi-source BFS:** initialize the queue with every valid source before expanding.
- **0–1 BFS:** deque with front/back insertion for edge weights 0 and 1.
- **Deque construction:** insertion and deletion at both ends; exploit periodic behavior when operations repeat.
- **Monotonic deque:** sliding-window minimum/maximum in amortized O(1) per element.
- **Queue/deque + greedy:** process the earliest, cheapest, largest or currently affected event.
- **Queue + graph/DP:** use a queue to schedule states whose dependencies have become satisfied.

## **C++ implementation checklist**

- `stack<T>` exposes `top`, `push` and `pop`; it does not support random access.
- `queue<T>` exposes `front`, `push` and `pop`; it follows FIFO order.
- `deque<T>` supports `push_front`, `push_back`, `pop_front` and `pop_back`.
- For monotonic stacks, store indices when boundaries or distances are needed.
- For monotonic deques, remove expired indices from the front and dominated candidates from the back.
- In BFS, mark a state visited when enqueuing it to avoid duplicate queue entries.
- In 0–1 BFS, use distance relaxation; do not treat it as ordinary visited-once BFS without checking the weight conditions.
- For large inputs, prefer iterative traversal when recursion depth may overflow the call stack.


