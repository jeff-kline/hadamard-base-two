# Prior-art scan, 5 December 2026

**Finding.** The closest located theorem for the same prescribed odd part is Kolpakov's base-three theorem. No public result located in this search gives the base-two bound for every odd part or the two-sided polylogarithmic binary filter with prescribed forbidden primes, uniform multiplicity and a power-saving prefix estimate. The search also found no matching theorem for the signed, recursive certificate model. Those are bounded search findings. They do not settle priority.

## Ordinary real Hadamard orders

Kolpakov's Theorem 1 uses exactly the same definition of the least exponent and the same stopping rule for the iterated logarithm. Dividing the rates gives $(2/3)^{\log^*q}\to0$. The improvement concerns the worst-case upper bound, with no numerical crossover given. His Lemmas 4–5 supply the packet rules and the matrix conversion, and Section 4 supplies exact-length recovery. His paper is dated 4 December, with v2 on the 5 December listings. [Kolpakov v2](https://hexagonmath.org/pdf/2612.00445v2) · [aiXiv cross-listing](https://aixiv.online/abs/2612.01890)

The accompanying [historical source ledger](ladder.md) checks Seberry Wallis, Craigen, Craigen–Holzmann–Kharaghani, Livinskyi, Du–Jiang and Mark. Seberry Wallis's general existence result survives Jensen's objection to the numerical proof. For Livinskyi the table uses Theorem 5.4, whose dependence is distinct from the disputed Theorem 5.5. For the two Kline papers the square-root paper states $C,m_0$ existentially. The subpower release makes its constant 26 explicit for $q\ge4$. The corresponding primary release texts and theorem statements were checked. [Square-root paper, Theorem 1](https://doi.org/10.5281/zenodo.24842654) · [Subpower paper, v0.2.1, formalization paragraph](https://doi.org/10.5281/zenodo.24867900)

## The binary additive theorem

| Source checked | Comparison with Theorem 2 |
|---|---|
| Balog–Sárközy (1984), II, Theorem 2, p. 81 | A genuine earlier almost-all theorem for two smooth summands. Its lower admissible cutoff is $\exp(5\sqrt{\log M\log\log M})$, larger than every fixed power of $\log M$. The printed theorem counts exceptional integers for existence and takes all primes through the cutoff as eligible. Inspected the original journal scan. [Original paper, p. 81](https://real-j.mtak.hu/5485/1/StudScientMath_19.pdf#page=83) |
| Jain (2026), Theorem 1 | Every sufficiently large target, one polylogarithmically smooth summand and the other $N^\beta$-smooth, $\beta>103/(256\sqrt e)$. [Primary paper](https://arxiv.org/pdf/2611.21136) |
| W. Howe, Huffman, Kohlmeyer and Kruer (2026), Theorem 1.1 | States that for each fixed $\epsilon>0$ every sufficiently large $N$ is a sum of two $N^\epsilon$-smooth integers. The threshold depends on $\epsilon$. That quantifier supplies no fixed polylogarithmic cutoff. Compared the stated result, without auditing its proof. [Primary paper](https://hexagonmath.org/pdf/2611.00787v1) |
| Lagarias–Soundararajan, Harper and Drappeau–Shao | The first supplies GRH-dependent exponential-sum estimates. Harper's unconditional Corollary 1 counts triples with a smooth target as well as smooth summands. Drappeau–Shao counts three summands at every target. The filter uses two allowed summands at almost every target prime and retains an exceptional class usable at the next level. See the [separate Harper comparison](harper.md). [Lagarias–Soundararajan](https://arxiv.org/pdf/1102.4911) · [Harper](https://arxiv.org/pdf/1408.1662) · [Drappeau–Shao](https://arxiv.org/pdf/1602.07885) |
| Ki–Maier–Sankaranarayanan, Croot, Elsholtz–Harper | Related questions concern mixed representations, smoothness of sums from dense sets, and equality of restricted-factor sets with sumsets, respectively. None of these statements implies the filter. [Ki et al.](https://www.impan.pl/shop/en/publication/transaction/download/product/91781) · [Croot](https://arxiv.org/abs/math/0311226) · [Elsholtz–Harper](https://arxiv.org/abs/1309.0593) |

For sharpness, searches included signed smooth summands, S-unit representation lengths, fixed and variable multi-base weights, uniform certificates and iterated logarithms. Dimitrov–Howe give lower bounds on the number of signed summands built with the fixed primes 2 and 3. Krenn–Suppakitpaisarn–Wagner treat a fixed finite set of bases and digits. Mark treats sparse Golay-length representations. The present theorem allows changing child prime classes and node-specific multiplier menus and charges the full worst-case cost of each child. The elementary divisor selection, Rankin bound and counting arguments themselves are standard. The model-specific combination is the comparison claim. [Dimitrov–Howe](https://arxiv.org/abs/1001.4133) · [Krenn–Suppakitpaisarn–Wagner](https://arxiv.org/abs/1808.06330) · [Mark](https://aixiv.online/abs/2611.00465)

## Live queries and limits

| Search surface | What was checked on 5 December |
|---|---|
| Hexagon | First returned Hadamard page contained 35 records. Above Kolpakov v2 were 2612.00522 (Landau–Siegel zeros), 2612.00499 (partial Hadamards), and 2612.00493 (circulant matrices). “smooth summands” returned the Howe et al. record. [Hadamard listing](https://hexagonmath.org/search?q=Hadamard) · [Smooth-summands listing](https://hexagonmath.org/search?q=smooth+summands) |
| aiXiv | First 30 paper results for Hadamard, including Kolpakov 2612.01890, Mark 2611.00465 and a newer 2612.02114 on order 668. Checked the Kolpakov entry and recent competing titles. [Listing](https://aixiv.online/search?q=Hadamard) |
| arXiv | API title query for Hadamard sorted by submission date returned 1,354 records. Screened the 35 newest titles, the newest submitted 1 December. Broader full-text searches separately covered smooth numbers, friable integers and the binary problem, including French terminology. [arXiv query](https://export.arxiv.org/api/query?search_query=ti%3AHadamard&sortBy=submittedDate&sortOrder=descending&max_results=35) |
| Zenodo | Records API title query, most recent first, 25 of 233 results. Newest was the circulant survey, record 24851265. This title search misses known predecessor records, so its negative evidence is limited. [Records query](https://zenodo.org/api/records?q=metadata.title%3AHadamard&sort=mostrecent&size=25) |
| GitHub | Repository search for “hadamard pushed:>=2026-12-04” with limit 60. Screened names and descriptions for new all-odd bounds. Recovered the square-root and subpower predecessors and Kolpakov's Butson towers. Search is metadata-driven. [Public repository search](https://github.com/search?q=hadamard+pushed%3A%3E%3D2026-12-04&type=repositories) |

The cross-index searches used “Hadamard orders”, “doublings”, “odd part”, “base two”, “iterated logarithm”, Kolpakov's title and identifier, “almost all primes/integers”, “two smooth summands”, “forbidden primes”, “exceptional set”, “polylogarithmic”, “sommes de deux entiers friables”, and signed smooth representations. Scope is public and indexed work. The search did not cover every abstract or every language, subscriber-only MathSciNet, or unpublished material. The older unpublished Smith manuscript on gaps was not inspected. A gap result alone would not settle a bound for a prescribed odd part. [Brent–Osborn–Smith, Section 2](https://maths-people.anu.edu.au/brent/pd/rpb253.pdf#page=4)

## Pre-publication rescan, 5 December 2026

Run by the root agent before the repository became public. Positive controls hit: Kolpakov's Hexagon record and both of the author's earlier repositories.

- Hexagon all-submissions RSS feed (50 items, 01:15–18:16 GMT on 5 December): three Hadamard titles, namely Kolpakov's base-three record (v2; no v3 exists), the partial-Hadamard counting paper 2612.00499 and the circulant survey 2612.00493. Hexagon searches for "Hadamard", "iterated logarithm", "smooth summands" and "Kolpakov" returned no other related record.
- aiXiv search "Hadamard": the Kolpakov crosspost 2612.01890, fixed-order records (668 and the order list 2611.02032) and the survey 2610.02075. None concerns uniform bounds on the exponent.
- arXiv API, newest first: all:Hadamard (latest 12), all:"smooth numbers", all:friable, and abstracts with "sum of two" and smooth (latest 6 each). No related result.
- Zenodo records API, title Hadamard, most recent 10: fixed-order, survey and unrelated records.
- GitHub: `gh search repos hadamard --updated ">=2026-12-04"` (30 results) and `gh search code` for "Kolpakov Hadamard" and for "iterated logarithm" Hadamard. The only hit naming Kolpakov concerns his constructions of individual orders (OpenProblemsInNLA FR-08). No repository states a base-two or other uniform exponent bound beyond Kolpakov's.

No result supersedes or anticipates the base-two bound or the filter as stated. Priority remains provisional and bounded to these sources.
