---
title: "Organization"
---

Some general information about our meetings.

We plan to meet weekly for about 90 minutes per session. There is currently a poll running to find a slot. 

We plan to base our sessions on the following literature.

- Zuiddam, *Tensors and their applications*, Trento 2025 lectures L1–L9 — https://staff.fnwi.uva.nl/j.zuiddam/talks/trento2025/lec1.pdf (… `lec9.pdf`)
- Wigderson & Zuiddam, *Asymptotic spectra: Theory, applications, and extensions*, Bull. AMS 63 (2026) 199–331 — https://doi.org/10.1090/bull/1880
- OpenAI, *An Upper Bound of 9/4 for the Matrix Multiplication Exponent* (2 Oct 2026) — https://github.com/openai/math/blob/main/preprints/Matrix-Multiplication-Nine-Fourths-October-2-2026/paper.pdf
- OpenAI, *The matrix multiplication exponent is nine fourths* (24 Nov 2026) — https://github.com/openai/math/blob/main/preprints/The-matrix-multiplication-exponent-is-nine-fourths-November-24-2026/paper.pdf
- OpenAI, *Euclidean geometry in the asymptotic spectrum of tensors* (24 Nov 2026) — https://github.com/openai/math/blob/main/preprints/Euclidean-geometry-in-the-asymptotic-spectrum-of-tensors-November-24-2026/paper.pdf
- Amanov, van den Berg & Zuiddam, *Multiplying matrices via polynomials: exposition and barriers* (2026) — https://arxiv.org/abs/2610.30054
- Christandl, Vrana & Zuiddam, *Universal points in the asymptotic spectrum of tensors*, JAMS 36 (2023) — https://doi.org/10.1090/jams/996 (free: https://arxiv.org/abs/1709.07851)
- Christandl, Vrana & Zuiddam, *Asymptotic tensor rank of graph tensors: beyond matrix multiplication*, Comput. Complexity 28 (2019) — https://doi.org/10.1007/s00037-018-0172-8 (free: https://arxiv.org/abs/1609.07476)
- Bridson & Haefliger, *Metric Spaces of Non-Positive Curvature* (1999) — https://doi.org/10.1007/978-3-662-12494-9
- Sturm, *Probability measures on metric spaces of nonpositive curvature*, Contemp. Math. 338 (2003) — https://doi.org/10.1090/conm/338/06080
- Batcher, *Sorting networks and their applications* (1968) — https://doi.org/10.1145/1468075.1468121
- Mendel & Naor, *Nonlinear spectral calculus and super-expanders*, Publ. Math. IHÉS 119 (2014) — https://doi.org/10.1007/s10240-013-0053-2
- Meinrenken, *Clifford Algebras and Lie Theory* (2013) — https://doi.org/10.1007/978-3-642-36216-3
- Khoruzhii, note on the crossing identity — link not found (see the Euclidean-geometry paper's bibliography)
- Christandl, blog post — local file `papers/Christandl - …md`
- O'Donnell, two lectures on OpenAI's circuit lower bounds (YouTube) — link not found (see `odonell-youtube.md`)

The following is a rough outline of how the material might be treated over the span of 10 sessions. Of course nothing is set in stone and we will probably modify this plan based on our progress.

| # | Title | Main reading | Level |
|---|---|---|---|
| 1 | Tensors, restriction, rank, border rank | Zuiddam L1 | basic |
| 2 | Matrix multiplication, $\omega$, asymptotic rank | Zuiddam L2; 9/4 paper §1.1, §2.3–2.4 | basic |
| 3 | Strassen's asymptotic spectrum duality | Zuiddam L4 + L6; Wigderson–Zuiddam §2–3 | intermediate |
| 4 | Points of the spectrum; quantum functionals | Zuiddam L5, L7, L8; WZ §4.5 | intermediate |
| 5 | **Upper bound** $\omega \le 9/4$ via polynomial multiplication | OpenAI Oct-2 paper; ABvZ §3–4 | intermediate |
| 6 | Prices: a metric geometry inside the spectrum | Geometry paper §1–2; 9/4 paper §1.3, §3 | intermediate/advanced |
| 7 | **Lower bound I**: from a strict saving to a contradiction | 9/4 paper §1.2, §1.4, §2, §4 | advanced |
| 8 | **Lower bound II**: why $\omega < 9/4$ would compress networks | 9/4 paper Parts I–IV (selected) | advanced |
| 9 | Euclidean geometry I: CAT(0) and the mean-width law | Geometry paper §3–6 | advanced |
| 10 | Euclidean geometry II: existence of flats; outlook | Geometry paper Parts II–III | advanced (survey level) |

```mermaid
flowchart TD
    S1["S1 · Tensors, ranks"] --> S2["S2 · ω, border / asymptotic rank"]
    S2 --> S3["S3 · Asymptotic spectrum duality"]
    S3 --> S4["S4 · Spectral points & QIT"]
    S4 --> S5["S5 · Upper bound ω ≤ 9/4"]
    S4 --> S6["S6 · Prices: geometry in the spectrum"]
    S6 --> S7["S7 · Lower bound I: the contradiction scheme"]
    S7 --> S8["S8 · Lower bound II: why a strict saving below 9/4 compresses networks<br/><b>culmination: ω = 9/4</b>"]
    S8 --> S9["S9 · Euclidean geometry I: CAT(0) and mean width<br/>(proofs of what S6–S8 assumed)"]
    S9 --> S10["S10 · Euclidean geometry II: existence of flats, compression, outlook"]

    classDef basics fill:#e8f1fb,stroke:#3b6ea5,color:#000;
    classDef upper fill:#eaf6ea,stroke:#3c8a3c,color:#000;
    classDef lower fill:#fdecea,stroke:#b3412f,color:#000;
    classDef geom fill:#f3ecfa,stroke:#6c4a9e,color:#000;
    class S1,S2,S3,S4 basics;
    class S5 upper;
    class S6,S7,S8 lower;
    class S9,S10 geom;
    style S8 stroke-width:3px
```

