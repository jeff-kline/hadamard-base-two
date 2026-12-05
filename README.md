# A base-two iterated-logarithm bound for Hadamard orders

Jeffery Kline

**Status: version 0.1.0 admitted 5 December 2026.** Independent expert review is pending. [Tagged preprint](https://github.com/jeff-kline/hadamard-base-two/releases/tag/v0.1.0) · [Version DOI](https://doi.org/10.5281/zenodo.24873383) · [All versions](https://doi.org/10.5281/zenodo.24873382) · [Admission record](ADMISSION.md)

For odd $q$, let $\tau(q)$ be the fewest times $q$ must be doubled to obtain the order of a real Hadamard matrix. Assuming Dirichlet GRH, we prove $\tau(q)\leq C\cdot 2^{\log^* q}$ for every positive odd $q$, where $\log^* q$ counts the base-two logarithms needed to bring $q$ down to 2. This improves Kolpakov's bound $C\cdot 3^{\log^* q}$. Dirichlet GRH has a Lean proof by Alpöge, with independent checks recorded by Sutherland. Kolpakov writes every integer as a sum of three smooth integers at each level of a recursion. We need three summands only at the root. Below it each input is a prime, and two summands suffice, provided their prime factors avoid the primes for which the previous level failed. The new input is a binary theorem. After forbidding any sufficiently thin set of primes, all primes in $[X/2,X]$ outside an exceptional set of power-saving size are sums of two integers with no forbidden factor and no prime factor above a fixed power of $\log X$. Base two is optimal for the recursive certificates of Section 5, which pay the full cost of every summand.

## What is new

Seberry Wallis showed that some power of two suffices for every odd $q$. Craigen, Livinskyi, and Du and Jiang bounded the exponent by smaller and smaller multiples of $\log q$. Mark reduced it to $O(\log q/\log\log q)$, and the author's preceding paper to $\exp(O(\sqrt{\log\log q}))$. Kolpakov then proved $C\cdot 3^{\log^* q}$. [Mark](https://aixiv.online/abs/2611.00465) · [Preceding paper](https://doi.org/10.5281/zenodo.24867900) · [Kolpakov](https://hexagonmath.org/abs/2612.00445)

1. **Base two for every odd $q$ (principal result, Theorem 1).** One ternary sum covers every target at the root. Below it, binary sums suffice when their factors avoid the exceptional primes of the preceding level. The number of levels grows with $q$, and each binary level doubles the cost instead of tripling it. A Hadamard order lies in every interval $(x,x+2^{O(2^{\log^* x})}]$ for large $x$.
2. **A quantitative binary filter (Theorem 2).** Under Dirichlet GRH, after excluding a prescribed thin set of prime factors, all but $O(X^{1-\rho\eta/8})$ primes in $[X/2,X]$ keep at least a constant times $\Psi(X,y)^2/X$ ordered representations by two $y$-smooth integers, with $y$ a power of $\log X$. The output exceptional set is thin enough to forbid at the next level, so the estimate can be iterated.
3. **Sharpness for recursive certificates (Theorem 4).** An elementary lower bound shows that recursive certificates which pay the full cost of every summand cannot beat base two. The construction above attains it. The optimal rate for $\tau(q)$ itself remains open.

The packet operations, the exact-length recovery and the base-three bound used for finite fallbacks are Kolpakov's. Lemma 3 adapts Drappeau and Shao's ternary count by excluding the forbidden primes. The search through 5 December 2026 found no earlier statement of the all-odd base-two bound or of the filter as stated. [Prior-art search](audit/prior-art.md) · [Historical bounds](audit/ladder.md)

## Earlier work and scope

Kolpakov's packets are sparse polynomial matrices with a product at fixed width and a sum of lengths that adds widths. Lagarias and Soundararajan's GRH estimates for exponential sums over smooth numbers give the major-arc main term of the binary filter. Harper's restriction estimates bound the moments, and Drappeau and Shao count the ternary representations at the root. Harper's minor-arc estimate with Fouvry and Tenenbaum's would remove GRH on the outer minor arcs, but not at intermediate denominators. Balog and Sárközy proved an almost-all binary theorem with much larger smooth parts. Jain, and Howe and coauthors, cover every large target with a fixed power of the target as smoothness bound for one or both summands. [Kolpakov](https://hexagonmath.org/abs/2612.00445) · [Lagarias–Soundararajan](https://arxiv.org/abs/1102.4911) · [Harper](https://arxiv.org/abs/1408.1662) · [Drappeau–Shao](https://arxiv.org/abs/1602.07885) · [GRH and the minor arcs](audit/harper.md)

The bound is asymptotic and its constant $C$ is not computed. Only the binary filter uses Dirichlet GRH; the ternary root and the certificate lower bound are unconditional. The sharpness theorem concerns the stated certificate model. A construction in which related summands share width lies outside it.

## Paper and verification

[Paper](paper/main.pdf) · [LaTeX source](paper/main.tex) · [Verification](VERIFICATION.md) · [Audit](audit/README.md)

| Claim | Status |
|---|---|
| Theorem 1, base two for every odd $q$, and the interval corollary | Proved on paper, assuming Dirichlet GRH |
| Theorem 2, quantitative binary filter | Proved on paper, assuming Dirichlet GRH |
| Lemma 3, ternary root with forbidden primes | Proved on paper, unconditional |
| Theorem 4, lower bound for certificates | Proved on paper, unconditional |
| Theorem 4, matching upper bound | Proved on paper, assuming Dirichlet GRH |

Run `make paper` to rebuild the paper. AI assisted with the mathematics, checks and exposition under the author's direction. Three fresh Codex agents checked the manuscript against the cited theorems; these are same-platform AI checks, not peer review. The audit inspected the formal GRH statements and Sutherland's verification record without rebuilding the Lean proof. [GRH verification record](https://math.mit.edu/~drew/grh/)

The repository is licensed under GPL-3.0-only. The paper itself (`paper/main.tex` and `paper/main.pdf`) is also available under CC BY 4.0.

## Citation

Jeffery Kline. *A base-two iterated-logarithm bound for Hadamard orders*. Version 0.1.0, 5 December 2026. [DOI 10.5281/zenodo.24873383](https://doi.org/10.5281/zenodo.24873383)

[Citation metadata](CITATION.cff) · [Corrections and version history](CORRECTIONS.md)
