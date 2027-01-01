# **Codeforces Practice Sheet — String Matching**

20 verified problems across the currently supportable categories

1500–2000 rating

Codeforces

## **Scope and count clarification**

The request asks for 40 problems and also specifies 4 problems in each of 8 categories. Those two requirements conflict: 4 × 8 = 32. This file preserves the stated four-per-category rule.

The Codeforces-only, 1500–2000 filter also does not provide four suitable problems for every requested technique. The five categories below have four curated entries each. The three sparse categories are retained below as explicit gaps rather than being padded with unrelated problems.

**Excluded:** problems that require suffix arrays, suffix automata, Aho–Corasick or palindromic trees; non-Codeforces problems; and tasks outside 1500–2000.

## **4. String Hashing and Rolling Hash**

4 problems

1700–1800

| **#** | **Problem** | **Rating** | **Why it fits** |
| ----- | --------- | ---------- | --------------- |
| 1 | [1360F — Spy-string](https://codeforces.com/problemset/problem/1360/F) | 1700 | Compare candidate strings under a one-position mismatch constraint; hashing can validate candidate variants efficiently. |
| 2 | [2010C2 — Message Transmission Error (hard version)](https://codeforces.com/problemset/problem/2010/C2) | 1700 | Use prefix/suffix substring hashes to detect whether a message can be reconstructed by splitting and retransmitting parts. |
| 3 | [1109B — Sasha and One More Name](https://codeforces.com/problemset/problem/1109/B) | 1800 | Compare cyclic/repeated string configurations using substring fingerprints and rotation-aware equality checks. |
| 4 | [1326D2 — Prefix-Suffix Palindrome (hard version)](https://codeforces.com/problemset/problem/1326/D2) | 1800 | Use forward/reverse substring hashes to find the longest palindromic prefix or suffix inside the unmatched middle. |


## **5. Prefix Function and KMP**

4 problems

1800–2000

| **#** | **Problem** | **Rating** | **Why it fits** |
| ----- | --------- | ---------- | --------------- |
| 5 | [471D — MUH and Cube Walls](https://codeforces.com/problemset/problem/471/D) | 1800 | Transform both sequences into adjacent differences, then use KMP to count occurrences of the pattern-difference array. |
| 6 | [494B — Obsessive String](https://codeforces.com/problemset/problem/494/B) | 2000 | Find all occurrences of a pattern in a text using KMP/prefix-function matching, then combine occurrence positions with DP. |
| 7 | [113B — Petr#](https://codeforces.com/problemset/problem/113/B) | 2000 | Match required prefix and suffix strings inside a candidate text and count distinct valid substrings using linear pattern matching. |
| 8 | [1200E — Compress Words](https://codeforces.com/problemset/problem/1200/E) | 2000 | For each appended word, compute the longest prefix matching the current result's suffix using the KMP prefix function. |


## **6. Z-Function**

4 problems

1700–2000

| **#** | **Problem** | **Rating** | **Why it fits** |
| ----- | --------- | ---------- | --------------- |
| 9 | [126B — Password](https://codeforces.com/problemset/problem/126/B) | 1700 | Compute Z-values to find the longest prefix that is also a suffix and occurs somewhere strictly inside the string. |
| 10 | [535D — Tavas and Malekas](https://codeforces.com/problemset/problem/535/D) | 1900 | Use the Z-array to validate overlapping placements of a fixed pattern and count the unconstrained positions. |
| 11 | [1968G1 — Division + LCP (easy version)](https://codeforces.com/problemset/problem/1968/G1) | 1900 | Use Z-values to compute prefix-match lengths and test how many equal prefix blocks fit in the string. |
| 12 | [432D — Prefixes and Suffixes](https://codeforces.com/problemset/problem/432/D) | 2000 | Use the Z-array to identify every prefix that also appears as a suffix and count its occurrences. |


## **7. Trie and Binary Trie**

4 problems

1800–2000

| **#** | **Problem** | **Rating** | **Why it fits** |
| ----- | --------- | ---------- | --------------- |
| 13 | [706D — Vasiliy's Multiset](https://codeforces.com/problemset/problem/706/D) | 1800 | Maintain a binary trie under insert, delete and maximum-XOR queries. |
| 14 | [455B — A Lot of Games](https://codeforces.com/problemset/problem/455/B) | 1900 | Insert dictionary words into a prefix trie and use terminal/dead-end states to solve the string game. |
| 15 | [1902E — Collapsing Strings](https://codeforces.com/problemset/problem/1902/E) | 1900 | Insert reversed strings into a trie to aggregate matching suffix-prefix lengths across all ordered string pairs. |
| 16 | [514C — Watto and Mechanism](https://codeforces.com/problemset/problem/514/C) | 2000 | Store dictionary strings in a trie and answer whether a query has a same-length dictionary match with exactly one differing character. |


## **16. String Periodicity and Cyclic Strings**

4 problems

1500–1900

| **#** | **Problem** | **Rating** | **Why it fits** |
| ----- | --------- | ---------- | --------------- |
| 17 | [1950E — Nearly Shortest Repeating Substring](https://codeforces.com/problemset/problem/1950/E) | 1500 | Test divisor lengths as candidate periods and allow at most one mismatch against the repeated base block. |
| 18 | [1219C — Periodic integer number](https://codeforces.com/problemset/problem/1219/C) | 1700 | Construct the smallest number of a fixed length whose decimal representation is repetitions of a base string. |
| 19 | [1979D — Fixing a Binary String](https://codeforces.com/problemset/problem/1979/D) | 1800 | Check cyclic-shift/reversal candidates against a required block period in a binary string. |
| 20 | [1353E — K-periodic Garland](https://codeforces.com/problemset/problem/1353/E) | 1900 | Use residue classes modulo k to transform the binary string into a k-periodic pattern with minimum changes. |


## **23. FFT / NTT for String Matching**

**No qualifying Codeforces problems verified in the 1500–2000 range.**

The two canonical Codeforces FFT string-matching problems found are outside the requested rating band:

- [528D — Fuzzy Search](https://codeforces.com/problemset/problem/528/D) — 2500; FFT-based approximate DNA-pattern matching.
- [954I — Yet Another String Matching Problem](https://codeforces.com/problemset/problem/954/I) — 2200; FFT-based matching of every equal-length substring against a pattern under character-replacement distance.

These are useful stretch problems, but neither can be included in the 1500–2000 main list.

## **24. Bitset String Matching (`std::bitset`)**

**No qualifying Codeforces problem verified in the 1500–2000 range that centrally teaches shift-and/masked bitset matching or dynamic point-character updates.**

The technique is a valid implementation approach, but the verified Codeforces pool did not provide four problems that map honestly to this exact sub-topic. Problems using ordinary bitmasks, binary tries or bitwise greedy are not substitutes for bitset string matching.

## **25. 2D String Matching & 2D Hashing**

**No qualifying Codeforces problem verified in the 1500–2000 range that centrally requires 2D rolling hashes for submatrix matching/equality.**

A 2D-hashing example discussed in a Codeforces hashing tutorial links to an OJ.uz task, not a Codeforces problem, so it is excluded from this Codeforces-only sheet.

## **Suggested solving progression**

1. **Stage 1 — Problems 1–4:** Rolling hash fundamentals, substring fingerprints and forward/reverse comparison.
2. **Stage 2 — Problems 5–8:** Prefix-function construction, failure links and KMP matching.
3. **Stage 3 — Problems 9–12:** Z-array, prefix matching, occurrence counts and overlap constraints.
4. **Stage 4 — Problems 13–16:** Prefix tries, dictionary matching, binary tries and trie games.
5. **Stage 5 — Problems 17–20:** Period detection, repeated blocks, cyclic shifts and residue-class transformations.

