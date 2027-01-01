# **Codeforces Practice Sheet — Advanced String Algorithms**

40 unique Codeforces-platform problems

Rating range: 1800–3500+ (plus one unrated Codeforces Gym problem)

Target folder: `06-Strings/Advance-Algorithms/`

## **Scope and curation notes**

This sheet focuses on advanced string algorithms and structures: Manacher, suffix arrays/LCP, suffix automata, Aho-Corasick, advanced string DP, automata, dynamic/compressed string structures, Eertree, Lyndon factorization, border trees, square-root length batching and run enumeration.

**No basic-only tasks:** the list excludes ordinary ad-hoc string processing and problems that are only standard KMP, Z-function or static rolling-hash exercises.

**Category availability is uneven:** several specialized techniques have very few Codeforces tasks. The Eertree, Lyndon, square-root-length and run-enumeration categories are intentionally shorter rather than padded with unrelated problems.

**40-count note:** there are 39 rated Codeforces contest problems and one unrated Codeforces Gym problem (`103652J`) for run enumeration. `1621I` is an integer-sequence problem, included because it directly demonstrates Lyndon/minimum-suffix decomposition over a general ordered alphabet; it is flagged in its explanation.

## **9. Manacher's Algorithm**

3 problems

2400–2900

| **#** | **Problem** | **Rating** | **Why it fits this sub-topic** |
| ----- | --------- | ---------- | ------------------------------ |
| 1 | [1080E — Sonya and Matrix Beauty](https://codeforces.com/problemset/problem/1080/E) | 2400 | Encode each column-pair condition as a parity state and use Manacher-style palindrome radii to count valid centered horizontal ranges efficiently. |
| 2 | [1827C — Palindrome Partition](https://codeforces.com/problemset/problem/1827/C) | 2600 | Use Manacher's even-palindrome radii to identify the valid even-palindrome blocks, then count the greedy maximal partitions. |
| 3 | [17E — Palisection](https://codeforces.com/problemset/problem/17/E) | 2900 | Compute odd/even palindrome radii in linear time and combine occurrence counts to count intersecting palindrome pairs. |

**What you should get from this section:** Understand the core data structure or recurrence, know the invariant represented by its states/links, and be able to explain why the chosen representation achieves the required complexity.

## **10. Suffix Array and LCP**

3 problems

2100–2600

| **#** | **Problem** | **Rating** | **Why it fits this sub-topic** |
| ----- | --------- | ---------- | ------------------------------ |
| 4 | [128B — String](https://codeforces.com/problemset/problem/128/B) | 2100 | Build the suffix array and LCP information to enumerate distinct substrings in lexicographic order and select the k-th one. |
| 5 | [123D — String](https://codeforces.com/problemset/problem/123/D) | 2300 | Use suffix ordering and LCP intervals to aggregate each substring's occurrence count and its contribution to the answer. |
| 6 | [653F — Paper task](https://codeforces.com/problemset/problem/653/F) | 2600 | Use suffix array/LCP grouping for distinct correct-bracket substrings while respecting the bracket-balance constraints. |

**What you should get from this section:** Understand the core data structure or recurrence, know the invariant represented by its states/links, and be able to explain why the chosen representation achieves the required complexity.

## **11. Suffix Automaton (SAM)**

5 problems

2400–3300

| **#** | **Problem** | **Rating** | **Why it fits this sub-topic** |
| ----- | --------- | ---------- | ------------------------------ |
| 7 | [873F — Forbidden Indices](https://codeforces.com/problemset/problem/873/F) | 2400 | Use SAM end-position equivalence classes and occurrence information to maximize the contribution of substrings whose starts are not forbidden. |
| 8 | [1780G — Delicious Dessert](https://codeforces.com/problemset/problem/1780/G) | 2400 | A suffix-automaton solution groups substrings by endpos-equivalence class and uses occurrence information to count qualifying substrings. |
| 9 | [235C — Cyclical Quest](https://codeforces.com/problemset/problem/235/C) | 2700 | Build a SAM for the text and walk every query's cyclic rotations through its transitions while aggregating occurrence counts. |
| 10 | [666E — Forensic Examination](https://codeforces.com/problemset/problem/666/E) | 3100 | Build a SAM for the base text and attach range-query structures to endpos sets to find the most frequent occurrence in a selected document range. |
| 11 | [700E — Cool Slogans](https://codeforces.com/problemset/problem/700/E) | 3300 | Use SAM states and suffix-link structure to reason about repeated substrings and optimize a chain of increasingly frequent slogans. |

**What you should get from this section:** Understand the core data structure or recurrence, know the invariant represented by its states/links, and be able to explain why the chosen representation achieves the required complexity.

## **12. Aho-Corasick Algorithm**

4 problems

2400–2800

| **#** | **Problem** | **Rating** | **Why it fits this sub-topic** |
| ----- | --------- | ---------- | ------------------------------ |
| 12 | [1202E — You Are Given Some Strings...](https://codeforces.com/problemset/problem/1202/E) | 2400 | Build Aho-Corasick automata for the pattern dictionary and its reverse, then combine prefix/suffix match counts with DP-style accumulation. |
| 13 | [710F — String Set Queries](https://codeforces.com/problemset/problem/710/F) | 2400 | Maintain a dynamic dictionary of patterns using logarithmic rebuilding of Aho-Corasick automatons for insertion, deletion and text matching. |
| 14 | [86C — Genetic Engineering](https://codeforces.com/problemset/problem/86/C) | 2500 | Build failure links for all forbidden/required fragments and run DP over the text position and Aho-Corasick state. |
| 15 | [163E — e-Government](https://codeforces.com/problemset/problem/163/E) | 2800 | Use the Aho-Corasick failure-link tree with Euler-tour/Fenwick processing to activate patterns and count their occurrences dynamically. |

**What you should get from this section:** Understand the core data structure or recurrence, know the invariant represented by its states/links, and be able to explain why the chosen representation achieves the required complexity.

## **13. String Dynamic Programming**

9 problems

1800–2500

| **#** | **Problem** | **Rating** | **Why it fits this sub-topic** |
| ----- | --------- | ---------- | ------------------------------ |
| 16 | [163A — Substring and Subsequence](https://codeforces.com/problemset/problem/163/A) | 1800 | Use a two-dimensional DP to count ways one string can be matched as a subsequence while tracking the current position in the other string. |
| 17 | [835D — Palindromic characteristics](https://codeforces.com/problemset/problem/835/D) | 1900 | Use interval DP to classify every palindromic substring recursively and aggregate how many substrings have each palindromic characteristic. |
| 18 | [494B — Obsessive String](https://codeforces.com/problemset/problem/494/B) | 2000 | Combine pattern-occurrence detection with DP over text prefixes to count substrings containing the pattern under the required non-overlap condition. |
| 19 | [611D — New Year and Ancient Prophecy](https://codeforces.com/problemset/problem/611/D) | 2000 | Use prefix DP over digit-string partitions and efficient substring comparison/LCP information to enforce the no-leading-zero and nondecreasing constraints. |
| 20 | [1729G — Cut Substrings](https://codeforces.com/problemset/problem/1729/G) | 2100 | Use pattern occurrences as candidate intervals and DP to minimize the number of cuts while counting optimal ways. |
| 21 | [1303E — Erase Subsequences](https://codeforces.com/problemset/problem/1303/E) | 2200 | Use DP over a split of the target string and matched-prefix lengths to test whether it can be formed by two subsequences of the source. |
| 22 | [808G — Anthem of Berland](https://codeforces.com/problemset/problem/808/G) | 2400 | Run DP over positions and KMP-automaton states to maximize the number of pattern matches when wildcard characters may be replaced. |
| 23 | [825F — String Compression](https://codeforces.com/problemset/problem/825/F) | 2400 | Use interval/partition DP together with periodic-block matching to find the minimum encoded length of the string. |
| 24 | [1051E — Vasya and Big Integers](https://codeforces.com/problemset/problem/1051/E) | 2500 | Use prefix DP with fast digit-substring comparisons and range accumulation to count partitions into integers bounded by the given big-integer interval. |

**What you should get from this section:** Understand the core data structure or recurrence, know the invariant represented by its states/links, and be able to explain why the chosen representation achieves the required complexity.

## **19. String Automata**

4 problems

1900–2300

| **#** | **Problem** | **Rating** | **Why it fits this sub-topic** |
| ----- | --------- | ---------- | ------------------------------ |
| 25 | [455B — A Lot of Games](https://codeforces.com/problemset/problem/455/B) | 1900 | Insert dictionary words into a trie and compute winning/losing states on the resulting prefix game automaton. |
| 26 | [633C — Spy Syndrome 2](https://codeforces.com/problemset/problem/633/C) | 1900 | Build a trie of dictionary words and run DP over text positions to recover a valid sequence of dictionary matches. |
| 27 | [514C — Watto and Mechanism](https://codeforces.com/problemset/problem/514/C) | 2000 | Traverse a trie while tracking whether exactly one character has differed, implementing a finite-state search over dictionary prefixes. |
| 28 | [1476E — Pattern Matching](https://codeforces.com/problemset/problem/1476/E) | 2300 | Build a trie-like structure for wildcard patterns, derive precedence constraints from matching strings and topologically order the automaton-compatible patterns. |

**What you should get from this section:** Understand the core data structure or recurrence, know the invariant represented by its states/links, and be able to explain why the chosen representation achieves the required complexity.

## **20. Advanced and Dynamic String Data Structures**

4 problems

2100–2500

| **#** | **Problem** | **Rating** | **Why it fits this sub-topic** |
| ----- | --------- | ---------- | ------------------------------ |
| 29 | [1538E — Funny Substrings](https://codeforces.com/problemset/problem/1538/E) | 2100 | Maintain a compact concatenation summary containing total occurrences and boundary fragments, so assignments and string concatenations compose like a monoid. |
| 30 | [2041I — Auto Complete](https://codeforces.com/problemset/problem/2041/I) | 2300 | Maintain a changing dictionary and an editable text buffer with trie/string-query structures to support insert, delete, append and backspace operations. |
| 31 | [580E — Kefa and Watch](https://codeforces.com/problemset/problem/580/E) | 2500 | Maintain position-weighted polynomial hashes in a lazy segment tree to support substring updates and period/equality-style range queries. |
| 32 | [1320D — Reachable Strings](https://codeforces.com/problemset/problem/1320/D) | 2500 | Answer many substring-equivalence queries using preprocessed range invariants and substring fingerprints; this is a static range-query example, not a point-update problem. |

**What you should get from this section:** Understand the core data structure or recurrence, know the invariant represented by its states/links, and be able to explain why the chosen representation achieves the required complexity.

## **26. Palindromic Tree (Eertree)**

1 problem

2900–2900

| **#** | **Problem** | **Rating** | **Why it fits this sub-topic** |
| ----- | --------- | ---------- | ------------------------------ |
| 33 | [932G — Palindrome Partition](https://codeforces.com/problemset/problem/932/G) | 2900 | Build an Eertree on the interleaved string and use series links over palindromic suffixes to count symmetric even-piece partitions efficiently. |

**What you should get from this section:** Understand the core data structure or recurrence, know the invariant represented by its states/links, and be able to explain why the chosen representation achieves the required complexity.

## **27. Lyndon Factorization (Duval’s Algorithm) & Booth’s Algorithm**

2 problems

3100–3500

| **#** | **Problem** | **Rating** | **Why it fits this sub-topic** |
| ----- | --------- | ---------- | ------------------------------ |
| 34 | [594E — Cutting the Line](https://codeforces.com/problemset/problem/594/E) | 3100 | Use Lyndon factorization to characterize the optimal partition boundaries and construct the lexicographically smallest result after reversing selected pieces. |
| 35 | [1621I — Two Sequences](https://codeforces.com/problemset/problem/1621/I) | 3500 | Use minimum-suffix/Lyndon-style decomposition over an ordered integer alphabet to process lexicographically smallest subarrays; note that the input is an integer sequence rather than a character string. |

**What you should get from this section:** Understand the core data structure or recurrence, know the invariant represented by its states/links, and be able to explain why the chosen representation achieves the required complexity.

## **28. Prefix Tree / Border Tree (KMP Failure Tree)**

3 problems

2000–2200

| **#** | **Problem** | **Rating** | **Why it fits this sub-topic** |
| ----- | --------- | ---------- | ------------------------------ |
| 36 | [432D — Prefixes and Suffixes](https://codeforces.com/problemset/problem/432/D) | 2000 | Build the prefix-function failure tree and aggregate occurrence counts over each border's subtree to report every prefix that is also a suffix. |
| 37 | [526D — Om Nom and Necklace](https://codeforces.com/problemset/problem/526/D) | 2200 | Use the prefix-function border chain to determine which prefixes can be repeated to form the required necklace structure. |
| 38 | [1721E — Prefix Function Queries](https://codeforces.com/problemset/problem/1721/E) | 2200 | Extend a string's prefix function online by following failure links and KMP automaton transitions for each appended character. |

**What you should get from this section:** Understand the core data structure or recurrence, know the invariant represented by its states/links, and be able to explain why the chosen representation achieves the required complexity.

## **29. Square-Root Decomposition on String Lengths**

1 problem

2500–2500

| **#** | **Problem** | **Rating** | **Why it fits this sub-topic** |
| ----- | --------- | ---------- | ------------------------------ |
| 39 | [963D — Frequency of String](https://codeforces.com/problemset/problem/963/D) | 2500 | Group query patterns by length and use the square-root bound on the number of distinct lengths to batch occurrence-position processing efficiently. |

**What you should get from this section:** Understand the core data structure or recurrence, know the invariant represented by its states/links, and be able to explain why the chosen representation achieves the required complexity.

## **30. Suffix Tree & Run Enumeration**

1 problem

Unrated

| **#** | **Problem** | **Rating** | **Why it fits this sub-topic** |
| ----- | --------- | ---------- | ------------------------------ |
| 40 | [103652J — Square Substrings (Codeforces Gym)](https://codeforces.com/gym/103652/problem/J) | Unrated | Count square substrings inside query intervals by enumerating maximal runs; the standard solution uses Lyndon words under both alphabet orders to enumerate all runs in linear-scale total complexity. |

**What you should get from this section:** Understand the core data structure or recurrence, know the invariant represented by its states/links, and be able to explain why the chosen representation achieves the required complexity.

## **Suggested solving progression**

1. **Stage 1 — Manacher, suffix array and LCP:** Problems 1–6.
2. **Stage 2 — Suffix automaton:** Problems 7–11.
3. **Stage 3 — Aho-Corasick:** Problems 12–15.
4. **Stage 4 — String DP and automata:** Problems 16–28.
5. **Stage 5 — Dynamic/compressed string structures:** Problems 29–32.
6. **Stage 6 — Eertree and Lyndon factorization:** Problems 33–35.
7. **Stage 7 — Border trees and square-root length batching:** Problems 36–39.
8. **Stage 8 — Run enumeration:** Problem 40.

## **How to approach each problem**

| **Step** | **Your task** |
| -------- | ------------- |
| 1 | Identify whether the task is about all substrings, all occurrences, multiple patterns, palindrome suffixes, periods, or dynamic text edits. |
| 2 | Select the representation: suffix order, endpos class, failure link, automaton state, palindrome node, Lyndon factor, or interval summary. |
| 3 | Define exactly what one state/node/edge represents and what information is aggregated there. |
| 4 | Derive the transitions or links before coding; distinguish suffix links, failure links and tree-parent links. |
| 5 | For DP, state the recurrence and prove that every valid construction is counted exactly once. |
| 6 | For dynamic structures, specify how updates affect summaries, hashes, active patterns or text boundaries. |
| 7 | Analyze time and memory complexity under the total input-length constraints. |
| 8 | Implement in C++ and test repeated characters, nested borders, periodic strings, empty matches and overlapping occurrences. |
| 9 | Re-solve after 2–3 days without seeing your code. |

## **Core advanced patterns to recognize**

- **Manacher:** odd/even palindrome radii, centered expansion, palindrome contributions and range aggregation.
- **Suffix array + LCP:** lexicographic suffix order, LCP intervals, distinct/k-th substrings and multi-string comparisons.
- **Suffix automaton:** endpos equivalence classes, clone states, occurrence propagation, suffix-link trees and DAG DP.
- **Aho-Corasick:** trie transitions, failure links, output links, dictionary activation and automaton DP.
- **String DP:** partitioning, edit/subsequence states, occurrence-driven DP and KMP/automaton-state transitions.
- **String automata:** trie games, wildcard matching, dictionary segmentation and finite-state reachability.
- **Dynamic/compressed string structures:** segment-tree hashes, editable text buffers and composable boundary summaries.
- **Eertree:** distinct palindromic substrings, suffix-palindrome links, occurrence counts and series-link DP.
- **Lyndon/Duval/Booth:** Lyndon factorization, minimum suffix, minimum cyclic rotation and ordered-alphabet decomposition.
- **Border tree:** prefix-function failure links, border chains, subtree occurrence aggregation and online prefix-function extension.
- **Square-root length batching:** process patterns by distinct lengths and exploit the O(sqrt(M)) bound on distinct quotient/length groups where applicable.
- **Run enumeration:** maximal periodic intervals, least periods, Lyndon-word witnesses and counting square substrings.
