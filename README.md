# 11. Position Pure - Linear-Time Permutation Unranking Algorithm

## Classification
- **Category:** Rare Algorithm / Combinatorics
- **Authors:** Yusheng Hu
- **Year:** 2026
- **DOI:** 10.5281/zenodo.18170157
- **Source:** GitHub (`Yusheng-Hu/Position-Pure-Algorithm`)

## The Algorithm

The **Position Pure (PP)** algorithm provides **linear-time ranking and unranking** of permutations. This means it can, in O(n) time:
- **Rank**: Given a permutation, find its position in the lexicographic ordering
- **Unrank**: Given a position, generate the corresponding permutation

### Performance

| Implementation | Speed vs itertools | Notes |
|---------------|-------------------|-------|
| Python (PyPy3) | **1.4x - 2x faster** | Outperforms C-optimized stdlib |
| C++ (highest perf) | Significantly faster | For production use |
| Myrvold-Rus | Baseline | Previous best known |

## Implementation Details

### C++ Implementation (89.1%)
- `Position_unrank`, `Position_rank`, `PositionPure_unrank`, `PositionPure_rank`
- High-performance reference implementation in `permPure_full.cpp`
- Zero-allocation design for performance-critical paths

### Python Implementation (10.9%)
- `pp_iter.py` -- iterative linear-time unranking
- Drop-in replacement for itertools.permutations
- Tested with PyPy3 for fair comparison against C-optimized stdlib

### Interactive Visualization
- Web-based demo at project homepage
- Visualizes permutation generation step-by-step

## Where to Find

- **GitHub**: https://github.com/Yusheng-Hu/Position-Pure-Algorithm
- **Homepage**: https://yusheng-hu.github.io/Position-Pure-Algorithm/PositionPure.html
- **DOI**: 10.5281/zenodo.18170157
- **Zenodo**: Full archive with all versions (v1.0.0 - v1.3.0)

## Significance

- First linear-time permutation unranking algorithm of its class
- Significant for combinatorics, cryptography, and search algorithms
- Shows that Python's itertools can be outperformed with better algorithmic design
- C++ version suitable for high-performance computing applications
