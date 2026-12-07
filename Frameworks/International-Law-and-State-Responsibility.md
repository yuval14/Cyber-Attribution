# International Law and State Responsibility in Cyber Attribution

ARSIWA (2001) is not a treaty; many provisions reflect customary international law. Article 2 requires conduct attributable to a State and breach of an applicable international obligation. Intelligence confidence is not a legal evidentiary standard.

| Article | Attribution basis |
| --- | --- |
| 4 | State organs |
| 5 | Entities exercising delegated governmental authority in that capacity |
| 6 | Organs placed at another State's disposal exercising its governmental authority |
| 7 | Official conduct exceeding authority or contravening instructions |
| 8 | Instructions, direction or control |
| 11 | Acknowledgment and adoption as the State's own conduct |

## Article 8

Instructions, direction and control are alternative grounds. Effective control concerns the relevant operation (ICJ, Nicaragua, 1986; Bosnia v. Serbia, 2007). Overall control (ICTY, Tadić, 1999) concerns armed conflict classification and does not replace the ICJ State responsibility test.

```mermaid
flowchart TD
 A["Non-State actor"] --> B["Instructions"]
 A --> C["Direction"]
 A --> D["Effective control"]
 B --> E["Legal attribution if established"]
 C --> E
 D --> E
 E --> F["Breach of applicable international obligation"]
 F --> G["State responsibility if both elements are met"]
```

## State nexus indicators

This is an analytical aid, not an official legal hierarchy.

| Indicator | Legal significance |
| --- | --- |
| Strategic alignment or ideological affinity | Insufficient alone |
| Territorial nexus or tolerance | Insufficient alone |
| Funding, support or sponsorship | Insufficient alone to attribute a specific operation |
| Coordination | Fact-dependent |
| Specific instructions or direction | May establish Article 8 attribution |
| Effective control | May establish Article 8 attribution |
| State organ acting officially | Article 4; Article 7 where applicable |
| Acknowledgment and adoption as own conduct | Article 11, subject to its conditions |

## Independent responsibility

A State may be responsible for its own omission if it breaches an applicable obligation, even if the private operation is not attributable to it. The existence and scope of a general cyber due diligence obligation remain contested. Territorial origin alone does not establish breach.

Article 16 concerns interstate aid or assistance in an internationally wrongful act, subject to knowledge of the circumstances and the act being wrongful if committed by the assisting State. The ILC commentary also addresses assistance with a view to facilitating the act; the precise mental element is debated. Article 16 is not a rule for attributing private conduct.

## Agentic AI and responsibility attribution

[Teichmann (2026)](https://doi.org/10.1080/17579961.2026.2718578) examines the gap between tracing an autonomous cyber operation and identifying an actor who can bear responsibility. He compares State responsibility, product liability, and electronic personhood, then proposes anticipatory, distributed accountability centered on deployer due diligence and traceability.

This is a **conceptual legal and governance argument**, not an artifact-classification experiment or an AI-use detector. The article uses responsibility broadly, spanning moral answerability and legal liability. Its proposed allocation of duties should not be represented as a universally settled rule of current law.

### Verified passage and evidence relevance

Section 6.4, **"Traceability as the linchpin," pp. 1014-1015**, discusses execution traces, agent identifiers, standardized activity logs, and monitoring interfaces. In the supplied publisher PDF, these are **PDF pages 17-18**, because the file includes a cover page. The full article contains no tables; this source is a conceptual complement to the repository's artifact inventory.

The following table is a **repository synthesis**, not a table reproduced from the paper or a legal test:

| Question to keep separate | Candidate records to examine | What remains to be established |
| --- | --- | --- |
| Which system participated? | Model-service records, runtime identifiers, task/session links, and configuration history | Authenticity and linkage to the operation; a model name alone does not identify a controller |
| Which action and effect occurred? | Tool requests, responses, execution events, and independently acquired destination records | The difference between a requested action, reported success, and corroborated effect |
| Which person or organization exercised operational control? | Deployment decisions, permissions, instructions, approval history, and intervention records | Actual control at the relevant time; account ownership alone is insufficient |
| What oversight was available and exercised? | Monitoring configuration, alerts, review records, containment settings, and incident response history | Knowledge, timing, practical ability to intervene, and relevant competing explanations |
| What responsibility follows under an applicable rule? | Supported factual findings linked to the relevant legal obligations and attribution criteria | Each required legal element; technical causation or identification does not by itself establish liability or State responsibility |

For this repository, **technical reconstruction, human or organizational control, and legal responsibility remain separate assessments**. The article's discussion of a responsibility gap does not displace the distinction between attributing conduct to a State and establishing breach of an applicable obligation, explained above.

**Verification and limits:** Bibliographic details and the passages above were checked against the supplied publisher PDF. The article reconstructs its motivating incident from public reporting; this curation does not independently verify those incident claims or a historical-priority claim. It presents no original dataset or benchmark validating attribution accuracy.

See [agent execution and delegation evidence](Attribution-Artifacts-and-Evidence-Taxonomy.md#ai-agent-execution-and-delegation-evidence) for collection questions and [AI-based cyber attribution](AI-Based-Cyber-Attribution.md#forensics-and-responsibility-of-ai-agent-activity) for the distinction between using AI in analysis and investigating AI activity.

## Integration with intelligence assessment

```mermaid
flowchart TD
 A["Five analytical attribution dimensions"] --> B["Separate confidence judgments"]
 B --> C["Legal attribution under applicable rule"]
 C --> D["Breach of applicable obligation"]
 B --> E["Separate assessment of own omission or interstate assistance"]
 D --> F["State responsibility assessment"]
 E --> F
 F --> G["Lawful response options"]
```

Document evidence provenance, dependencies, competing hypotheses and uncertainty. Strategic alignment is not proof of responsibility. Consider circumstances precluding wrongfulness. Attribution does not automatically authorize force.

Articles 30-31 address cessation, assurances of non-repetition where warranted and full reparation. Articles 35-37 address restitution, compensation and satisfaction. Countermeasures are subject to Articles 49-54 and may not involve threat or use of force.

## References

- International Law Commission. (2001). *Draft articles on responsibility of States for internationally wrongful acts, with commentaries*. United Nations. https://legal.un.org/ilc/texts/instruments/english/commentaries/9_6_2001.pdf
- International Court of Justice. (1986). *Military and paramilitary activities in and against Nicaragua*, merits, judgment. https://www.icj-cij.org/case/70
- International Court of Justice. (2007). *Application of the Convention on the Prevention and Punishment of the Crime of Genocide*, judgment. https://www.icj-cij.org/case/91
- International Criminal Tribunal for the former Yugoslavia. (1999). *Prosecutor v. Duško Tadić*, IT-94-1-A, appeals judgment.
- Schmitt, M. N. (Ed.). (2017). *Tallinn manual 2.0 on the international law applicable to cyber operations*. Cambridge University Press. (Non-binding expert analysis.)
- Mačák, K. (2016). Decoding Article 8 of the International Law Commission’s Articles on State Responsibility: Attribution of cyber operations by non-state actors. *Journal of Conflict and Security Law, 21*(3), 405-428. https://doi.org/10.1093/jcsl/krw014

- Teichmann, F. M. (2026). Agentic AI systems as a responsibility-attribution problem in autonomous cyber operations. *Law, Innovation and Technology, 18*(2), 999-1018. https://doi.org/10.1080/17579961.2026.2718578

[Five Analytical Dimensions of Cyber Attribution](Five-Analytical-Dimensions-of-Cyber-Attribution.md)
