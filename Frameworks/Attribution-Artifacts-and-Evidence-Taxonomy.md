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
| [Mimura (2019)](https://orsj.org/wp-content/corsj/or64-10/or64_10_607.pdf) | Table 1, p. 608; Tables 2 and 3, p. 609 | Japanese-language attribution framework; Table 3 explicitly includes language used in email or malware. | Grouping examples do not validate actor identities. |
| [Markov and Romashkina (2022)](https://doi.org/10.20542/0131-2227-2022-66-12-58-68) | Table 4, journal p. 65, PDF p. 8 | Russian-language presentation of six MICTIC analytical classes. | This is a broad framework. Language is in Figure 4, not Table 4. |

See the [multilingual review](Multilingual-Attribution-and-AI-Agent-Evidence-Review.md) for bibliographic details, original publication languages, access notes, and additional AI-agent evidence studies.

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

## AI-service acquisition study

[Ma et al. (2026)](https://doi.org/10.1016/j.fsidi.2026.302178) compare seven conversational AI services and two agent browsers across Windows, macOS, web, and Android. Their six artifact categories are **account, conversation, files, images, external integration, and device/environment**. The abstract reports platform-dependent recovery, volatile-memory evidence, and volatility-based acquisition priorities.

**Access boundary:** The publisher labels the work a mini review, while its abstract describes empirical acquisition. Publisher text and the [authors' institutional record](https://hanyang.scholarworks.kr/item/bf67909a-f498-405a-a6e0-7f15fc5ee5d3) were checked; full-text tables, exact artifact paths, and tested versions were not verified.

**Curatorial inference:** Use this as an acquisition reference. A recovered AI-application trace still needs a demonstrated link to the investigated operation and its operator.

## Additional verified AI artifact tables

The following inventory extends acquisition coverage. Full references and study boundaries appear in the [multilingual review](Multilingual-Attribution-and-AI-Agent-Evidence-Review.md#verified-artifact-and-evidence-tables).

| Study | Verified location | Collection contribution |
| --- | --- | --- |
| An et al. (2026), Korean | Table 1, printed p. 380 | ChatGPT browser artifacts in iOS history, IndexedDB, and network cache |
| Satter et al. (2026), MCPRecon | Tables 5 and A.6, camera-ready PDF pp. 8 and 12 | MCP artifacts recovered from volatile memory |
| Gruber and Hilgert (2026), OpenClaw | Tables 1 and 2, arXiv v2 pp. 7 and 15 | Disk artifact locations and a comparative evidence taxonomy |

Acquisition findings depend on tested versions and collection access. An application trace or protocol record needs a demonstrated connection to the investigated action.

## AI agent execution and delegation evidence

[Synthetic Forensics: AI Agent Forensics](https://syntheticforensics.org/fields/agent-forensics/) is a supplementary technical reference by Jesse Shelley, version 1.1.0, updated October 9, 2026. The supplied field page is explicitly marked **Reference draft**. Its [companion guide](https://syntheticforensics.org/agent-forensics/) contains evidence-source and action-state tables. These pages support checklist design; inclusion does not establish peer-reviewed or empirical validation.

The following matrix is a repository synthesis informed by that guidance and the primary references linked below. It extends collection beyond artifact style to records connecting a task with execution and an observed effect.

| Candidate evidence family | Records to preserve where available | Supported analytical use | Limit |
| --- | --- | --- | --- |
| Recorded model interactions and task context | Generation requests and responses, reported model, task/session links, configuration, retained context | Support a recorded model interaction linked to a specified activity | A requested model preference is not proof of the model used; retained context does not reveal all internal computation |
| Tool invocation and outcome | Tool name, request ID, arguments, returned content, structured results, and errors | Match a requested operation to the tool's reported result | A successful response does not by itself verify a durable external effect |
| Delegation provenance | Parent/child task links, assigned scope, acting agent, returned result | Represent which participant acted for another in a particular activity | Parent/child fields depend on the implementation; a recorded relationship needs supporting evidence |
| Account and authority context | Account identifiers, authentication events, effective permissions, approval records | Establish the recorded access and authorization context | Account use does not by itself identify the controlling human |
| Independently collected effects | Process and network records, acquired file versions, service audit events | Corroborate a specific change in the affected system | Collection provenance and independence must be assessed |
| Asynchronous execution | Job/task identifiers, state transitions, retries, cancellation, later results | Reconcile dispatch, acceptance, completion, and effects over time | A cancellation status does not prove that execution or downstream effects stopped |

These records depend on access to the runtime, orchestrator, provider, endpoint, or affected service. They are not universal signatures recoverable from an isolated malware binary or a public incident report.

**Primary-source boundaries:**

- The [MCP Sampling specification](https://modelcontextprotocol.io/specification/2025-11-25/client/sampling) defines generation requests, returned model information, and tool-use exchanges. Model hints are advisory. Preserve the response and its provenance rather than equating a requested preference with verified model execution.
- The [MCP Tools specification](https://modelcontextprotocol.io/specification/2025-11-25/server/tools) defines tool requests, results, and errors. It recommends audit logging but does not establish actual retention or completeness. Its interface flexibility also means that MCP traffic alone is insufficient evidence of AI involvement.
- The [MCP Authorization specification](https://modelcontextprotocol.io/specification/2025-11-25/basic/authorization) describes optional authorization for HTTP transports and addresses token theft. Account and permission records support access-context analysis; a valid credential alone does not identify its human controller.
- The [MCP Tasks specification](https://modelcontextprotocol.io/specification/2025-11-25/basic/utilities/tasks) labels tasks experimental in revision 2025-11-25. Retention may expire, and a cancelled task must retain that state even if execution continues. Examine downstream records before concluding that an effect was prevented.
- [W3C PROV-DM](https://www.w3.org/TR/prov-dm/) represents entities, activities, agents, generation, association, and delegation. This provides a vocabulary for a proposed evidence graph, not verification that its asserted relationships are true.
- [NIST SP 800-86](https://doi.org/10.6028/NIST.SP.800-86) supplies general forensic guidance spanning files, operating systems, networks, and applications. Applying it to agent execution is a repository synthesis; the 2006 guide is not an agent-specific standard.

### Confirmation and attribution limits

Use the companion guide's distinction between **proposed**, **attempted**, **reported**, and **confirmed** actions for a precisely defined effect. A task being accepted, an object being stored, and an object reaching a recipient are separate claims.

For this repository, record two judgments separately: **evidence that AI participated** and **evidence connecting the operation to a human, organization, or sponsor**. Neither a characteristic writing style nor a tool call alone establishes both. Compare runtime evidence with independently collected records, and retain uncertainty where the connection cannot be demonstrated. A generated explanation or a copied log does not automatically add an independent evidence source.

For responsibility assessment, see [agentic AI and responsibility attribution](International-Law-and-State-Responsibility.md#agentic-ai-and-responsibility-attribution), including the distinction between evidentiary reconstruction and a legal conclusion.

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

## Supplementary AI-forensics references

Kent, K., Chevalier, S., Grance, T., & Dang, H. (2006). *Guide to integrating forensic techniques into incident response* (NIST Special Publication 800-86). National Institute of Standards and Technology. https://doi.org/10.6028/NIST.SP.800-86

Ma, W., Park, K., Hong, S., & Cho, Y. (2026). A forensic artifact survey of conversational AI services and AI agent browsers across multiple platforms. *Forensic Science International: Digital Investigation, 58*, Article 302178. https://doi.org/10.1016/j.fsidi.2026.302178

Model Context Protocol. (2025a). *Authorization* (Specification revision 2025-11-25). https://modelcontextprotocol.io/specification/2025-11-25/basic/authorization

Model Context Protocol. (2025b). *Sampling* (Specification revision 2025-11-25). https://modelcontextprotocol.io/specification/2025-11-25/client/sampling

Model Context Protocol. (2025c). *Tasks* (Specification revision 2025-11-25). https://modelcontextprotocol.io/specification/2025-11-25/basic/utilities/tasks

Model Context Protocol. (2025d). *Tools* (Specification revision 2025-11-25). https://modelcontextprotocol.io/specification/2025-11-25/server/tools

Moreau, L., & Missier, P. (Eds.). (2013, April 30). *PROV-DM: The PROV data model* [W3C Recommendation]. World Wide Web Consortium. https://www.w3.org/TR/prov-dm/

Shelley, J. (2026a, October 9). *AI agent forensics* (Version 1.1.0) [Reference draft]. Synthetic Forensics. https://syntheticforensics.org/fields/agent-forensics/

Shelley, J. (2026b, October 9). *AI agent forensics* (Version 1.1.0) [Practical reference guide]. Synthetic Forensics. https://syntheticforensics.org/agent-forensics/

The Synthetic Forensics [editorial policy](https://syntheticforensics.org/editorial-policy/) distinguishes source checking from documented independent technical review.

## Related repository pages

- [Cyber Attribution Frameworks](Cyber-Attribution-Frameworks.md)
- [Source and Evidence Evaluation](Source-and-Evidence-Evaluation.md)
- [False Flag Cyber Attribution](False-Flag-Cyber-Attribution.md)
- [Static PE Evidence and Attribution Comparison](Static-PE-Evidence-and-Attribution-Comparison.md)
- [Five Analytical Dimensions of Cyber Attribution](Five-Analytical-Dimensions-of-Cyber-Attribution.md)
- [Research Data Library](../Research-Data/README.md)

The references remain subject to their respective publication licenses. This page supplies original curation notes and links rather than copies of the papers.
