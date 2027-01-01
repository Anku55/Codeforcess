# **Codeforces Practice Sheet — Backtracking and Exhaustive Search**

20 unique problems

1000–1800 rating

Codeforces

## **1. Recursive decision trees and state-space search**

6 problems

1000–1700

| **#** | **Problem** | **Rating** | **Concepts to learn** |
| ----- | --------- | ---------- | -------------------- |
| 1 | [122A — Lucky Division](https://codeforces.com/problemset/problem/122/A) | 1000 | Generate candidate lucky numbers recursively; bounded search over digit choices |
| 2 | [727A — Transformation: from A to B](https://codeforces.com/problemset/problem/727/A) | 1000 | Recursive state transformation, reverse-search reasoning and path reconstruction |
| 3 | [1829D — Gold Rush](https://codeforces.com/problemset/problem/1829/D) | 1000 | Recursive branching, reachability, pruning impossible states and memoization |
| 4 | [1097B — Petr and a Combination Lock](https://codeforces.com/problemset/problem/1097/B) | 1200 | Binary decisions (+/-), exhaustive state exploration and bitmask/DP alternative |
| 5 | [476B — Dreamoon and WiFi](https://codeforces.com/problemset/problem/476/B) | 1300 | Enumerate unknown moves, recursive choice generation and probability counting |
| 6 | [339C — Xenia and Weights](https://codeforces.com/problemset/problem/339/C) | 1700 | Build a sequence under local constraints; DFS/backtracking with state memoization |

**What you should get from this section:** Learn how to represent a search state, enumerate only legal next choices, reject invalid branches early, and restore state correctly before exploring another branch.

## **2. Subset generation, combination search and pruning**

4 problems

1100–1800

| **#** | **Problem** | **Rating** | **Concepts to learn** |
| ----- | --------- | ---------- | -------------------- |
| 7 | [535B — Tavas and SaDDas](https://codeforces.com/problemset/problem/535/B) | 1100 | Binary representation of choices, enumerate lucky-number states and rank them |
| 8 | [550B — Preparing Olympiad](https://codeforces.com/problemset/problem/550/B) | 1400 | Enumerate subsets, maintain sum/min/max and prune invalid combinations |
| 9 | [105B — Dark Assembly](https://codeforces.com/problemset/problem/105/B) | 1800 | Enumerate resource distributions, probability states and optimization over choices |
| 10 | [888E — Maximum Subsequence](https://codeforces.com/problemset/problem/888/E) | 1800 | Subset enumeration, meet-in-the-middle, sorting and binary search |

**What you should get from this section:** Learn how to represent a search state, enumerate only legal next choices, reject invalid branches early, and restore state correctly before exploring another branch.

## **3. Permutation generation and exhaustive arrangements**

4 problems

1000–1800

| **#** | **Problem** | **Rating** | **Concepts to learn** |
| ----- | --------- | ---------- | -------------------- |
| 11 | [479A — Expression](https://codeforces.com/problemset/problem/479/A) | 1000 | Enumerate operator and parenthesization choices; compare all valid expressions |
| 12 | [431B — Shower Line](https://codeforces.com/problemset/problem/431/B) | 1200 | Generate all permutations of a small set and evaluate an ordering objective |
| 13 | [908B — New Year and Buggy Bot](https://codeforces.com/problemset/problem/908/B) | 1200 | Enumerate all 4! mappings, simulate each candidate and validate the destination |
| 14 | [124B — Permutations](https://codeforces.com/problemset/problem/124/B) | 1400 | Generate digit permutations, evaluate each arrangement and minimize a range |

**What you should get from this section:** Learn how to represent a search state, enumerate only legal next choices, reject invalid branches early, and restore state correctly before exploring another branch.

## **4. Game states, validity checking and constrained search**

2 problems

1300–1800

| **#** | **Problem** | **Rating** | **Concepts to learn** |
| ----- | --------- | ---------- | -------------------- |
| 15 | [96B — Lucky Numbers (easy)](https://codeforces.com/problemset/problem/96/B) | 1300 | Generate valid digit sequences, enforce equal digit counts and find the first feasible candidate |
| 16 | [3C — Tic-tac-toe](https://codeforces.com/problemset/problem/3/C) | 1800 | Game-state reachability, legal move order and validation of terminal states |

**What you should get from this section:** Learn how to represent a search state, enumerate only legal next choices, reject invalid branches early, and restore state correctly before exploring another branch.

## **5. Recursive generation and divide-and-conquer**

4 problems

1300–1700

| **#** | **Problem** | **Rating** | **Concepts to learn** |
| ----- | --------- | ---------- | -------------------- |
| 17 | [121A — Lucky Sum](https://codeforces.com/problemset/problem/121/A) | 1100 | Generate lucky-number boundaries and aggregate contributions over an interval |
| 18 | [1490D — Permutation Transformation](https://codeforces.com/problemset/problem/1490/D) | 1200 | Recursive decomposition by maximum element; build a Cartesian-style tree |
| 19 | [1741D — Masha and a Beautiful Tree](https://codeforces.com/problemset/problem/1741/D) | 1300 | Recursive divide-and-conquer, validate subtree ranges and combine child results |
| 20 | [873D — Merge Sort](https://codeforces.com/problemset/problem/873/D) | 1800 | Recursive construction, control recursion-tree shape and build a valid permutation |

**What you should get from this section:** Learn how to represent a search state, enumerate only legal next choices, reject invalid branches early, and restore state correctly before exploring another branch.

## **Suggested solving progression**

Solve the problems in order. The objective is to understand when exhaustive search is feasible, how to structure a recursive search, and when pruning, memoization or meet-in-the-middle is needed.

## **Your Backtracking completion plan**

1. **Stage 1 — Problems 1–6**

   Recursive choices, branching states, base cases and state memoization.

   Master the choose → explore → undo structure.
2. **Stage 2 — Problems 7–10**

   Subset enumeration, bitmasks, pruning and meet-in-the-middle.

   Learn to control an exponential search space.
3. **Stage 3 — Problems 11–14**

   Permutations, operation choices and exhaustive candidate evaluation.

   Learn to generate every distinct candidate exactly once.
4. **Stage 4 — Problems 15–16**

   Digit constraints and game-state validity.

   Learn to enforce constraints while building or validating a state.
5. **Stage 5 — Problems 17–20**

   Recursive generation and divide-and-conquer construction.

   Recognize the difference between backtracking and other recursive paradigms.

## **How to approach each problem**

| **Step** | **Your task** |
| -------- | ------------- |
| 1 | Define the state: what information uniquely describes the current partial solution? |
| 2 | List the legal choices available from that state. |
| 3 | Define the base case and the success/failure condition. |
| 4 | Make a choice, recurse, and undo the choice before exploring the next branch. |
| 5 | Add pruning only when you can prove a branch cannot lead to a valid or better answer. |
| 6 | Check whether repeated states justify memoization or whether the search should use bitmasks / meet-in-the-middle. |
| 7 | Analyze the worst-case number of states and transitions. |
| 8 | Re-solve after 2–3 days without seeing your code. |

## **Core backtracking patterns to recognize**

- **Decision enumeration:** choose one of several options at each index (for example, + or -).
- **Subset generation:** include or exclude each element; represent selected elements with a bitmask when useful.
- **Permutation generation:** choose an unused element at each depth and restore the used-state afterward.
- **Combination generation:** generate selections in increasing index order to avoid duplicate orderings.
- **Constraint-based search:** reject a partial candidate as soon as it violates a necessary condition.
- **Path / sequence construction:** extend a partial path while maintaining constraints between consecutive choices.
- **Game-state search:** explore legal moves and verify reachable or winning states.
- **Memoized search:** cache results when different paths reach the same state.
- **Meet in the middle:** split the decision set, enumerate both halves and combine their results.
- **Recursive divide and conquer:** split a problem into smaller independent pieces; this is related to recursive search but is not automatically backtracking.

