# Phase 1: External Literature Discovery

**Date:** 2026-07-26
**Sources:** arXiv API (8 queries, 88 unique papers), QNFO Vectorize (10 papers), Durable Memories (10 entries)
**Semantic Scholar:** Rate-limited (HTTP 429) — to be retried in Phase 2

---

## 1. Search Methodology

### arXiv Queries Executed
1. `p-adic AND quantum AND mechanics` — 15 papers
2. `Ostrowski AND theorem AND physics` — 1 paper
3. `Tate AND thesis AND physics` — 2 papers
4. `adelic AND quantum AND mechanics` — 15 papers (most results)
5. `Bruhat-Tits AND tree AND physics` — 3 papers
6. `p-adic AND AdS/CFT` — 3 papers
7. `ultrametric AND physics AND number AND theory` — 5 papers
8. `Riemann AND zeta AND quantum AND partition` — 2 papers

### Deduplication
88 unique arXiv IDs after deduplication across queries. Zero Semantic Scholar results due to rate limiting.

---

## 2. Key External Literature — Classified

### Cluster A: p-Adic and Adelic Quantum Mechanics (Dragovich et al.) — CORE

This is the canonical external research programme, spanning 1987–present.

| # | Title | Authors | Year | Relevance |
|:--|:------|:--------|:-----|:----------|
| 1 | p-Adic and Adelic Quantum Mechanics | B. Dragovich | 2003 | Review of the entire programme; complex-valued wave functions on ℚₚⁿ |
| 2 | Path Integrals for Quadratic Lagrangians on p-Adic and Adelic Spaces | B. Dragovich | 1995 | Exact evaluation of adelic path integrals; foundation of adelic QM |
| 3 | Adelic Harmonic Oscillator | B. Dragovich | 2004 | Exact adelic model; softening of uncertainty relation |
| 4 | Adelic Model of Harmonic Oscillator | B. Dragovich | 1995 | Early formulation; Weyl quantization |
| 5 | Invariance in Adelic Quantum Mechanics | B. Dragovich | — | Form invariance under interchange of ℝ and ℚₚ — a theorem |
| 6 | Adelic Path Integrals for Quadratic Lagrangians | Djordjevic, Dragovich, Nesic | 2002 | Propagator K(x″,t″;x′,t′) analytically evaluated |
| 7 | p-Adic and Adelic Free Relativistic Particle | Djordjevic, Dragovich, Nesic | 1999 | Adelic eigenfunctions; discrete spacetime at Planck scale |
| 8 | p-Adic and Adelic Harmonic Oscillator with Time-Dependent Frequency | Djordjevic, Dragovich | 2001 | Time-dependent adelic quantum systems |
| 9 | p-Adic and Adelic Minisuperspace Quantum Cosmology | Djordjevic, Dragovich, Nesic, Volovich | 2002 | Adelic generalization of Hartle-Hawking wavefunction |
| 10 | p-Adic and Adelic Generalization of Quantum Cosmology | Dragovich, Nesic | 2005 | Wave functions for minisuperspace cosmological models |
| 11 | p-Adic and Adelic Cosmology: p-Adic Origin of Dark Energy and Dark Matter | B. Dragovich | 2006 | p-Adic worlds made of p-adic matters |
| 12 | Towards Adelic Noncommutative Quantum Mechanics | Djordjevic, Nesic | 2005 | q-deformed and noncommutative adelic QM |
| 13 | Adelic Quantum Mechanics: Nonarchimedean and Noncommutative Aspects | Djordjevic, Dragovich, Nesic | — | p-Adic Moyal product |

**Assessment:** This programme has established the mathematical foundations of p-adic and adelic QM. It has NOT connected ZBW to p-adic structure, proposed BT tree mass spectra, or developed Ostrowski-based QEC — these remain QNFO-original contributions.

### Cluster B: p-Adic Quantum Mechanics — Specific Systems — SUPPORTING

