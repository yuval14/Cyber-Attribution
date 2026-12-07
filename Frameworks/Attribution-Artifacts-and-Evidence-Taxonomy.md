# Attribution Artifacts and Evidence Taxonomy

**Review date:** 2026-12-07. **Scope:** Literature with tables of observable artifacts and features relevant to cyber attribution, with particular attention to language, development environments, timestamps, code, and infrastructure.

This page connects artifact collection to evidence assessment. An observed feature, an activity cluster, a software developer, an operator, and a state sponsor are different analytical objects. The collection matrix below is a repository synthesis, not a validated attribution model or a reproduction of a published table.

## Literature and verified table locations

| Source | Verified table and version | What the table contributes | Interpretation boundary |
| --- | --- | --- | --- |
| [Skopik and Pahi (2020)](https://doi.org/10.1186/s42400-020-00048-4) | Table 1, publisher PDF p. 13 | Connects information classes to collection sources and estimated trustworthiness. T3 covers spelling, vocabulary, grammar, and writing style; T7 covers malware properties, compilation, libraries, and keyboard layout. | Scores are contextual expert assessments, not calibrated probabilities of correct attribution. |
| [Hwang and Kim (2023)](https://doi.org/10.1109/ACCESS.2023.3295427) | Tables 3 and 4; Table 4 is on p. 7 of the accepted author manuscript | Preliminary inventory followed by 33 expert-selected items. Development environment includes development information, timestamp, region, and language. | The 33 items are selected categories, not 33 independently validated indicators of actor identity. |
| [Rani et al. (2025)](https://doi.org/10.1016/j.jisa.2025.104076) | Table III, p. 9 of the 2024 arXiv v3 preprint | Compares language and writing style, time zone analysis, code, toolchains, infrastructure, TTPs, and contextual evidence across relevance, integrity, credibility, timeliness, and accessibility. | Table numbering is verified for the preprint, not the final journal edition. Qualitative ratings should not become universal weights. |
| [Yang et al. (2025)](https://doi.org/10.13328/j.cnki.jos.007162) | Table 5 begins on journal p. 221, PDF p. 19 | Summarizes attribution features, including language, coding style, strings, PE metadata, compilation information, and static and dynamic behavior, with advantages and limitations. | Feature usefulness for classification or tracing does not establish real-world identity or sponsorship. |
| [Prasad et al. (2025)](https://doi.org/10.1016/j.cose.2025.104606) | Table 7 | Broad feature inventory covering temporal, geospatial, behavioral, network, social, infrastructure, compromise, and forensic evidence. | The phishing-language example concerns message characteristics such as urgency; it is not a dedicated native-language attribution category. |

## Collection matrix

The following is a proposed analyst checklist synthesized from the sources above. Collection locations and corroboration questions are practical applications, not verbatim requirements from those papers. Entries are candidate evidence families rather than universally reliable indicators.

| Evidence family | Candidate observations | Collection context | Question before attribution | Literature anchor |
| --- | --- | --- | --- | --- |
| Natural language and writing style | Vocabulary, grammar, recurring errors, phrasing, comments, ransom text | Phishing messages, documents, malware strings, attacker communications | Does this identify a writer, a reused text, or deliberate imitation? | Skopik and Pahi; Rani et al. |
| Language configuration | Locale, keyboard layout, resource language identifiers | Configuration and executable resources | Does the setting reflect the development environment, the target, or a planted clue? | Skopik and Pahi; Hwang and Kim |
| Development environment | PDB paths, compiler information, libraries, build paths, project and user names | Executables, debug information, build metadata | Could shared tooling, copied components, or a common build environment explain the overlap? | Hwang and Kim |
| Time and activity patterns | Compilation timestamps, event timing, recurring activity hours | File headers, logs, incident timelines | Are clocks, time zones, automation, and possible timestamp manipulation accounted for? | Rani et al.; Prasad et al. |
| Static code characteristics | Strings, coding style, PE structures, control-flow features | Static sample analysis | Does similarity connect code lineage, or independently connect the operator? | Yang et al. |
| Runtime behavior | API sequences, file and registry actions, process and network behavior | Dynamic analysis and endpoint telemetry | Is the behavior distinctive and observable under comparable conditions? | Yang et al. |
| Infrastructure | Domains, hosting records, C2 endpoints, certificates, historical reuse | DNS, network telemetry, hosting and certificate records | Is common control established, or could hosting and compromised infrastructure be shared? | Hwang and Kim; Prasad et al. |
| Tradecraft and operation sequence | Recurrent techniques, tool choices, sequencing, and operational patterns | Incident reconstruction and longitudinal campaign analysis | Does the pattern survive plausible shared-tool and imitation explanations? | Skopik and Pahi; Rani et al. |
| Forensic file and memory evidence | File metadata, altered states, injected processes, volatile artifacts | Disk, memory, and incident evidence | What supports an actor link beyond the presence of malicious activity? | Prasad et al. |

### Keep language-related evidence separate

Record natural-language use, system-language configuration, and programming language or toolchain choices in separate fields. They concern different parts of an operation and should not automatically be counted as independent corroboration.

For example, a language identifier and a debug path from one binary may share a single build origin. Treating them as two independent observations requires justification. Likewise, a linguistic match should not by itself be converted into nationality, geographical origin, organizational affiliation, or state sponsorship. These are analytical safeguards synthesized from the language and false-flag discussions in Skopik and Pahi (2020), Hwang and Kim (2023), and Rani et al. (2025).

## Suggested evidence record

This record is a repository proposal for reproducible analysis. Use it with [Source and Evidence Evaluation](Source-and-Evidence-Evaluation.md).

| Field | What to record |
| --- | --- |
| Artifact identifier | Stable local identifier and preserved evidence reference |
| Direct observation | The feature actually observed, including the raw value where appropriate |
| Origin and collection | Source system, collection method, acquisition time, and available coverage |
| Processing history | Tools, versions, extraction steps, normalization, and transformations |
| Proposed inference | The specific claim the observation may support |
| Alternative explanations | Reuse, shared environment, automation, error, compromise, or deliberate deception |
| Dependencies | Other observations or reports derived from the same underlying source |
| Corroboration requirement | Independently collected evidence needed to discriminate among explanations |
| Confidence and gaps | Assessment rationale, uncertainty, missing information, and conditions for revision |

Published expert ratings can inform questions and review priorities. They should not be summed or translated into a probability of actor identity without a justified and validated aggregation method.

## References and access notes

### Skopik and Pahi (2020)

Skopik, F., & Pahi, T. (2020). Under false flag: Using technical artifacts for cyber attack attribution. *Cybersecurity, 3*, Article 8. https://doi.org/10.1186/s42400-020-00048-4

- [Publisher full text](https://link.springer.com/article/10.1186/s42400-020-00048-4)
- [Publisher PDF](https://link.springer.com/content/pdf/10.1186/s42400-020-00048-4.pdf)
- Verification: Table 1 and its collection-source mapping were checked in the publisher text. Reliability assessment uses a Delphi exercise with 15 experts and five APT cases.

### Hwang and Kim (2023)

Hwang, S., & Kim, T.-S. (2023). An exploratory study on artifacts for cyber attack attribution considering false flag: Using Delphi and AHP methods. *IEEE Access, 11*, 74533-74544. https://doi.org/10.1109/ACCESS.2023.3295427

- [Accepted author manuscript](https://www.researchgate.net/publication/372378811_An_Exploratory_Study_on_Artifacts_for_Cyber_Attack_Attribution_Considering_False_Flag_Using_Delphi_and_AHP_methods)
- Verification: The preliminary inventory and classified items were checked in the manuscript. Page 7 refers to this manuscript's pagination. Delphi and AHP assessments describe expert judgments, not measured attribution accuracy.

### Rani, Saha, and Shukla (2025)

Rani, N., Saha, B., & Shukla, S. K. (2025). A comprehensive survey of automated Advanced Persistent Threat attribution: Taxonomy, methods, challenges and open research problems. *Journal of Information Security and Applications, 92*, Article 104076. https://doi.org/10.1016/j.jisa.2025.104076

- [Accessible earlier preprint, arXiv v3](https://arxiv.org/pdf/2409.11415v3)
- [Preprint record](https://arxiv.org/abs/2409.11415)
- Verification: Table III was checked in v3, dated October 6, 2024. The preprint title omits "automated." The journal article and its preprint are one literature entry; final journal table numbering was not verified.

### Yang and colleagues (2025)

Yang, X.-Z., Peng, G.-J., Liu, S.-D., Tian, Y., Li, C.-G., & Fu, J.-M. (2025). 面向APT攻击的溯源和推理研究综述 [Survey on attribution and inference research for APT attacks]. *Journal of Software, 36*(1), 203-252. https://doi.org/10.13328/j.cnki.jos.007162

- [Journal record](https://www.jos.org.cn/jos/article/abstract/7162)
- [Journal PDF mirror](https://rjxb.alljournals.cn/jos/article/pdf/7162)
- Verification: Table 5's title, page, and relevant feature entries were checked in indexed primary PDF text. Direct PDF retrieval was unavailable during review. This is a Chinese-language paper with English bibliographic metadata.
- Related coverage: [Chinese APT Attribution Research](Chinese-APT-Attribution-Research-2024-2026.md).

### Prasad and colleagues (2025)

Prasad, N., Diro, A., Warren, M., & Fernando, M. (2025). A survey of cyber threat attribution: Challenges, techniques, and future directions. *Computers & Security, 157*, Article 104606. https://doi.org/10.1016/j.cose.2025.104606

- [Publisher article](https://www.sciencedirect.com/science/article/pii/S0167404825002950)
- Verification: Table 7's feature categories and examples were checked in indexed publisher text. Direct article retrieval was unavailable during review.

## Related repository pages

- [Cyber Attribution Frameworks](Cyber-Attribution-Frameworks.md)
- [Source and Evidence Evaluation](Source-and-Evidence-Evaluation.md)
- [False Flag Cyber Attribution](False-Flag-Cyber-Attribution.md)
- [Static PE Evidence and Attribution Comparison](Static-PE-Evidence-and-Attribution-Comparison.md)
- [Five Analytical Dimensions of Cyber Attribution](Five-Analytical-Dimensions-of-Cyber-Attribution.md)
- [Research Data Library](../Research-Data/README.md)

The references remain subject to their respective publication licenses. This page supplies original curation notes and links rather than copies of the papers.
