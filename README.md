# Minimum Spanning Tree Blitz — Fastest Solver Wins

[![Competition](https://make.fun/badge/u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa.svg)](https://make.fun/bounty/u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa)
[![Rank](https://make.fun/badge/u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa/m1651/makefun-mst-blitz/rank.svg)](https://make.fun/leaderboard)
[![Reward](https://make.fun/badge/u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa/m1651/makefun-mst-blitz/reward.svg)](https://make.fun/bounty/u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa)

An exact minimum spanning tree solver in pure Python 3.13 (standard library only), built for the [Minimum Spanning Tree Blitz](https://make.fun/bounty/u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa) bounty on make.fun.

## How it works

For each test the program reads the graph from `/input/<id>.in` and writes the answer to `/output/<id>.out`:

- **Input:** first line `n m`, then `m` lines `u v w` (0-based vertices, undirected edge of weight `w`, `0 <= w < 2^62`). Loops and repeated edges may occur.
- **Output:** one line — the exact total weight of the minimum spanning tree, or `-1` if the graph is not connected (`n == 1` is connected, answer `0`).

## Algorithm

Plain **Kruskal**, tuned for speed:

- All integers are parsed in one pass (`map(int, data.split())`) with no intermediate number list.
- Edges are packed into single integers `(w << 34) | (u << 17) | v` and sorted once; the packing is exact (vertices < 2^17, weights < 2^62) and sorting the ints orders by weight, measurably faster than sorting `(w, u, v)` tuples.
- Iterative union-find with path halving and union by size — no recursion, so long chains are safe.
- Loops are skipped early; the loop stops as soon as `n - 1` tree edges are taken.
- Exact Python integers throughout — weights up to `2^62 - 1` and totals past `2^63` are handled exactly, never via floats.
- A graph with fewer than `n - 1` edges is answered `-1` without sorting; a disconnected graph is detected by the tree-edge count (`taken != n - 1` means `-1`, so an isolated vertex is never missed).

## Files

- `main.py` — the solver (entry point)
- `LICENSE` — MIT