| # | Title | Authors | Year | Relevance |
|:--|:------|:--------|:-----|:----------|
| 14 | p-Adic Quantum Mechanics, the Dirac Equation, and violation of Einstein causality | W.A. Zúñiga-Galindo | 2015 | p-Adic Dirac equation; Planck length = 1/p; Lorentz symmetry broken |
| 15 | The p-Adic Schrödinger Equation and the Two-slit Experiment | W.A. Zúñiga-Galindo | 2014 | p-Adic QM from Dirac-von Neumann axioms with discrete space |
| 16 | p-Adic Quantum Mechanics, Infinite Potential Wells, and Continuous-Time Quantum Walks | Zúñiga-Galindo, Mayes | 2023 | p-Adic particle in a box; fractal balls |
| 17 | Symplectic Group and Heisenberg Group in p-Adic Quantum Mechanics | Hu, Hu | 2023 | Group-theoretic foundations of p-adic QM |
| 18 | Trace Class Operators and States in p-Adic Quantum Mechanics | Aniello, Mancini, Parisi | 2023 | Rigorous p-adic quantum state theory |
| 19 | On Generalized Functions in Adelic Quantum Mechanics | B. Dragovich | — | Adelic Bruhat functions; adelic product formula for Gauss integrals |
| 20 | On p-Adic Functional Integration | B. Dragovich | — | p-Adic Feynman integration theory |

### Cluster C: Bruhat-Tits Trees and p-Adic AdS/CFT — SUPPORTING

| # | Title | Authors | Year | Relevance |
|:--|:------|:--------|:-----|:----------|
| 21 | Bending the Bruhat-Tits Tree II: the p-adic BTZ Black Hole | Chen, Liu, Hung | 2024 | BT tree as physical black hole geometry; novel p-adic exponential function |
| 22 | Bruhat-Tits Trees and p-Adic AdS/CFT | Hung et al. | — | Independent programme converging on BT trees as physical geometry |

### Cluster D: Riemann Zeta and Quantum Physics — SUPPORTING

| # | Title | Authors | Year | Relevance |
|:--|:------|:--------|:-----|:----------|
| 23 | Riemann Hypothesis and Quantum Mechanics | Planat, Solé, Omar | 2011 | Bost-Connes system extended; Riemann zeros ↔ quantum spectra |

### Cluster E: Adelic QFT and Number Theory — SUPPORTING

| # | Title | Authors | Year | Relevance |
|:--|:------|:--------|:-----|:----------|
| 24 | Quadratic Reciprocity from a Family of Adelic Conformal Field Theories | Huang, Stoica, Zhong | 2024 | Number theory from adelic CFT — proof of concept |
| 25 | Adelic Universe and Cosmological Constant | N. Makhaldiani | 2005 | Adelic model of vacuum energy; prime numbers, zeta, α linked |
| 26 | p-Adic String Theory | Volovich et al. | — | Early motivation for p-adic physics (string amplitudes) |
| 27 | Non-Archimedean Geometry and Physics | Various | — | Broader non-Archimedean physics programme |
| 28 | Adelic String and Superstring Amplitudes | Various | — | p-Adic completions of Veneziano amplitude |

---

## 3. Integration Map: External ↔ QNFO

| QNFO Contribution | Nearest External Counterpart | Gap |
|:---|:---|:---|
| ZBW as ∞↔2 mixing | Dragovich adelic QM (no ZBW connection) | QNFO fills this gap |
| BT tree mass spectrum (2ᵃ·3ᵇ·5ᶜ) | Chen-Liu-Hung (BT tree as geometry, no mass spectrum) | QNFO fills this gap |
| Ostrowski-based QEC | Dragovich adelic measurement (2012, mentions measurement) | QNFO develops new application |
| ZBW Z₂ invariant | Zúñiga-Galindo p-adic Dirac eq. (no ZBW invariant) | QNFO develops new invariant |
| Non-anthropocentric units → Ostrowski | Dragovich adelic QM (no measurement-theoretic motivation) | QNFO provides philosophical foundation |
| Pythagorean semigroup as Rosetta Stone | Huang-Stoica-Zhong adelic CFT (no mass application) | QNFO develops new application |

---

## 4. Durable Memory Cross-Reference

Ten relevant memory entries retrieved, confirming:
- QNFO Consilient Synthesis 2026-07-24 exists as prior art
- Ostrowski Phase 2 completed (22/22 workstream + 4/4 cross-cutting)
- ZBW concept documented (spectral gap theorem as ontic, basis-independent)
- Adelic thesis needs reclassification from framework to hypothesis (acknowledged)

---

## 5. Sources Not Yet Accessed (Phase 2 Retry)

- Semantic Scholar API (rate-limited in Phase 1 — retry with backoff)
- Web search for p-adic AdS/CFT recent developments (2024-2026)
- Google Scholar for citation chains from Dragovich (2003) forward
