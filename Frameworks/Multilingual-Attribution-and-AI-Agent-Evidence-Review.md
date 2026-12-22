# Multilingual Review of Attribution Artifacts and AI Agent Evidence

**Review date:** 2026-12-07. **Purpose:** Extend the repository's attribution-artifact bibliography with original Japanese, Korean, Russian, and German publications, alongside relevant English-language research and operational reporting. Chinese-language work already curated in this repository remains part of the comparison baseline.

The most direct additions to the original request for artifact tables are **Mimura's Japanese attribution tables**, **An and colleagues' Korean acquisition table**, and the **MCPRecon and OpenClaw artifact inventories**. Their investigative objects differ: campaign characteristics, application use, protocol activity, and agent execution. None independently establishes a responsible human or State.

## Scope and search method

This is a targeted, reproducible literature extension, not an exhaustive systematic review. Searches combined native-language terms with citation following and checks against publisher, university, conference, author, and incident-response sources. Original publication language is recorded separately from author affiliation. Translations and revised versions are not counted as independent corroboration.

| Search language | Examples of searches performed | Result retained or boundary |
| --- | --- | --- |
| Japanese | サイバー攻撃 アトリビューション 生成AI 証拠 論文; AI エージェント デジタルフォレンジック 痕跡 論文 | Original Japanese academic material and JPCERT/CC reporting |
| Korean | 포렌식 ChatGPT 아티팩트; iOS 웹 브라우저 기반 ChatGPT | Original Korean conference and journal publications |
| Russian | атрибуция кибератак язык артефакты таблица научная статья | Academic frameworks, a historical indicator list, and a primary vendor report |
| German | KI-Agenten Forensik Angreifer; AI-Agenten Attribution Forensik | Attribution monograph and an institutional policy study |
| Chinese | 网络攻击归因 语言 工件; 智能体 取证 证据 溯源 | Existing Chinese-language repository coverage retained; no newly verified Chinese-language artifact table added in this pass |
| English | AI agent forensics attribution evidence benchmark logs 2026; LLM authorship attribution malware artifacts | Empirical acquisition studies, surveys, benchmarks, and primary operational reports |

Supplementary French, Spanish, and Hebrew searches were screened. They did not yield an additional source meeting this pass's core artifact-table or execution-evidence criteria. This is a search outcome, not a claim that relevant literature does not exist.

**Verification labels:** "Full text" means the relevant source text and claimed locations were checked, not that experiments were independently reproduced. "Abstract/metadata" limits the annotation to information publicly exposed by the primary record. Table numbering belongs to the specified version. English translations in brackets are supplied for navigation unless the publisher provides the translation.

## Verified artifact and evidence tables

