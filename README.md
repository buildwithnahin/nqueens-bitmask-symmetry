# N-Queens (Hard Mode): Bitmask + Symmetry Solver

Place N queens on an N×N chessboard so that no two queens attack each other.
Hard mode: **count solutions fast** (up to N = 14), and optionally **print solutions** for smaller N.

This repo focuses on *thinking clearly* with:
- recursion tree (backtracking)
- bitmask pruning (O(1) conflict checks)
- symmetry (cut search roughly in half)

---

## What you’ll build
Two modes (you can implement one or both):

### 1) Fast Counting Mode (recommended for N ≤ 14)
Return the number of valid boards without printing them.

### 2) Solution Output Mode
Print all solutions (usually only practical for small N, e.g., N ≤ 10) in:
- board format (Q and .)
- or as an array: `col[row] = column`

---

## Core idea (how to think)
At row `r`, you choose a column `c` for the queen.
You must ensure it doesn’t conflict with previously placed queens:

Conflicts come from:
- same column
- main diagonal (r - c)
- anti diagonal (r + c)

### Bitmask representation
Maintain three bitmasks:
- `cols`  : columns already occupied
- `diag1` : main diagonals occupied
- `diag2` : anti diagonals occupied

At row `r`, the available positions are computed with bit tricks:
- `available = ~(cols | diag1 | diag2) & mask`
where `mask = (1<<N) - 1`.

Pick the lowest set bit repeatedly:
- `bit = available & -available`
then recurse with:
- `cols'  = cols  | bit`
- `diag1' = (diag1 | bit) << 1`
- `diag2' = (diag2 | bit) >> 1`

This turns “try every column” into “try only safe columns”.

---

## Symmetry optimization (big speedup)
The board is symmetric by mirroring left-right.

For counting:
- Try placing the first queen only in the first half of columns.
- Mirror those solutions → multiply by 2.
- If N is odd, handle the middle column separately (not doubled).

This reduces the recursion tree massively for larger N.

---

## Complexity notes
- Worst-case is still exponential, but pruning + symmetry makes N=14 very fast in C++.
- Printing all solutions is heavy; counting is the real “hard mode” goal.

---

## Suggested project structure
.
├── src/
│   ├── main.cpp
│   ├── solver.cpp
│   └── solver.hpp
├── README.md
├── LICENSE
└── .gitignore

---

## Input / Output format (suggestion)
### Option A: Simple CLI
Input: `N`
Output:
- `count = ...`
- optionally: solutions

### Option B: Multiple N values
Input: several N values
Output: one count per line

---

## Implementation checklist
- [ ] Backtracking recursion by row
- [ ] Bitmask available positions
- [ ] Fast counting function
- [ ] Symmetry optimization at row 0
- [ ] Optional: store placements to print a solution
- [ ] Optional: pretty board printer
- [ ] Add tests for N=1..10 (counts)

---

## Known counts (for testing)
Use these to verify correctness:
N=1 → 1
N=2 → 0
N=3 → 0
N=4 → 2
N=5 → 10
N=6 → 4
N=7 → 40
N=8 → 92
N=9 → 352
N=10 → 724
N=11 → 2680
N=12 → 14200
N=13 → 73712
N=14 → 365596

(If your outputs match these, your solver is almost certainly correct.)

---

## License
MIT (recommended for simple algorithm repos).
