# **Codeforces Practice Sheet — Strings (Fundamental Patterns)**

40 unique problems

1000–2200 rating

Codeforces

**Scope:** Fundamental string processing, frequency vectors, two pointers, palindrome reasoning, subsequences, greedy construction, character masks, bracket parsing and string games.

**Excluded:** No selected problem requires KMP, Z-function, polynomial/rolling hash, suffix array, suffix automaton, Aho-Corasick or Trie.

## **1. String Fundamentals**

4 problems

1000–1100

| **#** | **Problem** | **Rating** | **Concepts to learn** |
| ----- | --------- | ---------- | -------------------- |
| 1 | [118A — String Task](https://codeforces.com/problemset/problem/118/A) | 1000 | Filter vowels, normalize consonants and transform character case using a direct linear scan. |
| 2 | [131A — cAPS lOCK](https://codeforces.com/problemset/problem/131/A) | 1000 | Detect the capitalization pattern and apply a deterministic case transformation. |
| 3 | [208A — Dubstep](https://codeforces.com/problemset/problem/208/A) | 1000 | Parse repeated `WUB` markers and reconstruct the original words with correct spacing. |
| 4 | [2094D — Tung Tung Sahur](https://codeforces.com/problemset/problem/2094/D) | 1100 | Compare run-length encoded blocks of two strings and check whether corresponding run lengths are compatible. |

**What you should get from this section:** Be comfortable transforming and scanning strings without introducing unnecessary data structures.

## **2. Frequency Counting and Anagrams**

4 problems

1200–1700

| **#** | **Problem** | **Rating** | **Concepts to learn** |
| ----- | --------- | ---------- | -------------------- |
| 5 | [1669E — 2-Letter Strings](https://codeforces.com/problemset/problem/1669/E) | 1200 | Count pairs of two-character strings differing in one position using frequency arrays or maps. |
| 6 | [1551C — Interesting Story](https://codeforces.com/problemset/problem/1551/C) | 1500 | Count each letter's contribution in every word and greedily choose the largest set with a positive balance for one letter. |
| 7 | [1781C — Equal Frequencies](https://codeforces.com/problemset/problem/1781/C) | 1600 | Use a 26-character frequency array to choose a target frequency and reconstruct a string with minimum replacements. |
| 8 | [1182C — Beautiful Lyrics](https://codeforces.com/problemset/problem/1182/C) | 1700 | Group words by vowel count and final vowel, then greedily pair compatible groups to construct verses. |

**What you should get from this section:** Recognize when character frequencies fully describe the state and when only a small frequency vector is needed.

## **3. Two Pointers and Sliding Window**

4 problems

1200–1500

| **#** | **Problem** | **Rating** | **Concepts to learn** |
| ----- | --------- | ---------- | -------------------- |
| 9 | [1354B — Ternary String](https://codeforces.com/problemset/problem/1354/B) | 1200 | Shrink a variable-length window while maintaining the counts of all three required characters to find the shortest valid substring. |
| 10 | [1535C — Unstable String](https://codeforces.com/problemset/problem/1535/C) | 1400 | Count valid substrings in a wildcard binary string by maintaining the alternating-character constraint across each window. |
| 11 | [676C — Vasya and String](https://codeforces.com/problemset/problem/676/C) | 1500 | Find the longest substring that can be made uniform with at most k replacements by expanding and shrinking a window. |
| 12 | [701C — They Are Everywhere](https://codeforces.com/problemset/problem/701/C) | 1500 | Find the shortest window containing every distinct character using a frequency array and two pointers. |

**What you should get from this section:** Maintain a valid substring incrementally and prove when either window boundary can move.

## **8. Palindrome Algorithms**

4 problems

1200–1800

| **#** | **Problem** | **Rating** | **Concepts to learn** |
| ----- | --------- | ---------- | -------------------- |
| 13 | [1582C — Grandma Capa Knits a Scarf](https://codeforces.com/problemset/problem/1582/C) | 1200 | Use two pointers to test palindrome validity after consistently deleting one chosen character value. |
| 14 | [1512C — A-B Palindrome](https://codeforces.com/problemset/problem/1512/C) | 1200 | Greedily fill mirrored unknown positions and use character counts to construct a palindrome with prescribed zero and one totals. |
| 15 | [1624D — Palindromes Coloring](https://codeforces.com/problemset/problem/1624/D) | 1400 | Use character frequencies to distribute mirrored pairs and center characters across k palindromes. |
| 16 | [2069D — Palindrome Shuffle](https://codeforces.com/problemset/problem/2069/D) | 1800 | Locate the mismatched mirrored interval and use two pointers plus frequency counts to determine whether its characters can repair the palindrome. |

**What you should get from this section:** Use mirrored positions, two pointers and frequency counts to verify or construct palindromes.

## **14. Subsequence and Substring Algorithms**

4 problems

1000–1700

| **#** | **Problem** | **Rating** | **Concepts to learn** |
| ----- | --------- | ---------- | -------------------- |
| 17 | [58A — Chat room](https://codeforces.com/problemset/problem/58/A) | 1000 | Greedily scan the text and advance through the target word whenever the next required character appears. |
| 18 | [1194C — From S To T](https://codeforces.com/problemset/problem/1194/C) | 1300 | Check whether the source is a subsequence of the target and use character frequencies to verify inserted characters. |
| 19 | [1203D1 — Remove the Substring (easy version)](https://codeforces.com/problemset/problem/1203/D1) | 1600 | Precompute greedy prefix and suffix subsequence matches to maximize the single contiguous block that can be removed. |
| 20 | [2104E — Unpleasant Strings](https://codeforces.com/problemset/problem/2104/E) | 1700 | Build a next-occurrence table `nxt[i][c]` and greedily jump through each query to find the shortest missing subsequence length. |

**What you should get from this section:** Distinguish subsequences from substrings and use greedy scans or next-occurrence jumps to match patterns.

## **15. Lexicographical Ordering and Greedy Construction**

4 problems

1100–1500

| **#** | **Problem** | **Rating** | **Concepts to learn** |
| ----- | --------- | ---------- | -------------------- |
| 21 | [1616B — Mirror in the String](https://codeforces.com/problemset/problem/1616/B) | 1100 | Choose the shortest prefix whose concatenation with its reverse gives the lexicographically smallest valid result. |
| 22 | [1730C — Minimum Notation](https://codeforces.com/problemset/problem/1730/C) | 1200 | Greedily transform selected digits and sort the transformed characters to construct the lexicographically smallest string. |
| 23 | [1905C — Largest Subsequence](https://codeforces.com/problemset/problem/1905/C) | 1400 | Identify the lexicographically largest subsequence using suffix maxima, then move its selected characters to the front. |
| 24 | [1675E — Replace With the Previous, Minimize](https://codeforces.com/problemset/problem/1675/E) | 1500 | Greedily spend the operation budget to reduce the largest possible character range and minimize the final string lexicographically. |

**What you should get from this section:** Make lexicographically optimal decisions by choosing which characters to retain, transform or move.

## **17. Bitmask and Character-State Techniques**

4 problems

1600–2200

| **#** | **Problem** | **Rating** | **Concepts to learn** |
| ----- | --------- | ---------- | -------------------- |
| 25 | [1778C — Flexible String](https://codeforces.com/problemset/problem/1778/C) | 1600 | Enumerate a bitmask of selected distinct characters and count the longest substrings whose differing positions are all allowed to change. |
| 26 | [1800F — Dasha and Nightmares](https://codeforces.com/problemset/problem/1800/F) | 1900 | Encode character presence and parity in bitmasks, then count compatible word pairs using complementary character states. |
| 27 | [570D — Tree Requests](https://codeforces.com/problemset/problem/570/D) | 2200 | Maintain a 26-bit parity mask for characters at each depth in a subtree and test whether at most one frequency is odd. |
| 28 | [1238E — Keyboard Purchase](https://codeforces.com/problemset/problem/1238/E) | 2200 | Use subset bitmask DP over the alphabet, with pairwise character-adjacency frequencies determining the cost of each ordering. |

**What you should get from this section:** Represent character parity or selected alphabet subsets as compact bitmasks and reason about their state transitions.

## **18. Parsing and Expression Processing**

4 problems

1400–1800

| **#** | **Problem** | **Rating** | **Concepts to learn** |
| ----- | --------- | ---------- | -------------------- |
| 29 | [26B — Regular Bracket Sequence](https://codeforces.com/problemset/problem/26/B) | 1400 | Scan bracket characters with a running balance and count the maximum number of matched opening and closing brackets. |
| 30 | [1097C — Yuhao and a Parenthesis](https://codeforces.com/problemset/problem/1097/C) | 1400 | Reduce each bracket string to its unmatched opening or closing count and match complementary sequence summaries. |
| 31 | [990C — Bracket Sequences Concatenation Problem](https://codeforces.com/problemset/problem/990/C) | 1500 | Summarize every bracket sequence by total balance and minimum prefix balance, then count compatible concatenations. |
| 32 | [1709C — Recover an RBS](https://codeforces.com/problemset/problem/1709/C) | 1800 | Parse fixed and unknown brackets using prefix-balance constraints and determine whether the valid completion is unique. |

**What you should get from this section:** Summarize bracket sequences with balance information and validate legal prefixes or concatenations.

## **21. Frequency-Vector Hashing**

4 problems

1400–1800

| **#** | **Problem** | **Rating** | **Concepts to learn** |
| ----- | --------- | ---------- | -------------------- |
| 33 | [1748B — Diverse Substrings](https://codeforces.com/problemset/problem/1748/B) | 1400 | Enumerate short digit substrings and maintain a ten-entry frequency vector to test whether maximum frequency does not exceed the number of distinct digits. |
| 34 | [144C — Anagram Search](https://codeforces.com/problemset/problem/144/C) | 1500 | Slide a fixed-size frequency vector over the text and count windows matching the required character multiset while accounting for wildcard characters. |
| 35 | [1291D — Irreducible Anagrams](https://codeforces.com/problemset/problem/1291/D) | 1800 | Use prefix character-frequency vectors to answer interval queries and determine whether two substrings can be rearranged into different strings. |
| 36 | [254C — Anagram](https://codeforces.com/problemset/problem/254/C) | 1800 | Compare character-frequency vectors and greedily construct the lexicographically smallest target anagram with the minimum changes. |

**What you should get from this section:** Use fixed-size frequency vectors or prefix counts for anagram/range queries; no polynomial hashing is needed.

## **22. String Games & Game Theory on Strings**

4 problems

1100–1900

| **#** | **Problem** | **Rating** | **Concepts to learn** |
| ----- | --------- | ---------- | -------------------- |
| 37 | [2029B — Replacement](https://codeforces.com/problemset/problem/2029/B) | 1100 | Analyze available adjacent unequal-character replacement moves and characterize whether the current string still permits a legal move. |
| 38 | [1834C — Game with Reversing](https://codeforces.com/problemset/problem/1834/C) | 1200 | Analyze the players' string-reversal and edit options through symmetry and move-parity reasoning. |
| 39 | [2123D — Binary String Battle](https://codeforces.com/problemset/problem/2123/D) | 1200 | Determine the winner from binary-string structure by analyzing how subsequence-zeroing and substring-oneing moves affect the protected region. |
| 40 | [1527B2 — Palindrome Game (hard version)](https://codeforces.com/problemset/problem/1527/B2) | 1900 | Use palindrome symmetry, the number and placement of zeroes, and optimal-move analysis to derive the winning strategy. |

**What you should get from this section:** Analyze legal moves, symmetry and winning/losing states in games whose positions are strings.