| Source and publication language | Verified location | Evidence contribution | Boundary |
| --- | --- | --- | --- |
| [Mimura (2019)](https://orsj.org/wp-content/corsj/or64-10/or64_10_607.pdf), Japanese; full text | Table 1, printed p. 608; Tables 2 and 3, p. 609 | Infrastructure and registration data; malware, tools, message content, and timestamps; Table 3 explicitly includes language used in email or malware. | Statistical groupings illustrate possible relationships; they do not validate actor identities. |
| [Markov and Romashkina (2022)](https://doi.org/10.20542/0131-2227-2022-66-12-58-68), Russian; full text | Table 4, printed p. 65, PDF p. 8 | Six MICTIC classes: malware, infrastructure, control server, telemetry, intelligence, and motivation. | Broad analytical categories, not a granular artifact inventory. Language appears in Figure 4 on the same page, not in Table 4. |
| [An et al. (2026)](https://doi.org/10.3745/PKIPS.y2026m05a.379), Korean; full text | Table 1, printed p. 380, PDF p. 2 | Browser history, IndexedDB, and network cache; conversation identifiers, prompts/responses, URLs, account data, and authentication-related values. | Controlled Safari/Chrome acquisition on a jailbroken iPhone 12 Pro Max running iOS 16.3.1. Recoverability is version-dependent; service use does not establish malicious or autonomous activity. |
| [Satter et al. (2026), MCPRecon](https://doi.org/10.1016/j.fsidi.2026.302130), English; full text | Table 5, camera-ready PDF p. 8; Table A.6, p. 12 | Memory-recovered MCP requests, responses, tool definitions, results, and identifiers; appendix inventory contains 23 artifact categories. | Controlled environments and recoverable plaintext. Volatile loss matters; identifiers need not establish chronology. MCP activity alone does not prove AI involvement. |
| [Gruber and Hilgert (2026), OpenClaw](https://arxiv.org/pdf/2604.05589v2), English; full text of v2 | Table 1, p. 7; Table 2, p. 15 | Sixteen artifact locations, including configuration, session JSONL, authentication profiles, scheduled jobs, and subagent records; five-plane taxonomy. | OpenClaw 2026.2.2-3 on Debian 13, disk analysis. Table 2 cross-maps published inventories; it is not a new empirical validation across all mapped platforms. |
| [Wang et al. (2026)](https://arxiv.org/html/2606.04990v6), English; survey preprint v6, full text | Tables 1 and 2 | Six-dimensional taxonomy; separates provenance origin from trace assurance, including logged, tamper-evident, and attested records. | Conceptual organization, not a validated attacker-AI detector. China-Australia institutional collaboration does not make this a Chinese-language publication. |
| [Zhang et al. (2026), Exhibit](https://arxiv.org/html/2612.02531v1), English; preprint v1, full text | Table I | Connects claims to required records for source-to-sink flow, authority, policy, integrity, replay, and recurrence. | Limited evaluations against an explicit evidence contract. Sealing preserves a record after capture; it does not establish prior truth or completeness. |

The last two entries are **evidence-model tables**, rather than lists of disk or memory paths. They are retained because they help specify what a recovered record can support.

## Empirical and acquisition comparators

| Source | Verified access and contribution | Interpretation boundary |
| --- | --- | --- |
| [Walker et al. (2024), AutoGen](https://doi.org/10.1145/3664476.3670908), English | Author-university metadata and abstract: forensic analysis of Microsoft's multi-agent platform, including memory evidence. | The abstract distinguishes strong evidence of platform use from limited human-versus-agent attribution. No table location verified here. |
| [Kang et al. (2025)](https://doi.org/10.22798/KDFS.2025.19.6.69), Korean | Journal metadata and abstract: Windows comparison of API-based and standalone LLM artifacts, with disk-image acquisition and analysis. | Full-text tables, exact application versions, and recovery rates were not checked. Preserve as a relevant acquisition reference with restricted verification. |
| [신은별 and 손태식 (2025)](https://doi.org/10.22798/kdfs.2025.19.2.20), Korean | Journal metadata and abstract: artifacts from ChatGPT, Copilot, and Gemini applications in iOS, including account, conversation, and cookie evidence. | Application traces require event and account correlation. Full-text table numbers and detailed experimental conditions were not verified. |
| [Ediga and Chattopadhyay (2026), TRACE](https://arxiv.org/html/2605.01186v2), English | Preprint v2, full text: terminal-command fingerprints across seven known model families and 2,028 controlled sessions. Section 4.1 reports macro F1 0.981; Table 3 gives per-family results. Held-out-scaffold testing in Table 7 averages macro F1 0.815. | The experiment assumes AI agents. It is not a human-versus-AI classifier or operator-identity test. Table 8 tests feature-space manipulation; results remain environment-dependent. |
| [Rabieinejad et al. (2026), ALTEDA](https://doi.org/10.1016/j.ipm.2026.104768), English | Publisher abstract and introductory material: application, network, and system logs support detection and localization in a multi-agent medical workflow, evaluated on 800 red-teamed traces. | Attribution concerns implicated agents and interactions within a known system. It does not identify an external attacker, sponsor, or national origin. No table location verified. |
| [Rampášek et al. (2026)](https://doi.org/10.1016/j.fsidi.2026.302242), English | Publisher abstract and introductory material: local, intermediary, and provider layers organize AI-trace location and access questions. | A proposed collection and legal-access model, not an empirical classifier of attacker AI use. Detailed full-text tables were not checked. |

TRACE v2 was revised on December 1, 2026. Wang et al. v6 is dated October 15, 2026; Exhibit v1 is dated December 1, 2026. The OpenClaw record describes IMF 2026 acceptance and publication in *Digital Threats: Research and Practice*; the inspected tables are from arXiv v2, dated October 19, 2026. A version change may alter tables and reported results.

## Primary operational reporting

These are first-party reports of investigations or telemetry, rather than controlled comparisons or independently audited raw datasets. Reported actor affiliations remain the reporting organizations' assessments.

| Source and language | Evidence described by the source | Use and limitation |
| --- | --- | --- |
| [JPCERT/CC (2026)], Japanese | Investigation of attack infrastructure describes AI-assisted activity and shows agent-related directories and configuration files. | A useful field example connecting infrastructure examination with suspected tool use. Directory names alone do not establish model execution, prompts, or autonomy. The article includes a separate infrastructure example; do not merge every illustration into one incident. |
| [Check Point Research (2026)], English | ARTEX investigation reports analysis of ten exposed operator databases, including prompts, configuration, tool activity, and token information. | Operational records offer more direct context than code style. Shared versions or build tags can reflect common distribution, rather than a single controller. |
| [Moses (2026), AWS], English | MadPot observations include AI inference requests containing task context, tool history, and a knowledge graph associated with ARTEX. | AWS explicitly distinguishes captured context from actions elsewhere that it did not observe and outcomes it could not verify. Agent-reported success is not independently confirmed effect. |
| [F6 (2026)], Russian | Examples combine coding-style clues, AI-tool infrastructure, and prompt injection against defenders' AI systems. | These are different evidentiary claims. Style, tool presence, and an attack on a victim's AI do not each demonstrate attacker-controlled agent execution. The report does not provide a calibrated attribution-accuracy test. |

[JPCERT/CC (2026)]: https://blogs.jpcert.or.jp/ja/2026/10/web_api_attacks.html
[Check Point Research (2026)]: https://research.checkpoint.com/2026/hacking-on-autopilot-inside-artex-cybercrime-campaigns/
[Moses (2026), AWS]: https://aws.amazon.com/blogs/security/amazon-threat-intelligence-observes-threat-actors-running-cybercrime-campaigns-with-artex-ai-agents/
[F6 (2026)]: https://www.f6.ru/media-center/press-releases/apt-ai/

## Attributing actions to an AI agent or a human operator

**Supplement added 2026-12-22.** Use one record per action. A human may set the objective, an agent may select a tool, and a service may execute the request. Attribute each role separately. Record the observed effect even when the decision-maker remains unknown.

The cases below follow [Maes (2026, pp. 32-35)](https://www.sans.org/blog/unplug-model-offensive-autonomous-frameworks-three-part-series), a secondary synthesis of operational reports. The labels describe the claims supported by that account. They have not been independently validated against raw incident telemetry.

| Case and reporting organization | Action and outcome | Attribution and limits |
| --- | --- | --- |
| Hermes Agent, Unit 42 | Two automated attempts failed. | Attribute the attempts to the agent. Neither attempt establishes successful access. |
| Same operator, Unit 42 | Separate manual operations resulted in data theft from three organizations. | Attribute the theft to the human operator. Keep these events separate from the failed agent attempts. |
| OpenClaw, Cisco Talos | An operator-built agent extracted a database containing records for more than 1,300 users. | The report supports agent execution. The degree of human supervision during extraction remains unresolved. |
| ARTEX, Dragos | An operator used ARTEX to check keys already in the operator's possession. | Record tool-assisted validation. Who obtained the keys and who selected each check remain unresolved. |

### Coding an action for attribution research

1. **Define the event.** Record the action, target, time window, session and source. Distinguish a proposal, an issued request, an execution attempt and a verified effect.
2. **Assign roles.** Record who set the objective, selected the action, approved it and initiated execution. For each role, use human, AI agent, other automation, joint or unknown. Identify the executing process and credential separately. Use joint only when evidence links both parties to that specific decision.
3. **Test competing explanations.** Compare operator input and approval records with model outputs, tool calls and execution logs. Link them by request ID or trace ID where available. Check for manual replay, scheduled automation and shared credentials. Missing operator logs alone cannot establish autonomy.
4. **Verify the outcome.** Corroborate the claimed effect with independent host, application or network records. Record confidence and contradictory evidence separately for each role and for the outcome. A confirmed transfer can coexist with an unknown initiator.

**Example research error.** Labeling the entire Hermes campaign as an agent success would turn two failed attempts into positive training examples. Keep the attempts and manual theft in separate records linked by campaign ID. Keep the campaign in one data split to reduce leakage between training and evaluation.

## Additional Russian and German context

| Source and language | Verified content | Appropriate use |
| --- | --- | --- |
| [Lukatsky (2015)](https://pircenter.org/editions/lukackij-a-v-opredelenie-istochnika-kiberatak-indeks-bezopasnosti-2015-t-21-2-113-s-73-86/), Russian; full text | Prose indicator list, printed pp. 81-82 / PDF pp. 9-10: registration, timing, code, language, and contextual intelligence. | Historical collection categories. This is not a table, and its linguistic claims should not be treated as validated nationality identification. |
| [Steffens (2018)](https://doi.org/10.1007/978-3-662-55954-3), German; book metadata, contents, and chapter summaries | Malware chapter, pp. 41-55; false-flags chapter, pp. 127-137. The malware summary discusses language resources, timestamps, debug data, cryptographic implementations, and code similarities. | Interpretive background for technical clues and deception. The full book and specific table contents were not inspected. |
| [Bendiek and Schulze (2021)](https://doi.org/10.18449/2021S17v02), German; full text of corrected v02 | Table 1, printed pp. 14-15 / PDF pp. 16-17, concerns legal criteria; printed p. 11 discusses language-related false flags. | Connect evidence evaluation to historical EU sanctions decisions. This is not an artifact inventory or a statement of current law. |

## Implications for the evidence taxonomy

The following is **repository synthesis**. It organizes questions for collection and review; it does not assign universal reliability scores or assert a validated attribution model.

### Define the claim before comparing evidence

| Analytical object | Example question | Required distinction |
| --- | --- | --- |
| Application or protocol use | Was a particular service or interface used? | Installation, cached material, and recorded interaction can support different claims. |
| Agent participation | Did a model-driven component contribute to this operation? | A tool name or MCP exchange needs evidence of the model-mediated process. |
| Execution and effect | What action was requested, attempted, reported, and independently observed? | A successful tool response and a durable external change require separate checks. |
| Component or model family | Which known agent or model best explains these traces? | Closed-set benchmark classification depends on the candidate set and deployment conditions. |
| Human or organizational control | Who directed, authorized, or controlled the activity? | An account, shared framework, or language clue alone leaves the controlling actor unresolved. |
| State responsibility | Under which applicable rule can conduct be attributed to a State? | This requires its own legal assessment, beyond technical clustering. |

### Extend the evidence record

| Proposed field | What to preserve | Why it matters |
| --- | --- | --- |
| Claim and scope | Precise asserted event, object, time window, and attribution level | Prevents evidence of tool use from silently becoming a claim of identity or sponsorship |
| Acquisition surface | Endpoint, browser, memory, orchestrator, intermediary, provider, or affected service | Makes collection coverage and unavailable evidence explicit |
| Environment | Application and model identifiers as recorded, operating system, transport, schema, and versions | Supports comparison against the tested environment and later reproduction |
| Origin and transformation | Original record, extraction method, transformations, and links to derived interpretations | Distinguishes an observed event from an inference or generated explanation |
| Integrity and completeness | Capture time, hashes or signatures where available, retention, gaps, and tampering exposure | Separates preservation after capture from truth and coverage before capture |
| Authority and delegation | Effective account, permission scope, approval record, and parent/child task relationships | Supports a specific control or authorization claim without equating credentials with a person |
| Event correlation | Request, response, session, task, and affected-object links, with clock assumptions | Avoids treating a reused identifier or an assumed ordering as proof of causation |
| Observed effect | Independently acquired file, process, network, or service change | Tests the distinction between a reported result and an externally observed outcome |
| Alternative explanations | Shared tooling, copied records, synchronization, contamination, compromise, or deliberate imitation | Makes competing explanations reviewable |
| Dependence and confidence | Common upstream sources, corroboration needs, uncertainty, and revision conditions | Prevents duplicate reporting from being counted as independent support |

The strongest research opportunity is to test these distinctions across platforms and realistic acquisition conditions, with independent ground truth for **AI participation**, **execution**, and **operator control**. Existing inventories help design acquisition; their presence does not establish a universal signature of attacker AI use. A useful evaluation would include human-only activity, ordinary automation, mixed human-agent activity, shared frameworks, missing records, and deliberate deception.

Language should remain three separate fields: natural-language behavior, environment/locale configuration, and programming-language or toolchain choice. In an AI-mediated workflow, each observed string can also originate from a user, model, template, library, or copied artifact. The repository should record that origin as unresolved unless the evidence supports a narrower conclusion.

## Relationship to existing repository material

- [Research plan: Cyber Attribution in AI-Mediated Operations](Cyber-Attribution-in-AI-Mediated-Operations-Research-Plan.md) develops the central question, claim objects, and proposed evaluation of shared tooling versus shared control. It is a research design, not a report of completed experiments.
- [Attribution Artifacts and Evidence Taxonomy](Attribution-Artifacts-and-Evidence-Taxonomy.md) contains the foundational tables, collection matrix, and the earlier Ma et al. acquisition reference.
- [Chinese APT Attribution Research](Chinese-APT-Attribution-Research-2024-2026.md) already covers Yang, Lin, Chen, Liu, and other relevant studies. Re-searching those sources does not create new independent references.
- [AI-Based Cyber Attribution](AI-Based-Cyber-Attribution.md) separates AI-assisted analysis from investigation of AI activity.
- [Source and Evidence Evaluation](Source-and-Evidence-Evaluation.md) addresses source quality, dependence, and analytical confidence.
- [International Law and State Responsibility](International-Law-and-State-Responsibility.md#agentic-ai-and-responsibility-attribution) contains the separate responsibility discussion, including Teichmann (2026).
- The previously added [Synthetic Forensics reference draft](https://syntheticforensics.org/fields/agent-forensics/) remains supplementary guidance. It does not replace the empirical studies or primary protocol specifications.

## References and access records

An, J.-m., Yang, J., Cho, H., & Jang, J. (2026). iOS 웹 브라우저 기반 ChatGPT 아티팩트 분석 [Forensic artifact analysis of web-based ChatGPT services on iOS]. *ASK 2026 학술발표대회 논문집, 33*(1), 379-381. https://doi.org/10.3745/PKIPS.y2026m05a.379

- Checked the [conference PDF](https://www.manuscriptlink.com/society/kips/conference/ask2026/file/downloadSoConfManuscript/abs/KIPS_C2026A0318F), including Table 1, and [publication metadata](https://koreascience.kr/article/CFKO202617754169683.page).

Bendiek, A., & Schulze, M. (2021). *Attribution als Herausforderung für EU-Cybersanktionen: Eine Analyse von WannaCry, NotPetya, Cloud Hopper, Bundestag-Hack, OVCW* [Attribution as a challenge for EU cyber sanctions] (SWP-Studie 17, corrected version). Stiftung Wissenschaft und Politik. https://doi.org/10.18449/2021S17v02

- Checked the [institutional report](https://www.swp-berlin.org/publications/products/studien/2021S17_AttributionCyberangriffe.pdf); v02 records a correction dated December 2, 2021.

Check Point Research. (2026, November 5). *Hacking on autopilot: Inside ARTEX cybercrime campaigns*. https://research.checkpoint.com/2026/hacking-on-autopilot-inside-artex-cybercrime-campaigns/

Ediga, M., & Chattopadhyay, S. (2026). *Trace: Unmasking AI attack agents through terminal behavior fingerprinting* (Version 2) [Preprint]. arXiv. https://doi.org/10.48550/arXiv.2605.01186

F6. (2026, October 27). *Гибридный заход: 9 прогосударственных групп атакуют Россию с помощью ИИ* [Hybrid operations: Nine state-linked groups attack Russia using AI]. https://www.f6.ru/media-center/press-releases/apt-ai/

Gruber, J., & Hilgert, J.-N. (2026). Foundations for investigations of agentic AI systems from the forensic analysis of OpenClaw. *Digital Threats: Research and Practice*. https://doi.org/10.1145/3848419

- Publication status and related DOI are reported in the [authors' arXiv record](https://arxiv.org/abs/2604.05589). Tables were checked in [v2](https://arxiv.org/pdf/2604.05589v2); final publisher pagination was not verified.

JPCERT/CC. (2026, October 15). *連続不正アクセス事案の攻撃手法に関する調査* [Investigation of attack techniques in successive unauthorized-access incidents]. JPCERT/CC Eyes. https://blogs.jpcert.or.jp/ja/2026/10/web_api_attacks.html

Kang, J.-m., Kim, Y.-e., Kim, S.-a., Moon, H.-j., Shim, J.-w., & Cho, S.-j. (2025). API 기반 LLM과 독립 실행형 LLM의 디지털포렌식 아티팩트 비교·분석 및 활용 방안 [Comparative analysis and utilization of digital forensic artifacts from API-based and standalone LLMs]. *Journal of Digital Forensics, 19*(6), 69-95. https://doi.org/10.22798/KDFS.2025.19.6.69

- Checked [KCI metadata and abstract](https://www.kci.go.kr/kciportal/ci/sereArticleSearch/ciSereArtiView.kci?sereArticleSearchBean.artiId=ART003297067). Pagination follows the journal record.

Lukatsky, A. V. (2015). Определение источника кибератак [Determining the source of cyberattacks]. *Индекс безопасности, 21*(2 [113]), 73-86. https://pircenter.org/editions/lukackij-a-v-opredelenie-istochnika-kiberatak-indeks-bezopasnosti-2015-t-21-2-113-s-73-86/

Maes, J.-F. (2026). *Unplug the model: Offensive autonomous frameworks: A three-part series*. SANS Institute. https://www.sans.org/blog/unplug-model-offensive-autonomous-frameworks-three-part-series

- Part 2, pp. 32-35, provides the case comparisons. The coding procedure above is a proposed research method for this repository.

Markov, A. S., & Romashkina, N. P. (2022). Проблема выявления источника (атрибуции) кибератак - фактор международной безопасности [Identifying the source of cyberattacks as an international security issue]. *Мировая экономика и международные отношения, 66*(12), 58-68. https://doi.org/10.20542/0131-2227-2022-66-12-58-68

- Checked the publisher PDF through its document viewer; [article record](https://www.imemo.ru/publications/periodical/meimo/archive/2022/12-t-66/the-world-at-the-beginning-of-millennium/the-problem-of-identifying-the-source-atribution-of-cyberattacks-an-international-security-factor).

Mimura, M. [三村守]. (2019). サイバー攻撃のアトリビューションのための統計学的アプローチ [A statistical approach to cyberattack attribution]. *オペレーションズ・リサーチ, 64*(10), 607-613. https://orsj.org/wp-content/corsj/or64-10/or64_10_607.pdf

Moses, C. J. (2026, November 13). *Amazon Threat Intelligence observes threat actors running cybercrime campaigns with ARTEX AI agents*. AWS Security Blog. https://aws.amazon.com/blogs/security/amazon-threat-intelligence-observes-threat-actors-running-cybercrime-campaigns-with-artex-ai-agents/

Rabieinejad, E., Zarrinkalam, F., & Dehghantanha, A. (2026). Beyond the prompt: Log-based threat detection and attribution for multi-agent LLMs. *Information Processing & Management, 63*(6), Article 104768. https://doi.org/10.1016/j.ipm.2026.104768

Rampášek, M., Sokol, P., & Čentéš, J. (2026). AI traces and e-evidence in criminal investigations. *Forensic Science International: Digital Investigation, 59*, Article 302242. https://doi.org/10.1016/j.fsidi.2026.302242

Satter, A., Salmon, M., Muhanna, L., Spinosa, T. T., Gharaibeh, T., & Baggili, I. (2026). With or without logs: Memory forensic reconstruction of Model Context Protocol (MCP) activity in agentic LLM systems. *Forensic Science International: Digital Investigation, 57*(Supplement), Article 302130. https://doi.org/10.1016/j.fsidi.2026.302130

- Checked the [DFRWS camera-ready paper](https://dfrws.org/wp-content/uploads/2026/04/DFRWS_USA_2026_Camera_Ready_Paper_82.pdf), including Tables 5 and A.6 and the limitations discussion.

Steffens, T. (2018). *Auf der Spur der Hacker: Wie man die Täter hinter der Computer-Spionage enttarnt* [On the trail of hackers: Identifying the perpetrators behind cyberespionage]. Springer Vieweg. https://doi.org/10.1007/978-3-662-55954-3

- Checked publisher contents and chapter summaries, including [malware analysis](https://doi.org/10.1007/978-3-662-55954-3_3). No full-book or table inspection is claimed.

Walker, C., Gharaibeh, T., Alsmadi, R., Hall, C., & Baggili, I. (2024). Forensic analysis of artifacts from Microsoft's multi-agent LLM platform AutoGen. In *Proceedings of the 19th International Conference on Availability, Reliability and Security* (Article 198, pp. 1-9). Association for Computing Machinery. https://doi.org/10.1145/3664476.3670908

- Checked the [author-university record and abstract](https://repository.lsu.edu/eecs_pubs/2325/).

Wang, Y., Zhang, J., Wu, Z., Cai, T., Liu, Z., Sun, Z., Zheng, M., Dong, M., Qiu, Y.-X., Yin, X., & Zhu, Y. (2026). *From agent traces to trust: A survey of evidence tracing and execution provenance in LLM agents* (Version 6) [Preprint]. arXiv. https://doi.org/10.48550/arXiv.2606.04990

Zhang, J., Xia, H., Wu, S., Li, C., Yue, J., & Tu, B. (2026). *Forensic answerability: When do AI agent records support a claim?* [Preprint]. arXiv. https://doi.org/10.48550/arXiv.2612.02531

신은별, & 손태식. (2025). iOS 환경 내 생성형 AI 애플리케이션의 아티팩트 분석 [Analysis of generative AI applications artifacts in iOS environment]. *디지털포렌식연구, 19*(2), 20-37. https://doi.org/10.22798/kdfs.2025.19.2.20

- Checked [journal metadata and abstract](https://www.dbpia.co.kr/journal/articleDetail?nodeId=NODE12172007). Native author names are retained rather than imposing an unverified romanization.

The page contains original curation and analytical synthesis. Linked publications retain their own licenses; their full texts and datasets are not reproduced here.
