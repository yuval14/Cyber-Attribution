# Cyber Manoeuvre Analytical Framework (CMAF) - concept v0.1

**Status:** Proposed analytic synthesis, not a validated scale or adopted doctrine.

| Dimension | Construct | Illustrative observable | Common confounder |
| --- | --- | --- | --- |
| Access | Ability to reach or remain in relevant cyber terrain | Validated access continuity over a bounded period | Mere presence without actionable utility |
| Position | Relative operational advantage | Access to relevant functions or information compared with baseline | No evidence of adversary disadvantage |
| Tempo | Ability to choose timing and retain initiative | Documented sequence aligned with an external decision window | Coincidental timing or post-hoc narrative |
| Control | Effective freedom of action | Changes to available options and reversible/irreversible controls | Technical control without decision authority |
| Integration | Coordination across domains | Corroborated synchronization with a physical or information operation | Parallel independent incidents |
| Effect | Operational or strategic consequence | Independently observed mission change or campaign outcome | Outage wrongly equated with strategic success |

## Recommended coding
Use ordinal evidence grades (not psychometric scores): **documented**, **plausible but uncorroborated**, **contested**, **not observed**, **not assessable**. Record a justification and source for every field. Never mechanically sum grades or assert construct validity.

## Hypotheses for future empirical testing
- H1: Repeated access alone does not reliably predict strategic advantage without timing and mission integration.
- H2: Defensive reconfiguration can constitute manoeuvre when it demonstrably improves friendly freedom of action or denies adversary options.
- H3: Public evidence often underdetermines whether synchronized cyber and kinetic incidents formed a unified operation.

## Methodological guardrails
Separate cases from dependent publications; specify unit of analysis; pre-register inclusion rules where feasible; distinguish operational effectiveness from technical compromise; perform rival-hypothesis analysis; assess observability bias; avoid treating technical telemetry as proof of state responsibility.

Related: [Attribution warfare](../../Frameworks/Attribution-Warfare-and-Counter-Attribution.md), [Research Data](../../Research-Data/README.md).

## Prior-art comparators for an option-space and mission advantage paper

