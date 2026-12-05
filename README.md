# A base-two iterated-logarithm bound for Hadamard orders

Jeffery Kline · Private preprint for author review · 5 December 2026

Assuming Dirichlet GRH, every positive odd integer $q$ is the odd part of a real Hadamard order $2^e q$ with $e\le C 2^{\log^* q}$ for an absolute constant $C$. This improves Kolpakov's base-three upper bound. Here $\log^* q$ counts how many base-two logarithms are needed to reach two or less. [Paper](paper/main.pdf) · [TeX source](paper/main.tex) · [Pre-release audit](audit/README.md)

## What is new

1. **Base two for every odd part.** One ternary sum covers every target at the root. Below it, binary sums suffice when their factors avoid the exceptional primes from the preceding stage. The packet operations and exact-length recovery are due to [Kolpakov](https://hexagonmath.org/pdf/2612.00445v2).
2. **A quantitative binary filter.** Under Dirichlet GRH, after excluding the prescribed thin set of prime factors, all but $O(X^{1-\rho\eta/8})$ primes on the dyadic interval retain at least a constant times $\Psi(X,y)^2/X$ ordered smooth representations. Theorem 2 gives the cutoffs and uniformity needed to iterate the estimate.
3. **Sharpness for recursive certificates.** A matching elementary lower bound applies to the paper's certificate model, which charges the full cost of every child. The optimal rate for the Hadamard exponent itself remains open.

The search through 5 December found no earlier statement of the all-odd base-two bound or the quantitative filter as stated. [Prior-art search](audit/prior-art.md) · [Historical bounds](audit/ladder.md)

## Dependency and checks

The binary filter invokes Dirichlet GRH through Lagarias and Soundararajan. The ternary root and the certificate lower bound are unconditional. Three fresh Codex contexts checked the actual manuscript, with a coordinator reviewing their findings. Independent human review is pending. The audit inspected the formal GRH statements and Sutherland's verification record. The Hadamard proof is a paper proof. [Audit and manuscript hashes](audit/README.md) · [GRH verification record](https://math.mit.edu/~drew/grh/)
