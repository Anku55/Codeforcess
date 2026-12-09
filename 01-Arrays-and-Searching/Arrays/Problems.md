# **Codeforces Practice Sheet — 05. Arrays and Sequences**



75 unique problems

1000–1600 rating




Codeforces+4



## **1. Traversal, in-place modification, sorting and reversal**



13 problems

1000–1600



| #  | Problem                                                                                                        | Rating | Concepts to learn                                     |
| -- | -------------------------------------------------------------------------------------------------------------- | ------ | ----------------------------------------------------- |
| 1  | [1831B — Array Merging](https://codeforces.com/problemset/problem/1831/B?utm_source=chatgpt.com)               | 1000   | Traversal, consecutive runs, maximum frequency        |
| 2  | [1832B — Maximum Sum](https://codeforces.com/problemset/problem/1832/B?utm_source=chatgpt.com)                 | 1100   | Sorting, removing elements greedily                   |
| 3  | [1821B — Sort the Subarray](https://codeforces.com/problemset/problem/1821/B?utm_source=chatgpt.com)           | 1100   | Comparing arrays, finding a minimum interval          |
| 4  | [1857C — Assembly via Minimums](https://codeforces.com/problemset/problem/1857/C?utm_source=chatgpt.com)       | 1200   | Array reconstruction, sorting                         |
| 5  | [451B — Sort the Array](https://codeforces.com/problemset/problem/451/B?utm_source=chatgpt.com)                | 1300   | Reversal, identifying and validating a segment        |
| 6  | [1681C — Double Sort](https://codeforces.com/problemset/problem/1681/C?utm_source=chatgpt.com)                 | 1200   | Paired arrays, simultaneous swaps                     |
| 7  | [1948B — Array Fix](https://codeforces.com/problemset/problem/1948/B?utm_source=chatgpt.com)                   | 1100   | In-place transformation, maintaining sorted order     |
| 8  | [1607D — Blue-Red Permutation](https://codeforces.com/problemset/problem/1607/D?utm_source=chatgpt.com)        | 1300   | Sorting, greedy assignment                            |
| 9  | [1635C — Differential Sorting](https://codeforces.com/problemset/problem/1635/C?utm_source=chatgpt.com)        | 1200   | Array transformations, operation constraints          |
| 10 | [1772D — Absolute Sorting](https://codeforces.com/problemset/problem/1772/D?utm_source=chatgpt.com)            | 1400   | Adjacent-element constraints, feasible transformation |
| 11 | [1462D — Add to Neighbour and Remove](https://codeforces.com/problemset/problem/1462/D?utm_source=chatgpt.com) | 1400   | Merging adjacent elements, equal-sum partitions       |
| 12 | [1455D — Sequence and Swaps](https://codeforces.com/problemset/problem/1455/D?utm_source=chatgpt.com)          | 1600   | Controlled swaps, sorting, greedy reasoning           |
| 13 | [1463B — Find The Array](https://codeforces.com/problemset/problem/1463/B?utm_source=chatgpt.com)              | 1400   | Constructing an array, controlling element values     |

**What you should get from this section:** You should be able to reason about an array before modifying it, identify the minimum changes needed, and understand how sorting can simplify an operation-based problem.

## **2. Running minimum/maximum and frequency counting**



14 problems

1000–1400



| #  | Problem                                                                                                      | Rating | Concepts to learn                          |
| -- | ------------------------------------------------------------------------------------------------------------ | ------ | ------------------------------------------ |
| 14 | [1335C — Two Teams Composing](https://codeforces.com/problemset/problem/1335/C?utm_source=chatgpt.com)       | 1100   | Frequency array, maximum frequency         |
| 15 | [1859B — Olya and Game with Arrays](https://codeforces.com/problemset/problem/1859/B?utm_source=chatgpt.com) | 1000   | Minimum and second minimum                 |
| 16 | [459B — Pashmak and Flowers](https://codeforces.com/problemset/problem/459/B?utm_source=chatgpt.com)         | 1300   | Minimum, maximum, pair counting            |
| 17 | [1520D — Same Differences](https://codeforces.com/problemset/problem/1520/D?utm_source=chatgpt.com)          | 1200   | Frequency map, mathematical transformation |
| 18 | [1691B — Shoe Shuffling](https://codeforces.com/problemset/problem/1691/B?utm_source=chatgpt.com)            | 1000   | Equal-value groups, frequency              |
| 19 | [1519C — Berland Regional](https://codeforces.com/problemset/problem/1519/C?utm_source=chatgpt.com)          | 1400   | Grouping, sorting, cumulative sums         |
| 20 | [1850F — We Were Both Children](https://codeforces.com/problemset/problem/1850/F?utm_source=chatgpt.com)     | 1300   | Frequency counting, multiples              |
| 21 | [1728C — Digital Logarithm](https://codeforces.com/problemset/problem/1728/C?utm_source=chatgpt.com)         | 1400   | Multisets, frequency-based matching        |
| 22 | [1974C — Beautiful Triple Pairs](https://codeforces.com/problemset/problem/1974/C?utm_source=chatgpt.com)    | 1400   | Hash maps, counting matching patterns      |
| 23 | [1598C — Delete Two Elements](https://codeforces.com/problemset/problem/1598/C?utm_source=chatgpt.com)       | 1200   | Frequency map, pair counting               |
| 24 | [1601A — Array Elimination](https://codeforces.com/problemset/problem/1601/A?utm_source=chatgpt.com)         | 1300   | Bitwise AND frequency                      |
| 25 | [1183D — Candy Box (easy version)](https://codeforces.com/problemset/problem/1183/D?utm_source=chatgpt.com)  | 1400   | Frequency, greedy allocation               |
| 26 | [4C — Registration System](https://codeforces.com/problemset/problem/4/C?utm_source=chatgpt.com)             | 1300   | Hash maps, occurrence counting             |
| 27 | [352B — Jeff and Periods](https://codeforces.com/problemset/problem/352/B?utm_source=chatgpt.com)            | 1300   | Occurrence positions, frequency, gaps      |

**Important:** Don't treat frequency counting as just `map[x]++`. Learn to convert a problem's condition into something countable. For example, in Same Differences, a mathematical transformation allows you to group valid pairs by a common key.

## **3. Prefix, suffix, running information and contribution technique**



17 problems

1000–1600



| #  | Problem                                                                                                      | Rating | Concepts to learn                             |
| -- | ------------------------------------------------------------------------------------------------------------ | ------ | --------------------------------------------- |
| 28 | [1791D — Distinct Split](https://codeforces.com/problemset/problem/1791/D?utm_source=chatgpt.com)            | 1000   | Prefix and suffix frequency                   |
| 29 | [1985C — Good Prefixes](https://codeforces.com/problemset/problem/1985/C?utm_source=chatgpt.com)             | 1000   | Running sum, running maximum                  |
| 30 | [368B — Sereja and Suffixes](https://codeforces.com/problemset/problem/368/B?utm_source=chatgpt.com)         | 1100   | Suffix distinct counts                        |
| 31 | [433B — Kuriyama Mirai's Stones](https://codeforces.com/problemset/problem/433/B?utm_source=chatgpt.com)     | 1200   | Prefix sums, sorted prefix sums               |
| 32 | [295A — Greg and Array](https://codeforces.com/problemset/problem/295/A?utm_source=chatgpt.com)              | 1400   | Difference arrays, cumulative operations      |
| 33 | [276C — Little Girl and Maximum Sum](https://codeforces.com/problemset/problem/276/C?utm_source=chatgpt.com) | 1500   | Contribution technique, difference array      |
| 34 | [1872E — Data Structures Fan](https://codeforces.com/problemset/problem/1872/E?utm_source=chatgpt.com)       | 1500   | XOR prefix, range updates                     |
| 35 | [1851D — Prefix Permutation Sums](https://codeforces.com/problemset/problem/1851/D?utm_source=chatgpt.com)   | 1300   | Recovering arrays from prefix sums            |
| 36 | [1923C — Find B](https://codeforces.com/problemset/problem/1923/C?utm_source=chatgpt.com)                    | 1400   | Prefix sums, range conditions                 |
| 37 | [1398C — Good Subarrays](https://codeforces.com/problemset/problem/1398/C?utm_source=chatgpt.com)            | 1600   | Prefix sum transformation, frequency counting |
| 38 | [1352E — Special Elements](https://codeforces.com/problemset/problem/1352/E?utm_source=chatgpt.com)          | 1500   | Subarray sums, frequency                      |
| 39 | [1426D — Non-zero Segments](https://codeforces.com/problemset/problem/1426/D?utm_source=chatgpt.com)         | 1500   | Prefix sums, duplicate prefix states          |
| 40 | [1215B — The Number of Products](https://codeforces.com/problemset/problem/1215/B?utm_source=chatgpt.com)    | 1400   | Prefix sign parity, counting subarrays        |
| 41 | [1779C — Least Prefix Sum](https://codeforces.com/problemset/problem/1779/C?utm_source=chatgpt.com)          | 1600   | Prefix sums, greedy correction                |
| 42 | [1527C — Sequence Pair Weight](https://codeforces.com/problemset/problem/1527/C?utm_source=chatgpt.com)      | 1600   | Contribution counting, equal-element pairs    |
| 43 | [1469B — Red and Blue](https://codeforces.com/problemset/problem/1469/B?utm_source=chatgpt.com)              | 1000   | Maximum prefix, combining arrays              |
| 44 | [2123C — Prefix Min and Suffix Max](https://codeforces.com/problemset/problem/2123/C?utm_source=chatgpt.com) | 1000   | Prefix minimum, suffix maximum                |

This is one of the most important sections in the entire sheet. Pay particular attention to Greg and Array, Little Girl and Maximum Sum, Good Subarrays, and Sequence Pair Weight.

You should understand why an element contributes to an answer, how a prefix state represents an earlier segment, and how to avoid repeatedly calculating the same information.

## **4. Kadane's algorithm, subarrays and subsequences**



9 problems

1100–1600



| #  | Problem                                                                                                          | Rating | Concepts to learn                                      |
| -- | ---------------------------------------------------------------------------------------------------------------- | ------ | ------------------------------------------------------ |
| 45 | [1899C — Yarik and Array](https://codeforces.com/problemset/problem/1899/C?utm_source=chatgpt.com)               | 1100   | Kadane's algorithm with an additional constraint       |
| 46 | [327A — Flipping Game](https://codeforces.com/problemset/problem/327/A?utm_source=chatgpt.com)                   | 1200   | Maximum subarray gain, Kadane                          |
| 47 | [1946B — Maximum Sum](https://codeforces.com/problemset/problem/1946/B?utm_source=chatgpt.com)                   | 1100   | Maximum subarray sum, repeated contribution            |
| 48 | [1343C — Alternating Subsequence](https://codeforces.com/problemset/problem/1343/C?utm_source=chatgpt.com)       | 1200   | Sign-based segments, greedy selection                  |
| 49 | [1526C1 — Potions (Easy Version)](https://codeforces.com/problemset/problem/1526/C1?utm_source=chatgpt.com)      | 1500   | Greedy subsequence selection, maintaining valid prefix |
| 50 | [1526C2 — Potions (Hard Version)](https://codeforces.com/problemset/problem/1526/C2?utm_source=chatgpt.com)      | 1600   | Greedy, priority queue, subsequences                   |
| 51 | [1389B — Array Walk](https://codeforces.com/problemset/problem/1389/B?utm_source=chatgpt.com)                    | 1600   | Maximum sum, constrained movement, DP                  |
| 52 | [1373D — Maximum Sum on Even Positions](https://codeforces.com/problemset/problem/1373/D?utm_source=chatgpt.com) | 1600   | Kadane transformation, maximum gain                    |
| 53 | [1516B — AGAGA XOOORRR](https://codeforces.com/problemset/problem/1516/B?utm_source=chatgpt.com)                 | 1500   | Array partitioning, prefix XOR                         |

For Kadane's algorithm, don't just memorize the recurrence:

\\[ cur_i = \max(a_i,\ cur\_{i-1}+a_i) \\]

Understand why the previous subarray should be continued or discarded. Then practice adapting that idea to problems with extra constraints.

## **5. Circular arrays and cyclic sequences**

2 focused problems

| #  | Problem                                                                                                         | Rating | Concepts to learn                                         |
| -- | --------------------------------------------------------------------------------------------------------------- | ------ | --------------------------------------------------------- |
| 54 | [1820B — JoJo's Incredible Adventures](https://codeforces.com/problemset/problem/1820/B?utm_source=chatgpt.com) | 1100   | Circular binary sequences, joining prefix and suffix runs |
| 55 | [1095D — Circular Dance](https://codeforces.com/problemset/problem/1095/D?utm_source=chatgpt.com)               | 1600   | Circular neighbors, cyclic permutation reconstruction     |

There are fewer strong problems dedicated specifically to circular arrays in this rating range. These two are worth solving carefully rather than adding several weak or unrelated problems just to increase the count.

## **6. 2D arrays and matrices**



9 problems

1000–1400



| #  | Problem                                                                                                      | Rating | Concepts to learn                                  |
| -- | ------------------------------------------------------------------------------------------------------------ | ------ | -------------------------------------------------- |
| 56 | [1520C — Not Adjacent Matrix](https://codeforces.com/problemset/problem/1520/C?utm_source=chatgpt.com)       | 1000   | Matrix construction, row/column arrangement        |
| 57 | [1669G — Fall Down](https://codeforces.com/problemset/problem/1669/G?utm_source=chatgpt.com)                 | 1200   | Grid simulation, column traversal                  |
| 58 | [1966B — Rectangle Filling](https://codeforces.com/problemset/problem/1966/B?utm_source=chatgpt.com)         | 1100   | Matrix traversal, coordinate conditions            |
| 59 | [1986B — Matrix Stabilization](https://codeforces.com/problemset/problem/1986/B?utm_source=chatgpt.com)      | 1000   | Neighbor comparison, simulation                    |
| 60 | [1555C — Coin Rows](https://codeforces.com/problemset/problem/1555/C?utm_source=chatgpt.com)                 | 1300   | Two-row grid, prefix/suffix maximum                |
| 61 | [1648A — Weird Sum](https://codeforces.com/problemset/problem/1648/A?utm_source=chatgpt.com)                 | 1400   | Grouping matrix coordinates, contribution counting |
| 62 | [1783B — Matrix of Differences](https://codeforces.com/problemset/problem/1783/B?utm_source=chatgpt.com)     | 1100   | Matrix construction, arrangement                   |
| 63 | [289B — Polo the Penguin and Matrix](https://codeforces.com/problemset/problem/289/B?utm_source=chatgpt.com) | 1400   | Flattening a matrix, sorting, median               |
| 64 | [1676D — X-Sum](https://codeforces.com/problemset/problem/1676/D?utm_source=chatgpt.com)                     | 1200   | Diagonal traversal, contribution counting          |

For matrices, practice nested loops, coordinate movement, row-wise and column-wise traversal, and diagonal traversal. X-Sum and Weird Sum are particularly valuable because they teach you to group and accumulate information efficiently.

## **7. Sorting + traversal and greedy array transformations**



11 problems

1000–1500



| #  | Problem                                                                                                       | Rating | Concepts to learn                              |
| -- | ------------------------------------------------------------------------------------------------------------- | ------ | ---------------------------------------------- |
| 65 | [1941B — Rudolf and 121](https://codeforces.com/problemset/problem/1941/B?utm_source=chatgpt.com)             | 1000   | Greedy local array operations                  |
| 66 | [1490B — Balanced Remainders](https://codeforces.com/problemset/problem/1490/B?utm_source=chatgpt.com)        | 1000   | Frequency buckets, cyclic transformation       |
| 67 | [545D — Queue](https://codeforces.com/problemset/problem/545/D?utm_source=chatgpt.com)                        | 1300   | Sorting, greedy selection                      |
| 68 | [1369C — RationalLee](https://codeforces.com/problemset/problem/1369/C?utm_source=chatgpt.com)                | 1400   | Sorting, greedy distribution, contribution     |
| 69 | [1380C — Create the Teams](https://codeforces.com/problemset/problem/1380/C?utm_source=chatgpt.com)           | 1400   | Sorting, greedy grouping                       |
| 70 | [1490E — Accidental Victory](https://codeforces.com/problemset/problem/1490/E?utm_source=chatgpt.com)         | 1400   | Sorting, cumulative sums, reachability         |
| 71 | [1914D — Three Activities](https://codeforces.com/problemset/problem/1914/D?utm_source=chatgpt.com)           | 1200   | Sorting candidates, greedy selection           |
| 72 | [1676F — Longest Strike](https://codeforces.com/problemset/problem/1676/F?utm_source=chatgpt.com)             | 1300   | Frequency counting, consecutive values         |
| 73 | [1955C — Inhabitant of the Deep Sea](https://codeforces.com/problemset/problem/1955/C?utm_source=chatgpt.com) | 1300   | Two-ended array simulation                     |
| 74 | [1201B — Zero Array](https://codeforces.com/problemset/problem/1201/B?utm_source=chatgpt.com)                 | 1500   | Greedy feasibility, sum and parity             |
| 75 | [1521B — Nastia and a Good Array](https://codeforces.com/problemset/problem/1521/B?utm_source=chatgpt.com)    | 1300   | Constructive array operations, minimum element |

## **Optional stretch problems above 1600**

These are not included in the 75-problem count. Attempt them after completing the main sheet.

| Problem                                                                                         | Rating | Why it is worth attempting                                    |
| ----------------------------------------------------------------------------------------------- | ------ | ------------------------------------------------------------- |
| [466C — Number of Ways](https://codeforces.com/problemset/problem/466/C?utm_source=chatgpt.com) | 1700   | Counting ways to split an array into three equal-sum segments |
| [1328D — Carousel](https://codeforces.com/problemset/problem/1328/D?utm_source=chatgpt.com)     | 1800   | Circular sequence, constructive coloring                      |

## **Suggested solving progression**

Don't attempt the entire sheet in random order. Use these stages.

## **Your Arrays completion plan**

1. **Stage 1 — Problems 1–13**

   Array fundamentals, traversal, sorting and transformations.

   Build your foundation
2. **Stage 2 — Problems 14–27**

   Frequency counting, running minimum/maximum and pair counting.

   Develop pattern recognition
3. **Stage 3 — Problems 28–44**

   Prefix/suffix, difference arrays, contribution and subarray counting.

   Important problem-solving stage
4. **Stage 4 — Problems 45–55**

   Kadane, subsequences and circular arrays.

   Combine techniques
5. **Stage 5 — Problems 56–64**

   Matrix traversal, simulation and coordinate-based reasoning.

   2D array mastery
6. **Stage 6 — Problems 65–75**

   Greedy transformations and sorting-based reasoning.

   Prepare for 1400–1600 problems

## **How to approach each problem**

Use the same solving discipline throughout this sheet:

| Step | Your task                                        |
| ---- | ------------------------------------------------ |
| 1    | Attempt independently for 25–40 minutes          |
| 2    | Write down the brute-force approach              |
| 3    | Identify the observation that makes it faster    |
| 4    | Implement in C++                                 |
| 5    | Analyze time and space complexity                |
| 6    | Record the pattern and important observation     |
| 7    | Re-solve after 2–3 days without seeing your code |

