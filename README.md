<p align="center">
  <img src="hero.png" alt="ex(124; {C3, C4}) >= 630 extremal girth-5 graph" width="100%" />
</p>

<p align="center">
  <a href="https://doi.org/10.5281/zenodo.25551377"><img src="https://zenodo.org/badge/DOI/10.5281/zenodo.25551377.svg" alt="DOI 10.5281/zenodo.25551377" /></a>
</p>

# New Extremal Girth-5 Graph Lower Bound: ex(124; {C₃, C₄}) ≥ 630

An explicit, independently machine-verified simple undirected graph on **n = 124** vertices with **630** edges and **girth 5** (zero triangles C₃, zero 4-cycles C₄), strictly improving the published lower bound for [OEIS A006856](https://oeis.org/A006856):

| Metric | Value |
|---|---|
| Order (n) | **124** |
| Size (edges) | **630** (**+1** over previous record **629**) |
| Girth | **5** (C₃ = 0, C₄ = 0) |
| Connectivity & Diameter | Connected, diameter **3** |
| Degree Distribution | `{9: 18, 10: 68, 11: 38}` |
| Previous Published Bound | `629` ([Goedgebeur, Jooken, Joret & Van den Eede, arXiv:2508.05562v2](https://arxiv.org/abs/2508.05562)) |
| Companion Records | [ex(198; {C₃, C₄}) ≥ 1167](https://github.com/TheLarkInn/ex-198-girth5-1167) (`DOI: 10.5281/zenodo.25551382`), [ex(199; {C₃, C₄}) ≥ 1174](https://github.com/TheLarkInn/ex-199-girth5-1174) (`DOI: 10.5281/zenodo.25569824`) |
| Zenodo DOI | [`10.5281/zenodo.25551377`](https://doi.org/10.5281/zenodo.25551377) |
| Formal Verification | Lean 4.36.0 pure kernel (`decide +kernel`, zero Mathlib, zero `sorryAx`, zero `native_decide`) |

---

## Methodology

In *Improved lower bounds on the maximum size of graphs with girth 5* ([arXiv:2508.05562v2](https://arxiv.org/abs/2508.05562), companion dataset [`AGT-Kulak/searchMaxSizeMinGirth`](https://github.com/AGT-Kulak/searchMaxSizeMinGirth)), multi-pass up/down local search over $n \in \{50, \dots, 203\}$ initializes each order-$n$ upward pass by adding an **isolated vertex** to near-extremal graphs of order $n - 1$ and applying greedy priority edge additions followed by randomized edge deletion/re-insertion.

### Exact Bit-Parallel Color-Class Distance ≥ 3 Vertex Lift

Given any girth-≥ 5 graph $G$ on $n - 1$ vertices, a new vertex $v_{n-1}$ can be attached to a subset $S \subseteq V(G)$ without introducing a $C_3$ or $C_4$ **if and only if** every pair of distinct vertices $u, w \in S$ satisfies:
1. $uw \notin E(G)$ (forbids triangles through $v_{n-1}$), and
2. $N_G(u) \cap N_G(w) = \emptyset$ (forbids 4-cycles through $v_{n-1}$) — equivalently, $\mathrm{dist}_G(u, w) \ge 3$.

Finding the **exact maximum-degree girth-≥ 5 one-vertex extension** of $G$ is therefore equivalent to solving **Maximum Clique** on the distance-≥ 3 compatibility graph $H(G)$, where $u \sim_H w \iff \mathrm{dist}_G(u, w) \ge 3$:

1. **Bit-Parallel Compatibility Construction:** For each vertex $u$, its forbidden set $N_G[u] \cup N_G^2(u)$ is computed via bitwise OR across `2 x UInt64 (128-bit)` adjacency words; complementing yields $N_H(u)$ directly.
2. **Greedy Sequential Bitmask Coloring Upper Bound (Tomita / MCS style):** Inside the branch-and-bound clique search, the active candidate set $P$ is partitioned into independent sets $C_1, \dots, C_k$ in $H(G)$ via bitmask peeling (`avail &= ~H[v]`). Since any clique picks at most one vertex per color class, the branch is pruned immediately whenever $\mathrm{depth} + k \le \mathrm{best}$, and branching iterates strictly from the highest color class downward.
3. **Target-Threshold Lower-Bound Pruning:** When lifting from an order-$(n-1)$ graph with $m$ edges against a known order-$n$ record $R$, initializing $\mathrm{best} = R - m$ prunes every non-record-breaking branch immediately.
4. **Exact Extension Found:** Lifting across the extremal order-123 pool ($m = 621$) yielded an exact pairwise distance-≥ 3 independent set of size **9**, directly producing a girth-5 graph on $n = 124$ vertices with $621 + 9 = 630$ edges.

### Machine-Checked Formal Proof (Zero-Mathlib Lean 4.36.0 Pure Kernel)

To eliminate any possibility of verification bugs, `ex_124_girth5_630_cert.lean` encodes the entire adjacency matrix as `2 x UInt64 (128-bit)` SWAR bit-planes in standalone Lean 4.36.0 (with **zero external imports / zero Mathlib**), verifying:
- exact dimensions (`cert_size`),
- symmetry, irreflexivity, and zero out-of-range bits (`cert_simple_sym`),
- exact edge count $\sum_v \deg(v) = 1,260 \implies |E| = 630$ (`cert_edges_630`), and
- for all unordered pairs $u < v$: zero common neighbors if $u \sim v$ (no $C_3$) and at most one common neighbor if $u \not\sim v$ (no $C_4$), proved via chunked `decide +kernel` (`cert_g5_c*`).

`#print axioms` confirms zero `sorryAx` and zero `Lean.ofReduceBool` (`native_decide`) — only standard foundational axioms (`propext`, `Classical.choice`, `Quot.sound`), and zero axioms for `cert_size`.

---

## Independent Verification (1 Command)

### 1. Zero-Dependency Python Verifier
```bash
python verify.py
```

### 2. Optional NetworkX One-Liner
```bash
python -c "import networkx as nx; G=nx.from_graph6_bytes(open('ex_124_girth5_630.g6','rb').read().strip()); print('|V|=',G.number_of_nodes(),'|E|=',G.number_of_edges(),'girth=',nx.girth(G))"
```

### 3. Lean 4.36.0 Pure-Kernel Certificate (~31s, no Mathlib required)
```bash
lean ex_124_girth5_630_cert.lean
```

---

## Artifact Checksums (SHA-256)

| File | SHA-256 |
|---|---|
| `ex_124_girth5_630.g6` | `5e828ca5433f927745e732c55c1c1924f2841407532652b84bdaa41de3a7453a` |
| `ex_124_girth5_630_cert.lean` | `97fdc2eab9edb6fa1cf97fc15ea4f08bd4ff23faa02f85524f710bc65890d8df` |

---

## Citation & License

### BibTeX
```bibtex
@dataset{larkin2026ex124girth5,
  author    = {Sean Larkin},
  title     = {New Extremal Girth-5 Graph Lower Bound: ex(124; {C3, C4}) >= 630 (Lean 4.36.0 Pure-Kernel Verified)},
  year      = {2026},
  publisher = {Zenodo},
  doi       = {10.5281/zenodo.25551377},
  url       = {https://doi.org/10.5281/zenodo.25551377}
}
```

Dedicated to the public domain under **CC0 1.0 Universal** (`LICENSE`).
Builds directly on the open dataset and problem formulation of:
- J. Goedgebeur, J. Jooken, G. Joret, and T. Van den Eede, *Improved lower bounds on the maximum size of graphs with girth 5*, [arXiv:2508.05562](https://arxiv.org/abs/2508.05562) (2025).
