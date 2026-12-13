# PageRank — C Implementation

**University project** · IATIC5, ISTY (Université Paris-Saclay) · 2022  
**Author:** Duy Dang  
**Documentation enriched retrospectively, December 2026. The historical code and results are preserved exactly as submitted.**

---

## Overview

Implementation of the PageRank algorithm in C, applied to a real Facebook social graph from the [Stanford SNAP dataset](http://snap.stanford.edu/data/egonets-Facebook.html).  
The program builds a sparse transition matrix, runs power iteration until convergence, and ranks all 4,039 nodes by importance score.

A secondary analysis sweeps the damping factor from 0.00 to 1.00 (step 0.01) and records its effect on convergence speed, exported as gnuplot graphs.

---

## Algorithm

PageRank models a random web surfer: at each step, with probability *d* (the damping factor), the surfer follows a link; with probability *1 − d*, they jump to a random page.

The score vector **r** is computed by power iteration:

```
r(t+1) = d · M · r(t) + (1 − d) · e / N
```

where **M** is the column-stochastic transition matrix, **e** is the all-ones vector, and *N* is the number of nodes.

```mermaid
flowchart TD
    A[Read edge list\ndoc/facebook_combined.txt] --> B[Build sparse matrix\ntriplet format: row, col, val]
    B --> C[Normalize columns\ncolumn-stochastic M]
    C --> D[Initialize r = 1/N for all nodes]
    D --> E{L2 distance\nr_new vs r_old\n< TOLERANCE?}
    E -- No --> F[r_new = d·M·r + 1−d · teleport]
    F --> E
    E -- Yes --> G[Sort nodes by score]
    G --> H[Write classementPage.txt]
```

**Convergence criterion:** `TOLERANCE = 1e-20` (L2 norm between successive vectors).

---

## Dataset

| Property | Value |
|---|---|
| Source | SNAP Stanford — Facebook ego networks |
| File | `doc/facebook_combined.txt` |
| Nodes | 4,039 |
| Edges | 88,234 |
| Format | Undirected edge list (one `src dst` pair per line) |

---

## Project structure

```
PageRank/
├── PageRank.c          # Algorithm: matrix construction, power iteration, sorting
├── PageRank.h          # Data structures: Matrice (triplet), Transition, Resultat, VecteurSort
├── main.c              # Entry point: sweeps damping from 0.00 to 1.00
├── makefile
├── doc/
│   ├── facebook_combined.txt   # Input graph (SNAP dataset)
│   └── email-Eu-core-department-labels.txt  # Secondary dataset (unused in main run)
└── resultat/
    ├── classementPage.txt          # Node rankings for each damping value
    ├── damping_NbExecution.txt     # Iterations to converge per damping value
    ├── damping_temps.txt           # Wall time per damping value
    ├── script_damping_NbExecution.gp
    ├── script_damping_temps.gp
    └── png/
        ├── damping_NbExecution.png
        └── damping_temps.png
```

---

## Build and run

Requires `gcc` and `make`. On Linux/macOS:

```sh
make          # compiles and immediately runs on the Facebook graph
make script   # regenerates gnuplot graphs (requires gnuplot)
make valgrind # runs with full memory leak detection
make clean    # removes .o and binary
```

The Makefile links with `-lm` (required for `sqrt` in convergence check). `-Wall` is commented out in the submitted version.

---

## Sample output

`resultat/damping_NbExecution.txt` records iterations to convergence as damping *d* increases:

```
0.00    2
0.10   16
0.50   29
0.85   36
1.00   44
```

Higher damping → slower convergence, as the teleportation term (which accelerates mixing) shrinks.

---

## Known bug

**Function:** `initVecteur(int version, int dumping)` in `PageRank.c`  
**Declaration:** `double* initVecteur(int version, int dumping)` — `dumping` is typed as `int`.  
**Call site:** `calculeVecteur(Transition t, double dumping)` calls `initVecteur(version, dumping)` passing a `double`.

C silently truncates the `double` argument (e.g. 0.85) to `int` (→ 0) at the call.

Inside `initVecteur`:
```c
double jumping = 1 - dumping;  // 1 - 0 = 1.0 instead of 1 - 0.85 = 0.15
```

The teleportation vector (`version == 2` path) is multiplied by `jumping = 1.0` instead of `0.15`, making it **6.67× too large**.

The matrix multiplication step — `multiplicationVecteurConstante(t, vecteur, dumping)` — receives the original `double` from `calculeVecteur` directly and is unaffected.

**Consequence:** Only the teleportation term is wrong. The ranking order in `classementPage.txt` may still be approximately meaningful (high-degree hub nodes still rank near the top), but the absolute PageRank values are incorrect for all non-zero damping runs.

---

## Context

Written as coursework for the IATIC5 program (computer science and telecommunications) at ISTY, Université Paris-Saclay, in 2022. The code, results, and bug are preserved exactly as submitted.