- [Shaping attacker behavior: Evaluation of an enhanced cyber maneuver framework](https://doi.org/10.1007/978-3-031-05563-8_23) (2022): Evaluates a framework shaping attacker behaviour; related research lineage to McKneely et al. (2023), not an independent external replication.
- [Who touched my mission: Towards probabilistic mission impact assessment](https://doi.org/10.1145/2809826.2809834) (2015): Combines system-object dependencies, mission-task-asset mappings and Bayesian inference to assess likelihood of mission impact. Strong prior art against generic mission-effect measurement novelty claims.
- [Analyzing mission impacts of cyber actions (AMICA)](https://www.ll.mit.edu/r-d/publications/analyzing-mission-impacts-cyber-actions-amica) (2015): Combines discrete-event simulation, process and dependency models to quantify cyber attack and defence effects on mission objectives. A close methodological comparator, distinct from official NATO doctrine.
- [Terrain in cyberspace operations: Terminology](https://doi.org/10.1184/R1/27306129) (2024): Clarifies key cyber terrain and mission-relevant terrain terminology, warning against ambiguous transfer of physical-domain metaphors.
- [iMIA: Assessing mission risk in uncertain, interdependent AI systems](https://doi.org/10.1145/3779065) (2026): Mission impact and attack-defence reasoning in interdependent AI systems; close prior art for assessing mission outcomes, though not a direct cyber manoeuvre taxonomy.
- [A review of attacker-defender games and cyber security](https://doi.org/10.3390/g15040028) (2024): Review of game-theoretic models for attacker-defender interactions; relevant to avoiding novelty claims for ordinary adversarial game formulations.

Novelty warning: mission-effect quantification, attacker-defender games and manoeuvre-induced attacker behaviour already have substantial prior art. A novel model must demonstrate incremental explanatory validity against these baselines.

## Non-Western perspectives on induced operational vulnerability

- [Xu & Wu (2024)](https://www.81.mil.cn/yw_208727/16295522.html) discuss disturbance and rebalancing of operational systems.
- [Liu (2018)](https://www.mod.gov.cn/gfbw/jmsd/4816711.html) analyzes structural vulnerabilities in tightly coupled command systems.
- [Raskin, Tarazevich & Tarasov (2015)](https://pstmprint.ru/2015/05/05/%D0%B8%D0%BD%D1%84%D0%BE%D1%80%D0%BC%D0%B0%D1%86%D0%B8%D0%BE%D0%BD%D0%BD%D1%8B%D0%B5-%D0%B2%D0%BE%D0%B9%D0%BD%D1%8B-%E2%84%961-2015/) present reflexive control as a decision-influence concept.
- [Tikhanychev (2024)](https://doi.org/10.7256/2454-0668.2024.2.36142) examines information processing and command-decision vulnerabilities.
- [Engstrom (2018)](https://www.rand.org/pubs/research_reports/RR1708.html) offers a Western secondary assessment of PLA systems-confrontation literature.

### Proposed two-path induction distinction

**Decision-mediated induction:** an adversary's response or decision to a manoeuvre changes its mission-relevant feasible options.

**System-mediated induction:** adaptation or rebalancing changes dependencies, redundancy, or coordination such that susceptibility differs from the no-manoeuvre baseline.

These are proposed analytic pathways, not mutually exclusive event categories. Crucially, **revealing a pre-existing dependency is not proof of inducing a new vulnerability**. Establish baseline state, response evidence, independent mission outcome, and counterfactual comparator. The Chinese military press sources are not equivalent to official NATO doctrine; the Russian articles are theoretical or analytical, and RAND is a Western secondary source.

## Proposed extension: Adversary Response and Attribution Evidence (v0.2 proposal)

This is a **separate evidentiary layer**, not a seventh CMAF manoeuvre dimension. Keep the six original dimensions (Access, Position, Tempo, Control, Integration and Effect) unchanged. A response induced by a defensive manoeuvre may support a narrower behavioural or campaign inference; it is not inherently actor identity, state sponsorship or legal responsibility.

| Question | Observable and coding requirement | Threat to inference |
| --- | --- | --- |
| Response | Timestamped change after a documented, authorized defensive action; compare with baseline | Coincidence, automation or sampling bias |
| Exposure | New tool, TTP, infrastructure dependency or operational interaction; log chain of custody | Pre-existing or planted artefact |
| Attribution gain | Compare passive-only attribution with passive-plus-response evidence on the same case and label; specify which attribution layer improves | Circular reasoning, dependent evidence, confirmation bias |
| Independent corroboration | Evidence from independently collected channels; record plausible rival hypotheses and confidence sensitivity | False flags, induced artifacts and collection contamination |

**Proposed evaluation protocol:** (1) record authorized objective, scope, constraints and baseline; (2) timestamp manoeuvre and exposure window; (3) preserve event telemetry and separate induced from independent evidence; (4) score causal alternatives; (5) compare attribution judgement at fixed evidence cutoffs, without and with the induced observation; (6) assess false positives, mission impact, privacy, legal limits and reproducibility. Avoid covert experimentation outside authorized systems.

**Source positioning:** [MITRE Engage (2022)](https://engage.mitre.org/wp-content/uploads/2022/04/EngageHandbook-v1.0.pdf) is practitioner process guidance; [Heckman et al. (2013)](https://doi.org/10.1016/j.cose.2013.03.015) is a bounded wargame; [McKneely et al. (2022)](https://doi.org/10.1007/978-3-031-05563-8_23) and [McKneely et al. (2023)](https://hdl.handle.net/10125/103448) already cover attacker behavioural response. [Pikner (2021)](https://www.armyupress.army.mil/Journals/Military-Review/English-Edition-Archives/March-April-2021/Pikner-Military-Deception/) provides multi-domain deception context. Russian reflexive-control discussions, including the **unverified** Thomas (2002) abridgment, motivate hypotheses but are not measured validation. This proposed extension does not assert construct validity or a proven attribution improvement.
