# Admission record

Current verdict: ADMITTED

Version 0.1.0 was released, archived and admitted on 5 December 2026 under the project's public research standard. Admission records the release checks below. Independent expert peer review and external certification of correctness remain outstanding. The binary filter and the principal theorem assume Dirichlet GRH; the audit inspected Alpöge's formal statements and Sutherland's verification record without rebuilding the Lean proof. [Public research standard](https://jeff-kline.github.io/posts/research-program/index.html)

| Gate | Decision and evidence |
|---|---|
| P1 · Prior work and credit | Pass. Kolpakov's base-three bound is the closest all-odd comparator; his packet operations, exact-length recovery and base-three fallback are credited. Balog and Sárközy's almost-all binary theorem uses much larger smooth parts, and the recent all-target binary theorems of Jain and of Howe and coauthors use a fixed power of the target. Searches of Hexagon, aiXiv, arXiv, Zenodo and GitHub through 5 December 2026, including the pre-publication rescan, found no earlier statement of the base-two bound or of the filter as stated. Priority is bounded to those sources. [Prior-art search](audit/prior-art.md) · [Historical bounds](audit/ladder.md) |
| A1 · Claims and proof | Pass. The author approved the abstract and README introduction on 5 December 2026. Three fresh Codex agents attacked isolated statements and then checked the manuscript against the cited theorems: the filter (VERIFIED under Dirichlet GRH), the ternary root and recursion (VERIFIED), and the certificate theorem (VERIFIED; its upper bound uses the filter). These are same-platform AI checks, not peer review. All theorem, lemma and proof environments are byte-identical to the audited revision. [Audit](audit/README.md) |
| R1 · Reproducibility and archive | Pass. `make paper` rebuilds the reading copy from a fresh archive with byte-identical output. The archived-state audit passed all 11 checks, including the internal manifest and the Zenodo archive comparison. The deployed Public Work entry links the canonical repository and the version DOI. [Verification](VERIFICATION.md) · [Site entry](https://jeff-kline.github.io/#project-hadamard-base-two) |

| Item | Verified value |
|---|---|
| Release | [v0.1.0](https://github.com/jeff-kline/hadamard-base-two/releases/tag/v0.1.0) at [3cb5a553a9ebe49fcd7557a57336088d8b8914df](https://github.com/jeff-kline/hadamard-base-two/commit/3cb5a553a9ebe49fcd7557a57336088d8b8914df) |
| Version DOI | [10.5281/zenodo.24873383](https://doi.org/10.5281/zenodo.24873383) |
| All-versions DOI | [10.5281/zenodo.24873382](https://doi.org/10.5281/zenodo.24873382) |
| Zenodo file | `jeff-kline/hadamard-base-two-v0.1.0.zip`, 722,059 bytes. [Public record](https://zenodo.org/records/24873383) |
| SHA-256 | `6d761aac6d6591a1b0ddd1d82dd859acf21133f93ee7bd923651a7e9161cf061` |
| Provider MD5 | `07dce1cea70b6281865f9e6b99d6fdee` |
| Secondary `git archive` | 2 identical builds, SHA-256 `75f76a81587e121bea2e53c0e45b40de84ddb3f10883c333cfffc03d37d88267` (not compared with the provider file) |
| Public Work listing | [Site commit 6bf4527](https://github.com/jeff-kline/jeff-kline.github.io/commit/6bf45270456038f6c1ce2b63f5c651ffdc8a2f52) · [Successful Pages deployment](https://github.com/jeff-kline/jeff-kline.github.io/actions/runs/47563731842) |

Zenodo lists Jeffery Kline as the creator, GPL-3.0 as the licence, and classifies the repository snapshot as software, dated 5 December 2026. Its download matched two downloads of GitHub's tag archive byte for byte. The tagged files retain their candidate wording. The default branch gives the active version DOI. [Version history](CORRECTIONS.md)
