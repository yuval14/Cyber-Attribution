# Attribution methods and static PE evidence - 2026 research update

Last reviewed: 2027-01-01

This update supports [Static PE evidence and attribution comparison](Static-PE-Evidence-and-Attribution-Comparison.md) and the [research data library](../Research-Data/README.md). It distinguishes maliciousness classification, malware family classification, actor clustering and attribution to an identified actor. The first two do not establish the last two.

| Source | Type | Contribution and research boundary |
| --- | --- | --- |
| [Trident: Dual-stream APT attribution over heterogeneous threat knowledge graphs](https://www.sciencedirect.com/science/article/pii/S0167404826002701) | Journal article, Computers & Security, December 2026; abstract reviewed | Combines IOC, ATT&CK and relational evidence in a CTI graph. Relevant comparison for shared infrastructure, overlapping techniques and continuous updates. Full text and independent validation not confirmed here. |
| [Sacristán, J. M., & González-Tablas, A. I. (2026). PRISM: PE Relational Inter-Section Matrix](https://arxiv.org/abs/2606.27109) | Preprint, June 2026; dataset and feature representation | Reports 83,633 deduplicated PE matrices, preserving ordered section relationships. Useful for comparing static feature representations against flat vectors; binary detection and family labels are not actor ground truth. Verify permissible dataset use and splits before reuse. |
| [LCC-LLM: Leveraging code-centric dataset for large language models malware family attribution](https://zenodo.org/records/20580264) | Zenodo dataset, version 1, June 2026 | Describes approximately 34,700 samples with static-analysis representations and additional metadata. Evaluate family-label provenance, deduplication, leakage and whether the study's input policy excludes dynamic or externally derived features. Link to metadata only; no binaries redistributed. |
| [Explaining concept drift in Windows PE malware with integrated gradients and behavioral analysis](https://doi.org/10.1186/s42400-026-00691-3) | Journal article, 2026 | Investigates distribution shift with EMBER features and explanatory analysis. Use as a comparator for temporal robustness, not a claim about authorship or evidence that a purely static pipeline achieves the same results. |
| [Yumlembam, R., Issac, B., & Jacob, S. M. (2026). Enhancing decision-making in Windows PE malware classification during dataset shifts with uncertainty estimation](https://doi.org/10.1016/j.knosys.2025.114723) | Journal article, Knowledge-Based Systems, 331, 114723 | Compares uncertainty-aware classification under shifts using EMBER, BODMAS and UCSB. Supports abstention and calibration experiments rather than direct actor attribution. |
| [Díaz García, P., López Abril, D., Bermejo Higuera, J., & González Llorente, V. (2026). A reproducible framework for cybersecurity dataset generation and hierarchical two-phase cyberattack detection and attribution](https://doi.org/10.1007/s10207-026-01369-0) | Open-access journal article, online December 5, 2026; volume 26 (2027) | Controlled telemetry production, evidence correlation and hierarchical classification support reproducibility. Its network/service-event evidence differs from at-rest binary evidence; clarify the attribution label and scope before comparing. |

## Suggested research design

- Compare baselines with identical samples, disjoint temporal and family splits, and explicit leakage checks.
- Report false-positive rates at the chosen operating point, calibration and uncertainty-aware abstention, not accuracy alone.
- Establish provenance and label granularity; document unknown actor labels and keep family, cluster and sponsor labels distinct.
- Use only authorized research data under its applicable license. Do not execute binaries for an at-rest study. Record the source revision, preprocessing and reproducibility status.

These are candidate research comparisons, not an independent peer review or claim of novelty.
