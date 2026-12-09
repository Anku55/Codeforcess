# **Codeforces Practice Sheet — 06. Sorting**



75 unique problems

1000–1600 rating


Codeforces+3



## **1. Comparison-based sorting and basic sorting operations**

12 problems

**Learn:** `sort()`, ascending/descending order, sorting arrays, permutations, inversion, paired arrays and sorting invariants.

| #  | Codeforces problem                                                                                                 | Rating | Concepts                                    |
| -- | ------------------------------------------------------------------------------------------------------------------ | ------ | ------------------------------------------- |
| 1  | [230A — Dragons](https://codeforces.com/problemset/problem/230/A?utm_source=chatgpt.com)                           | 1000   | Sorting pairs, greedy                       |
| 2  | [456A — Laptops](https://codeforces.com/problemset/problem/456/A?utm_source=chatgpt.com)                           | 1100   | Sorting pairs, checking an invariant        |
| 3  | [1575A — Another Sorting Problem](https://codeforces.com/problemset/problem/1575/A?utm_source=chatgpt.com)         | 1100   | Sorting by a selected column                |
| 4  | [451B — Sort the Array](https://codeforces.com/problemset/problem/451/B?utm_source=chatgpt.com)                    | 1300   | Sorting, identifying a reversible segment   |
| 5  | [1579B — Shifting Sort](https://codeforces.com/problemset/problem/1579/B?utm_source=chatgpt.com)                   | 1100   | Sorting through operations                  |
| 6  | [1605B — Reverse Sort](https://codeforces.com/problemset/problem/1605/B?utm_source=chatgpt.com)                    | 1000   | Sorting and reversal operations             |
| 7  | [1681C — Double Sort](https://codeforces.com/problemset/problem/1681/C?utm_source=chatgpt.com)                     | 1200   | Sorting pairs, simultaneous swaps           |
| 8  | [1684C — Column Swapping](https://codeforces.com/problemset/problem/1684/C?utm_source=chatgpt.com)                 | 1400   | Sorting rows, detecting incorrect positions |
| 9  | [1545A — AquaMoon and Strange Sort](https://codeforces.com/problemset/problem/1545/A?utm_source=chatgpt.com)       | 1500   | Sorting with restricted operations          |
| 10 | [1980E — Permutation of Rows and Columns](https://codeforces.com/problemset/problem/1980/E?utm_source=chatgpt.com) | 1600   | Matrix sorting, row/column permutations     |
| 11 | [1638B — Odd Swap Sort](https://codeforces.com/problemset/problem/1638/B?utm_source=chatgpt.com)                   | 1100   | Sorting invariant, parity                   |
| 12 | [1674D — A-B-C Sort](https://codeforces.com/problemset/problem/1674/D?utm_source=chatgpt.com)                      | 1200   | Restricted swaps, sorting invariant         |

**Mastery target:** Given an operation that supposedly sorts an array, determine whether sorting is possible without simulating every possible operation.

## **2. Sorting + Greedy**

13 problems

This is arguably the most important combination in this entire sheet.

| #  | Codeforces problem                                                                                                    | Rating | Concepts                                        |
| -- | --------------------------------------------------------------------------------------------------------------------- | ------ | ----------------------------------------------- |
| 13 | [545D — Queue](https://codeforces.com/problemset/problem/545/D?utm_source=chatgpt.com)                                | 1300   | Sort by requirements, greedy selection          |
| 14 | [1380C — Create The Teams](https://codeforces.com/problemset/problem/1380/C?utm_source=chatgpt.com)                   | 1400   | Sorting, greedy grouping                        |
| 15 | [1369C — RationalLee](https://codeforces.com/problemset/problem/1369/C?utm_source=chatgpt.com)                        | 1400   | Sorting, optimal distribution                   |
| 16 | [1914D — Three Activities](https://codeforces.com/problemset/problem/1914/D?utm_source=chatgpt.com)                   | 1200   | Sorting candidates, selecting distinct elements |
| 17 | [1921D — Very Different Array](https://codeforces.com/problemset/problem/1921/D?utm_source=chatgpt.com)               | 1100   | Greedy matching, extreme elements               |
| 18 | [1740C — Bricks and Bags](https://codeforces.com/problemset/problem/1740/C?utm_source=chatgpt.com)                    | 1400   | Sorting, choosing optimal endpoints             |
| 19 | [1427B — Chess Cheater](https://codeforces.com/problemset/problem/1427/B?utm_source=chatgpt.com)                      | 1400   | Sorting gaps, greedy allocation                 |
| 20 | [1419D2 — Sage's Birthday (Hard Version)](https://codeforces.com/problemset/problem/1419/D2?utm_source=chatgpt.com)   | 1500   | Sorting, constructive greedy                    |
| 21 | [1552B — Running for Gold](https://codeforces.com/problemset/problem/1552/B?utm_source=chatgpt.com)                   | 1500   | Multi-criteria comparison, dominance            |
| 22 | [1914E1 — Game with Marbles (Easy Version)](https://codeforces.com/problemset/problem/1914/E1?utm_source=chatgpt.com) | 1400   | Sorting by combined scores, greedy              |
| 23 | [1951C — Ticket Hoarding](https://codeforces.com/problemset/problem/1951/C?utm_source=chatgpt.com)                    | 1400   | Sorting costs, greedy purchasing                |
| 24 | [1876A — Helmets in Night Light](https://codeforces.com/problemset/problem/1876/A?utm_source=chatgpt.com)             | 1000   | Sorting offers, greedy cost minimization        |
| 25 | [1539C — Stable Groups](https://codeforces.com/problemset/problem/1539/C?utm_source=chatgpt.com)                      | 1200   | Sorting, gap-based greedy                       |

**Mastery target:** Learn how to prove why processing elements in ascending or descending order produces an optimal solution.

## **3. Sorting + Two Pointers + Matching**

10 problems

Although Two Pointers is a separate topic in your curriculum, you should understand how sorting makes two-pointer matching possible.

| #  | Codeforces problem                                                                                                       | Rating | Concepts                               |
| -- | ------------------------------------------------------------------------------------------------------------------------ | ------ | -------------------------------------- |
| 26 | [489B — BerSU Ball](https://codeforces.com/problemset/problem/489/B?utm_source=chatgpt.com)                              | 1200   | Sorting and matching                   |
| 27 | [1462E1 — Close Tuples (Easy Version)](https://codeforces.com/problemset/problem/1462/E1?utm_source=chatgpt.com)         | 1500   | Sorting, valid groups                  |
| 28 | [2051D — Counting Pairs](https://codeforces.com/problemset/problem/2051/D?utm_source=chatgpt.com)                        | 1200   | Sorting, pair counting                 |
| 29 | [1928B — Equalize](https://codeforces.com/problemset/problem/1928/B?utm_source=chatgpt.com)                              | 1200   | Sorting, distinct values, grouping     |
| 30 | [1896C — Matching Arrays](https://codeforces.com/problemset/problem/1896/C?utm_source=chatgpt.com)                       | 1400   | Sorting and permutation matching       |
| 31 | [1515D — Phoenix and Socks](https://codeforces.com/problemset/problem/1515/D?utm_source=chatgpt.com)                     | 1500   | Greedy matching, frequency balancing   |
| 32 | [1566D2 — Seating Arrangements (Hard Version)](https://codeforces.com/problemset/problem/1566/D2?utm_source=chatgpt.com) | 1600   | Stable ordering, tie-breaking, mapping |
| 33 | [2048D — Kevin and Competition Memories](https://codeforces.com/problemset/problem/2048/D?utm_source=chatgpt.com)        | 1600   | Sorting, grouping, ranking             |
| 34 | [1729D — Friends and the Restaurant](https://codeforces.com/problemset/problem/1729/D?utm_source=chatgpt.com)            | 1200   | Sorting, two-pointer matching          |
| 35 | [1573B — Swaps](https://codeforces.com/problemset/problem/1573/B?utm_source=chatgpt.com)                                 | 1400   | Sorting, position optimization         |

**Mastery target:** Understand how two sorted collections can be matched optimally without checking every pair.

## **4. Sorting + Binary Search**

9 problems

These are integration problems. Since Binary Search has its own folder, focus here on the role sorting plays in preparing the search space.

| #  | Codeforces problem                                                                                                    | Rating | Concepts                                    |
| -- | --------------------------------------------------------------------------------------------------------------------- | ------ | ------------------------------------------- |
| 36 | [492B — Vanya and Lanterns](https://codeforces.com/problemset/problem/492/B?utm_source=chatgpt.com)                   | 1200   | Sorting positions, maximum gaps             |
| 37 | [600B — Queries about Less or Equal Elements](https://codeforces.com/problemset/problem/600/B?utm_source=chatgpt.com) | 1300   | Sorting, upper_bound                        |
| 38 | [1574C — Slay the Dragon](https://codeforces.com/problemset/problem/1574/C?utm_source=chatgpt.com)                    | 1300   | Sorting, binary search, minimizing cost     |
| 39 | [1840D — Wooden Toy Festival](https://codeforces.com/problemset/problem/1840/D?utm_source=chatgpt.com)                | 1400   | Sorting, binary search on answer            |
| 40 | [1622C — Set or Decrease](https://codeforces.com/problemset/problem/1622/C?utm_source=chatgpt.com)                    | 1600   | Sorting, greedy optimization, binary search |
| 41 | [1461D — Divide and Summarize](https://codeforces.com/problemset/problem/1461/D?utm_source=chatgpt.com)               | 1600   | Sorting, recursive partitioning             |
| 42 | [2051E — Best Price](https://codeforces.com/problemset/problem/2051/E?utm_source=chatgpt.com)                         | 1600   | Sorting thresholds, event processing        |
| 43 | [1617C — Paprika and Permutation](https://codeforces.com/problemset/problem/1617/C?utm_source=chatgpt.com)            | 1300   | Sorting, feasibility, transformations       |
| 44 | [1760F — Quests](https://codeforces.com/problemset/problem/1760/F?utm_source=chatgpt.com)                             | 1500   | Sorting, greedy, binary search              |

## **5. Sorting + Frequency / Counting**

10 problems

This section covers counting occurrences, grouping equal elements and using sorted frequency information to optimize an answer.

| #  | Codeforces problem                                                                                                 | Rating | Concepts                                     |
| -- | ------------------------------------------------------------------------------------------------------------------ | ------ | -------------------------------------------- |
| 45 | [1490F — Equalize the Array](https://codeforces.com/problemset/problem/1490/F?utm_source=chatgpt.com)              | 1500   | Frequency counting, sorting frequencies      |
| 46 | [1519C — Berland Regional](https://codeforces.com/problemset/problem/1519/C?utm_source=chatgpt.com)                | 1400   | Grouping, frequency, prefix sums             |
| 47 | [1676F — Longest Strike](https://codeforces.com/problemset/problem/1676/F?utm_source=chatgpt.com)                  | 1300   | Frequency, consecutive values                |
| 48 | [1728C — Digital Logarithm](https://codeforces.com/problemset/problem/1728/C?utm_source=chatgpt.com)               | 1400   | Multiset matching, frequency reduction       |
| 49 | [1551B2 — Wonderful Coloring - 2](https://codeforces.com/problemset/problem/1551/B2?utm_source=chatgpt.com)        | 1400   | Frequency counting, distribution             |
| 50 | [1781C — Equal Frequencies](https://codeforces.com/problemset/problem/1781/C?utm_source=chatgpt.com)               | 1600   | Frequency optimization, constructive sorting |
| 51 | [1641A — Great Sequence](https://codeforces.com/problemset/problem/1641/A?utm_source=chatgpt.com)                  | 1200   | Frequency map, greedy matching               |
| 52 | [1933D — Turtle Tenacity: Continual Mods](https://codeforces.com/problemset/problem/1933/D?utm_source=chatgpt.com) | 1200   | Sorting, frequency and divisibility          |
| 53 | [1808B — Playing in a Casino](https://codeforces.com/problemset/problem/1808/B?utm_source=chatgpt.com)             | 1200   | Sorting columns, pairwise contributions      |
| 54 | [1722D — Line](https://codeforces.com/problemset/problem/1722/D?utm_source=chatgpt.com)                            | 1100   | Contribution values, sorting gains           |

**Mastery target:** Understand how sorting frequencies or values can replace complicated repeated operations.

## **6. Sorting + Interval Processing + Events**

8 problems

This section is especially important for learning sweep-line reasoning and event-based processing.

| #  | Codeforces problem                                                                                                         | Rating | Concepts                                         |
| -- | -------------------------------------------------------------------------------------------------------------------------- | ------ | ------------------------------------------------ |
| 55 | [1650C — Weight of the System of Nested Segments](https://codeforces.com/problemset/problem/1650/C?utm_source=chatgpt.com) | 1200   | Interval sorting, greedy selection               |
| 56 | [1909C — Heavy Intervals](https://codeforces.com/problemset/problem/1909/C?utm_source=chatgpt.com)                         | 1400   | Sorting intervals, assigning weights             |
| 57 | [1915F — Greetings](https://codeforces.com/problemset/problem/1915/F?utm_source=chatgpt.com)                               | 1500   | Event ordering, inversion counting, Fenwick Tree |
| 58 | [1547E — Air Conditioners](https://codeforces.com/problemset/problem/1547/E?utm_source=chatgpt.com)                        | 1500   | Sorting positions, directional sweeps            |
| 59 | [2014D — Robert Hood and Mrs Hood](https://codeforces.com/problemset/problem/2014/D?utm_source=chatgpt.com)                | 1400   | Interval scheduling, difference counting         |
| 60 | [1539D — PriceFixed](https://codeforces.com/problemset/problem/1539/D?utm_source=chatgpt.com)                              | 1600   | Sorting thresholds, greedy purchasing            |
| 61 | [1374E1 — Reading Books (Easy Version)](https://codeforces.com/problemset/problem/1374/E1?utm_source=chatgpt.com)          | 1600   | Sorting, categories, optimal selection           |
| 62 | [1857E — Power of Points](https://codeforces.com/problemset/problem/1857/E?utm_source=chatgpt.com)                         | 1500   | Sorting, contribution, prefix information        |

**Mastery target:** You should be able to represent an event as a pair `(time, value)`, sort events, and process them in the correct order.

## **7. Sorting + Priority Queue + Advanced Applications**

13 problems

This section combines sorting with heaps, ordering invariants, rank compression and other useful applications.

| #  | Codeforces problem                                                                                                    | Rating | Concepts                                    |
| -- | --------------------------------------------------------------------------------------------------------------------- | ------ | ------------------------------------------- |
| 63 | [1526C1 — Potions (Easy Version)](https://codeforces.com/problemset/problem/1526/C1?utm_source=chatgpt.com)           | 1500   | Greedy selection, maintaining valid sums    |
| 64 | [1526C2 — Potions (Hard Version)](https://codeforces.com/problemset/problem/1526/C2?utm_source=chatgpt.com)           | 1600   | Min-heap, greedy, priority queue            |
| 65 | [1654C — Alice and the Cake](https://codeforces.com/problemset/problem/1654/C?utm_source=chatgpt.com)                 | 1400   | Max-heap, multiset, splitting               |
| 66 | [1665C — Tree Infection](https://codeforces.com/problemset/problem/1665/C?utm_source=chatgpt.com)                     | 1600   | Sorting frequencies, greedy scheduling      |
| 67 | [1676H2 — Maximum Crossings (Hard Version)](https://codeforces.com/problemset/problem/1676/H2?utm_source=chatgpt.com) | 1500   | Inversion counting, Fenwick Tree            |
| 68 | [1876B — Effects of Anti Pimples](https://codeforces.com/problemset/problem/1876/B?utm_source=chatgpt.com)            | 1500   | Sorting, contribution technique             |
| 69 | [1540A — Great Graphs](https://codeforces.com/problemset/problem/1540/A?utm_source=chatgpt.com)                       | 1400   | Sorting, mathematical invariant             |
| 70 | [1136C — Nastya Is Transposing Matrices](https://codeforces.com/problemset/problem/1136/C?utm_source=chatgpt.com)     | 1500   | Sorting, diagonal multisets, invariant      |
| 71 | [1495A — Diamond Miner](https://codeforces.com/problemset/problem/1495/A?utm_source=chatgpt.com)                      | 1200   | Sorting coordinates, optimal matching       |
| 72 | [1624D — Palindromes Coloring](https://codeforces.com/problemset/problem/1624/D?utm_source=chatgpt.com)               | 1400   | Frequency distribution, greedy              |
| 73 | [1648A — Weird Sum](https://codeforces.com/problemset/problem/1648/A?utm_source=chatgpt.com)                          | 1400   | Coordinate grouping, sorting, contribution  |
| 74 | [1759E — The Humanoid](https://codeforces.com/problemset/problem/1759/E?utm_source=chatgpt.com)                       | 1500   | Sorting enemies, greedy resource allocation |
| 75 | [1137A — Skyscrapers](https://codeforces.com/problemset/problem/1137/A?utm_source=chatgpt.com)                        | 1600   | Rank compression, sorting rows and columns  |

A few important distinctions:

- **1526C2** is the priority-queue problem to master. Use a min-heap to decide which previously selected negative element to remove.

- **1915F** is excellent for learning coordinate compression when implementing a Fenwick Tree over large values. Its official rating is 1500.&#x20;

  [image](https://www.google.com/s2/favicons?domain=https://codeforces.com\&sz=32)

  Codeforces+2

- **1566D2** is important for stable sorting and tie-breaking. Preserve original positions when equal values are encountered.

- **1137A** is useful for understanding how sorting creates compressed ranks across rows and columns.

## **8. Bonus challenges — above 1600**

These are optional. Attempt them after finishing the main sheet.

| #  | Codeforces problem                                                                                                    | Rating | Why you should solve it                        |
| -- | --------------------------------------------------------------------------------------------------------------------- | ------ | ---------------------------------------------- |
| B1 | [1249D1 — Too Many Segments (Easy Version)](https://codeforces.com/problemset/problem/1249/D1?utm_source=chatgpt.com) | 1800   | Interval sweep, greedy removal, priority queue |
| B2 | [1282C — Petya and Exam](https://codeforces.com/problemset/problem/1282/C?utm_source=chatgpt.com)                     | 1800   | Sorting events by time, greedy scheduling      |
| B3 | [1133E — K Balanced Teams](https://codeforces.com/problemset/problem/1133/E?utm_source=chatgpt.com)                   | 1800   | Sorting, two pointers, dynamic programming     |

These stretch your understanding of multiple techniques working together. The 1249D1 rating is currently 1800 despite its Easy Version label.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://codeforces.com\&sz=32)

Codeforces+1



## **9. Recommended completion order**

Don't randomly select problems. Follow this sequence.

## **Sorting learning stages**

1. **Stage 1 — Basic sorting and invariants**

   Problems 1–12

   1000–1400
2. **Stage 2 — Sorting + Greedy**

   Problems 13–25

   1000–1500
3. **Stage 3 — Sorting + Two Pointers and Matching**

   Problems 26–35

   1200–1600
4. **Stage 4 — Sorting + Binary Search**

   Problems 36–44

   1200–1600
5. **Stage 5 — Frequency and Counting**

   Problems 45–54

   1100–1600
6. **Stage 6 — Intervals and Events**

   Problems 55–62

   1200–1600
7. **Stage 7 — Priority Queue and Advanced Applications**

   Problems 63–75

   1200–1600
8. **Stage 8 — Stretch challenges**

   Bonus problems B1–B3

   1800

## **10. What you must know in C++ before completing this folder**

Make sure you are comfortable with these STL features:

| STL function / structure | Purpose                                        |
| ------------------------ | ---------------------------------------------- |
| `sort()`                 | Ordinary sorting                               |
| `stable_sort()`          | Preserve relative order of equivalent elements |
| `reverse()`              | Reverse an array or range                      |
| `greater<int>()`         | Descending sorting                             |
| Custom comparator        | Sort by multiple criteria                      |
| `pair` / `tuple`         | Store and sort multiple attributes             |
| `priority_queue`         | Efficient maximum/minimum extraction           |
| `multiset`               | Maintain sorted elements with duplicates       |
| `unique()`               | Remove consecutive duplicates after sorting    |
| `lower_bound()`          | Find first element not less than target        |
| `upper_bound()`          | Find first element greater than target         |

### **Custom comparator practice**

You should be able to write comparators like these without referring to tutorials:

```

#include <bits/stdc++.h>
using namespace std;

int main() {
    vector<pair<int, int>> a = {
        {2, 5}, {1, 8}, {2, 3}, {1, 4}
    };

    // Sort by first ascending,
    // then second descending.
    sort(a.begin(), a.end(),
        [](const auto& x, const auto& y) {
            if (x.first != y.first)
                return x.first < y.first;

            return x.second > y.second;
        }
    );

    for (auto [x, y] : a) {
        cout << x << " " << y << '\n';
    }
}

```

