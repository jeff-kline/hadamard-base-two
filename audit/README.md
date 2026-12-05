# Cold pre-release audit of the base-two paper

**5 December 2026. The proof review passes for the claims as stated.** The filter and the all-odd bound follow under Dirichlet GRH. The ternary root and the certificate lower bound are unconditional. The matching certificate upper bound uses the filter. The only proof edits needed for clarity concerned the choice of an absolute constant, the version of a citation, and an explicit cost identity. No theorem statement changed. The [revised paper](../paper/main.pdf) is a private draft pending author release. External human peer review remains outstanding.

## What was reviewed

Three fresh Codex contexts each received a statement and definitions, wrote and hashed a statement-only attack, then reviewed the actual [TeX manuscript](reviewed/main.tex) and primary source theorems. The [original reading copy](reviewed/main.pdf) is preserved. The coordinator had participated in drafting and checked the interfaces, adjudicated the findings, ran the source search, edited the paper and checked the final build. The three reviewers were cold to the paper and earlier verdicts, and all used the same AI platform. An initial unsuccessful attack did not count as a proof check. No human or cross-provider audit is represented by these reports.

| Claim | Verdict and decisive check | Evidence |
|---|---|---|
| Theorem 2, quantitative filter | Verified under Dirichlet GRH, including multiplicity and uniformity in \(\eta\). On the retained arcs the exact principal approximation is common to all reduced numerators. At a prime target their sum is \(\mu(q)\), giving the summable squared denominator weights. The moment bounds leave at most \(O(X^{1-\rho\eta/8})\) exceptional primes, with room for dyadic summation and a unit-coefficient prefix bound. | [Initial attack](filter-initial.md) · [Twelve proof checks](filter-proof.md) |
| Lemma 3, ternary root | Verified unconditionally at every integer in the stated range, including both parities. At 2 the error in the local density is at most \(1/(2^{3\alpha-1}-1)<1\). The weighted \(5/2\) moment bounds contamination at each target by \(O(\sqrt\Delta\,\Psi^3/n)\) per position. | [Initial attack](tower-initial.md) · [Proof and source checks](tower-proof.md) |
| Theorem 1, tower, exact order and interval corollary | Verified from the filter, the root and Kolpakov's packet rules. The exception exponent decreases geometrically, finite fallbacks cost \(o(2^i)\), and \(L^i\log_2(2U_i)\le U_{i-1}\) closes the uniform induction. Exact-length recovery sums a geometric series. The root covers every odd \(q\), including finite initial cases. | [Tower and exact-length checks](tower-proof.md) |
| Theorem 4, signed certificate sharpness | Unconditional lower bound and matching GRH-dependent upper bound verified for the printed model. Covered target-dependent signs and arities, a menu of up to \(e^J\) arbitrary positive multipliers, the \(A_0\) size restriction and the thin prime coverage required at every large child. Dividing the last term and modulus by \(\gcd(V,Q)\) handles even \(V=0\). A divisor in \([\sqrt X,X^{3/4}]\) gives a progression bound uniform in the modulus and interval position. The potential induction charges the full cost of both children. The upper construction expands its fallback to the fixed base. There is no lower bound on \(\tau(q)\) here. | [Initial attack](sharp-initial.md) · [Signed-model proof audit](sharp-proof.md) |

