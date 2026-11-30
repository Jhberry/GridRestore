# CPSC 335 Final Project Report

Export this file as a PDF named `Report_<Theme>_<LastName1>_<LastName2>.pdf` and submit it on Canvas.

## 1. Team and project

- **Project** GridRestore
- **Student A (Parts 1, 2, 3, 7)** Joshua Berry
- **Student B (Parts 4, 5, 6)** Nathan Hoang

**Why we chose GridRestore** 

We chose GridRestore because there have been a lot of power outages, and we are interested in understanding how crews prioritize which outages to fix first.

## 2. Links

- **Live app** [Team — insert the Streamlit Community Cloud URL after deployment.]
- **GitHub repository** [Jhberry/GridRestore](https://github.com/Jhberry/GridRestore). 

## 3. Self-check result

The current checkout passes Parts 1–8. The shortcut check passes.

![alt text](image.png)

## 4. Big-O table

| Part | Function | Time complexity | One sentence: why |
|---|---|---|---|
| 1 | `build_index` | O(n) | Each record is checked once using dictionary and set lookups. |
| 2 | `merge_sort` | O(n log n) | The list is divided into smaller halves, and each level takes O(n) time to merge. |
| 2 | `lower_bound` | O(log n) | The search area is cut in half with each comparison. |
| 3 | `MinHeap.push` / `pop` | O(log n) | An item moves up or down the heap, one level at a time. |
| 4 | `greedy_select` | `O(n log n)` | Merge sort ranks the jobs by points per hour, followed by one linear pass that takes jobs as they fit. |
| 5 | `dp_select` | `O(nC)` | The table considers up to `C + 1` capacities for each job, followed by a single backward pass to recover the selected jobs. |
| 6 | `bfs_reachable` | `O(V + E)` | Each reachable vertex is queued once, and visiting it scans its adjacency list once. |
| 6 | `dijkstra` | `O((V + E) log V)` | The algorithm checks outgoing road links and uses the min-heap to process candidate distances at logarithmic cost per heap operation. |
| 6 | `mst_kruskal` | `O(V + E log E)` | The algorithm initializes one set per vertex, sorts the edges by cost, and checks each edge with union-find. |
| 7 | `kmp_search` | O(n + m) | The LPS table takes O(m) to build, and searching the text takes O(n). |
| 8 | `tour_brute_force` | `O(n · n!)` | There are `n!` stop orders, and scoring each order visits all `n` stops and includes the return leg. |
| 8 | `tour_heuristic` | `O(n² + p · n²)` | Nearest neighbor scans the remaining stops at each step, and each 2-opt pass checks all pairs of segment endpoints with constant-time cost calculations. |

## 5. Doubling test (Speed report tab)

Both tables come from one local run of the GridRestore **Speed report** tab. The app reports the fastest of three runs for each input size.

### Merge sort

| Records | Time (seconds) | Ratio to previous size |
|---:|---:|---:|
| 2,000 | 0.002779 | — |
| 4,000 | 0.006149 | 2.21 |
| 8,000 | 0.013210 | 2.15 |
| 16,000 | 0.028491 | 2.16 |
| 32,000 | 0.060308 | 2.12 |

Doubling the input increased runtime by **2.12–2.21×**. This is consistent with `O(n log n)` because doubling `n` doubles the work at each merge level and adds a level of recursion.

### Dynamic programming

| Capacity (40 jobs fixed) | Time (seconds) | Ratio to previous size |
|---:|---:|---:|
| 250 | 0.000403 | — |
| 500 | 0.000872 | 2.16 |
| 1,000 | 0.001855 | 2.13 |
| 2,000 | 0.003905 | 2.10 |
| 4,000 | 0.007879 | 2.02 |

Doubling the capacity increased runtime by **2.02–2.16×**. The results are consistent with `O(nC)` because the number of jobs stays fixed while the number of capacity columns roughly doubles. The smallest timings are below a millisecond, where small fluctuations have a larger effect on the ratio.

## 6. Greedy vs dynamic programming

In **Plan one crew shift**, an **8-hour shift** with **30 candidate outages** gives greedy **1,847 restoration points** and dynamic programming **1,974 points**. Both plans use all eight hours. The plans share two repairs that take five hours together. Greedy uses the remaining three hours on three jobs worth 376 points total. Dynamic programming uses those hours for hospital outage `OUT-1028`, worth 503 points, which improves the score by **127**.

## 7. The NP-hard part

**Five-second benchmark.** On the local Mac, exact search took about 0.005 seconds for 7 stops, 0.040 seconds for 8, 0.389 seconds for 9, and 4.144 seconds for 10. The first three figures are medians of three runs. The 10-stop case was timed once. The benchmark used the GridRestore road network, with shortest-path distances computed before timing. Ten was the largest case tested under five seconds. The Streamlit app caps exact search at nine stops, so the 10-stop timing calls the solver directly in Python.

**Route comparison.** With the app’s default seven stops, the heuristic and exact solver both find a **90-minute** round trip from the Main Substation. The gap is **0 minutes** for that selection.

With 50 stops, the exact solver would need to check `50!`, or roughly `3 × 10⁶⁴`, possible visit orders. It must also add up the travel time for every order it tries. The heuristic can produce a route by checking local improvements without enumerating every order.

## 8. Limitations

1. The app uses simulated outages and fixed repair and drive times. Actual restoration work can change as crews find new damage or roads close.
2. The line-failure view tests a single break in the modeled minimum spanning tree. A real utility can have redundant lines and switching options that change which neighborhoods lose power after a failure.

## 9. Contributions

**Student A** I worked on Parts 1, 2, 3, and 7 of the project. I implemented the hash table, merge sort, binary search, MinHeap, and KMP search. I also tested my functions to make sure they worked correctly with the project.

**Student B** My portion covers the greedy and dynamic programming repair planners and the graph algorithms for drive routes, network cost, and line failures. I verified the planning and graph results with the project self-check and the app, including the 8-hour shift comparison, and helped implement and test the two tour solvers in Part 8.