For the external GRH input the formal statements quantify over zeta and all Dirichlet characters at positive modulus. Sutherland records statement matching, kernel checks and independent reproduction of the Lean export. The audit inspected these records and did not replay the external proof. [Formal statements](https://raw.githubusercontent.com/leanprover-community/riemann-hypothesis/main/src/Statements.lean) · [Verification record](https://math.mit.edu/~drew/grh/)

## Does Harper remove the external hypothesis?

The outer minor arcs admit an unconditional treatment with Harper and Fouvry–Tenenbaum. The proof as printed uses Lagarias–Soundararajan there as well as on the major arcs. Already for the empty forbidden set and fixed \(\eta\), take \(q=\lceil\exp(\sqrt{\log X})\rceil\) and \(\theta=1/q\). This lies between the unconditional major-arc range and the paper's cutoff \(X^\nu\). Applying the unconditional minor-arc estimate there gives only a subpower saving by this route. The current Bessel argument requires a fixed power saving, or a common approximation across the reduced numerators that can be summed at prime frequencies. Harper's aggregate count with a smooth target does not supply either estimate on this range. The published estimates checked here do not establish that every proof must use GRH. [Detailed ranges and derivation](harper.md) · [Harper, Theorem 1 and Section 2.2](https://arxiv.org/pdf/1408.1662)

## Prior art and editorial disposition

The live December 5 scan found Kolpakov's base-three result as the closest all-odd comparator and Balog–Sárközy as an earlier almost-all binary smooth-sum theorem at a larger smoothness cutoff. The closest recent all-target binary papers have different smoothness scales. No matching all-odd or filtered analytic theorem was located. Priority remains provisional. The revised introduction includes the historical rate table and distinguishes numerical exponents from unspecified constants. Its Seberry Wallis entry acknowledges Jensen's correction. [Fresh search and comparisons](prior-art.md) · [Primary historical sources](ladder.md)

The abstract now gives the exceptional exponent and the formal GRH provenance. The verification paragraph describes the cold AI checks and the status of human review. The revision makes the choice of \(A\) large enough for Drappeau–Shao explicit, removes the version-sensitive equation number, and writes the exact certificate identity \(C+1=\sum_j(C_j+1)\). A separate comparison by the sharpness reviewer checked the editorial revision. The coordinator accepted its final clarification crediting both Harper and Fouvry–Tenenbaum for the alternative minor-arc estimate. [Source changes](revision.diff)

## Revision identity and PDF checks

| Artifact | SHA-256 |
|---|---|
| Manuscript examined by all three reviewers | fa711967187ec3b374988bbfe1b641ff24e80c1ea43bbaac8d6e37884aae8e98 |
| PDF at the start of the audit | a5eb9490ad77a0b74efc32119717b3bf2201bf846043e1f272891dedbef8db3b |
| Revised manuscript | 49477d9077b3214320adbd1c54d157eff0e20902b7169658576e7bf159ad6623 |
| Revised PDF | 42c89e0362c370934d6733a614e09e5f85308075410b2bd8b5d5b3c72622f193 |

The four theorem/lemma environments and the signed certificate definition compare byte-for-byte across these source revisions. Initial report digests before proof access were d8aacb0f… (filter), 58f48872… (tower) and bf934989… (sharpness). Each proof report contains its corresponding full initial digest.

The revised PDF has seven pages with 28 embedded Type 1 fonts, each with a Unicode map. The original bitmap section-sign font was eliminated by spelling out section citations. The manual page break was removed. The build ran pdfLaTeX with SOURCE_DATE_EPOCH=1796490000 and FORCE_SOURCE_DATE=1. The final two passes produced identical PDF bytes. The log had no overfull boxes or unresolved references. The table and all seven rendered pages were inspected. Text extraction retained “Jeffery”, “coefficients”, “Alpöge” and “Sárközy” after canonical Unicode normalization. Publication, archival and tagging were outside this manuscript audit.

## Bibliography revision, 5 December 2026

The nine external sources in the historical table now have numbered citations. The table note cites Jensen's correction, and the discussion of the unconditional minor-arc estimates cites Fouvry and Tenenbaum. The abstract, theorem and lemma statements, and proofs compare byte for byte with the [manuscript at the close of the proof audit](https://github.com/jeff-kline/hadamard-base-two/blob/489e4518e6a37aa274561142b5cf279c0301748e/paper/main.tex). All 19 bibliography entries are cited. The revised seven-page PDF builds with resolved references and embedded Type 1 fonts.

| Artifact | SHA-256 |
|---|---|
| Source after bibliography revision | 2cbe686e815f28e83833dda99db6e1eefbb20fb72e483d2e91fdf0f18e053232 |
| PDF after bibliography revision | c1440d6fdb95657df173b2c6407f0bba92613d0fd9720dfcada0b5ae5311405a |
