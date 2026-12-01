# Research Data Library

![Research catalog by category](../Images/research-data-overview.svg)

[Interactive explorer (GitHub Pages, when enabled)](https://yuval14.github.io/Cyber-Attribution/explorer.html) · [JSON snapshot](catalog.json)

The explorer reads the canonical Markdown catalog directly, with a JSON snapshot as fallback. Counts in the static graphic reflect the documented snapshot.

A catalog of cyber research resources organized by data type, including incident records, actor-labeled samples, CTI reports, provenance data, SOC telemetry, emulation datasets, and attribution benchmarks.

## Credit and terms of use

Credit belongs to the dataset creators, publishers, and maintainers identified below. The respective dataset owners and maintainers are responsible for the accuracy and availability of their data. Access to and use of each source are subject to its owner's applicable terms of use, license, and access conditions. Consult the original source before downloading, reusing, or redistributing data, and cite the specific release or record used.

## Browse by data type

### Publication year and data origin

Publication year identifies a documented release where known; a paper year, collection year, or dataset designation is explicitly qualified when an exact release year has not been established. Unverified means the release date has not been confirmed, not that the data are unpublished. Live resources may have no fixed release. Data origin describes provenance, not correctness: real-world records may include unverified claims; controlled/emulated data are measured in testbeds; synthetic data are artificially generated; hybrid combines sources; derived data inherit the provenance of their inputs. Tooling and candidate papers are not independent datasets. Dates and origins are catalog-level assessments, not sample-level validation. See original publisher links for authoritative release metadata.


The categories distinguish research artifacts from knowledge bases, simulated activity, and derived copies. A source is listed once under its primary role; it can support more than one research task.

| Type | Section | Main research task |
| --- | --- | --- |
| Incident records | [Incident and campaign sources](#incident-and-campaign-sources) | Incident coding, public attribution, targeting, and campaign context |
| Impact records | [Critical infrastructure and service disruption](#critical-infrastructure-and-service-disruption) | Operational impact, disruption, and recovery |
| CTI text benchmarks | [Attribution and CTI benchmarks](#attribution-and-cti-benchmarks) | Attribution from descriptions and entity extraction |
| Actor-labeled samples | [Actor- and campaign-labeled malware datasets](#actor--and-campaign-labeled-malware-datasets) | Sample association with reported groups or campaigns |
| Reports and knowledge bases | [CTI reports and attribution knowledge bases](#cti-reports-and-attribution-knowledge-bases) | Evidence retrieval, name reconciliation, and hypothesis comparison |
| Host provenance | [System provenance and attack investigation datasets](#system-provenance-and-attack-investigation-datasets) | Causal reconstruction, graph analysis, and attack investigation |
| Security telemetry | [SOC and multi-source security logs](#soc-and-multi-source-security-logs) | SIEM event classification, cross-source investigation, and detection analytics |
| Telemetry coverage | [Telemetry coverage and evidence availability](#telemetry-coverage-and-evidence-availability) | Assess potential observability and collection bias |
| Adversary emulation | [Actor-inspired emulation datasets](#actor-inspired-emulation-datasets) | Controlled evaluation against a specified emulated behavior |
| Network telemetry | [Network intrusion detection datasets](#network-intrusion-detection-datasets) | Layer-2 behavior, protocol-aware detection, and temporal analysis |
| IoT telemetry | [IoT intrusion detection datasets](#iot-intrusion-detection-datasets) | Multi-source IoT detection and attack-stage analysis |
| Static malware data | [Static malware research datasets](#static-malware-research-datasets) | Detection, family classification, and static feature evaluation |
| Mobile malware data | [Mobile malware research datasets](#mobile-malware-research-datasets) | Android static and dynamic feature evaluation |
| Insider threat telemetry | [Insider threat and user behavior datasets](#insider-threat-and-user-behavior-datasets) | UEBA and identity-risk evaluation |
| Synthetic media | [Synthetic media and deepfake datasets](#synthetic-media-and-deepfake-datasets) | Forgery detection and provenance research |
| Binary code similarity and authorship | [Binary code similarity and authorship datasets](#Binary-code-similarity-and-authorship-datasets) | Compiler effects, function similarity and source-code lineage |
| Malware family evolution | [Malware family evolution and concept drift datasets](#Malware-family-evolution-and-concept-drift-datasets) | Temporal generalization, family labels and static features |
| Dynamic malware analysis | [Dynamic malware analysis datasets](#Dynamic-malware-analysis-datasets) | API behavior and comparison with static evidence |
| Derived data and tooling | [Corrected datasets and research tooling](#corrected-datasets-and-research-tooling) | Data preparation and reproducible comparison |
| Availability watchlist | [Research resources requiring access verification](#research-resources-requiring-access-verification) | Candidate resources not yet verified as usable downloads |

**Attribution boundary:** Maliciousness, malware family, campaign membership, reported group association, code authorship, and state responsibility are different targets. Preserve the original label meaning. An emulation of a named group's behavior is not an observed operation by that group. An original dataset and its corrected or preprocessed copy are not independent evaluation sets.

Catalog additions documented: December 1, 2026. This date refers to documentation and repository checks, not to downloading or validating every underlying sample archive. Existing incident and static-malware entries retain their source-specific release information.

## Incident and campaign sources

| Source | Publication year | Data origin | Publisher or maintainer | Coverage and unit | Access | Research use and limitations |
| --- | --- | --- | --- | --- | --- | --- |
| [EuRepoC Global Dataset](https://eurepoc.eu/database/) | 2022 (v1.0; extraction); 2025 (v1.3.2) | Real-world (coded public reports) | European Repository of Cyber Incidents (EuRepoC) | Global cyber incidents since 2000, with more systematic collection since 2023 | Downloadable releases and live table. [Version 1.3 and codebook](https://zenodo.org/records/14965395) | Compare incident, target, and attribution coding. Use incident IDs to avoid counting related rows as separate events. |
| [Cyber Events Database 2.0](https://gotech.umd.edu/cyber-events-database) | Unverified | Real-world (coded public reports) | University of Maryland, GoTech and CISSM | Global cyber events since 2014 | CSV, JSON, and codebook | Compare sectors and observable effects. Event date and publication date represent different observations. |
| [Dyadic Cyber Incident Dataset v2.0](https://doi.org/10.7910/DVN/CQOMYV) | 2022 (v2.0) | Real-world (coded public reports) | Brandon Valeriano and dataset collaborators | Historical incidents in interstate rivalries | Versioned download via Harvard Dataverse | Study rivalry and escalation. Check release coverage before using it for recent events. |
| [Cyber Operations Tracker](https://www.cfr.org/cyber-operations/) | Unverified | Real-world (reported operations) | Council on Foreign Relations | Publicly known state-sponsored incidents since 2005 | Web tracker | Examine suspected sponsorship and targeting. Record the source and confidence of the attribution. |
| [Significant Cyber Incidents](https://www.csis.org/programs/strategic-technologies-program/significant-cyber-incidents) | Unverified | Real-world (reported incidents) | Center for Strategic and International Studies | Selected significant incidents since 2006 | Web timeline | Identify cases and timelines. The selection criteria limit incidence and recovery comparisons. |
| [VERIS Community Database](https://verisframework.org/vcdb.html) | Unverified | Real-world (public disclosures) | VERIS Community Database contributors | Publicly reported security incidents, including data breaches | Open repository linked by VERIS | Compare coded incident characteristics. Public disclosure affects coverage. |
| [Cyber Attacks in Times of Conflict](https://cyberconflicts.protect.ngo/) | Unverified | Real-world (reported conflict incidents) | CyberPeace Institute | Incidents in the context of Russia's war against Ukraine | Public portal | Trace conflict-related activity and reported civilian harm. Distinguish claims from corroborated findings. |
| [Campaign escalation registry](https://scholar.dsu.edu/ccspapers/167/) | Unverified | Real-world (curated campaigns) | Salim Arfaoui, Patrick H. Engebretson, and Youssef Dr. Harrath | 54 documented campaigns from 2007 to 2025 | Research publication and registry description | Compare escalation coding. The curated sample supports method validation. |
| [Japan Cybersecurity Tracker](https://www.mkultraman.com/japan-cybersecurity-tracker/dataset/) | 2026 (documented release) | Real-world (disclosures) | Matthew Ketchum, MKUltraman | Organization-level cyber incident disclosures in Japan; one row per organization's notice, with sector, disclosure date, reported attack type, affected records, vendor exposure, and source links | Public summary; CSV available on request. CC BY 4.0 with attribution to Matthew Ketchum, MKUltraman | Study supplier dependencies and downstream exposure. Vendor links may be named, inferred, or unidentified; they are not threat actor attribution labels. Disclosure dates are not attack dates; related notices and record totals can overlap. Coverage depends on published disclosures. |
| [AI Incident Database (AIID) - Database Snapshots](https://incidentdatabase.ai/research/snapshots/) | 2021 (associated paper) | Real-world (reported AI incidents) | Responsible AI Collaborative | Reported incidents involving harms or near harms associated with deployed AI systems. Multiple reports can be linked to a single incident | Weekly full database snapshots in JSON, CSV, and MongoDB archive formats | Identify cases and trace their reporting history. Use incident IDs to deduplicate reports, record the snapshot date, and corroborate actor attribution independently. |
| [RansomLook](https://www.ransomlook.io/) | Unverified | Real-world (unverified victim claims and public reporting) | RansomLook project and contributors | Continuously updated ransomware group and victim-claim records collected from public sources | Public portal and API; consult current terms and endpoint documentation | Analyze claimed targeting, group activity and temporal patterns. Claims are not independently verified incidents or state attribution; deduplicate and corroborate with independent sources. The ACIG study used an enriched historical subset, not necessarily reproducible from the current live feed. |

Suggested citation for the Japan dataset release reviewed: Ketchum, M. (2026). *Japan Cybersecurity Tracker: Disclosed cyber incidents affecting organizations in Japan* [Data set, version of 2026-11-06]. MKUltraman. https://www.mkultraman.com/japan-cybersecurity-tracker/dataset/

Suggested citation for AIID: McGregor, S. (2021). Preventing repeated real world AI failures by cataloging incidents: The AI Incident Database. *Proceedings of the AAAI Conference on Artificial Intelligence, 35*(17), 15458-15463. https://doi.org/10.1609/aaai.v35i17.17817

## Conflict and political event datasets

These sources provide conventional-conflict or broader political-event context for cyber attribution and early-warning research. They are not cyber incident or actor-attribution datasets.

| Source | Publication year | Data origin | Publisher or maintainer | Coverage and unit | Access | Research use and limitations |
| --- | --- | --- | --- | --- | --- | --- |
| [UCDP Georeferenced Event Dataset (GED)](https://ucdp.uu.se/downloads/) | 2026 (Global version 26.1) | Real-world (coded armed-conflict events) | Uppsala Conflict Data Program (UCDP), Uppsala University | Georeferenced event-level data on organized violence and armed conflict | Download center with datasets, codebooks, and version history | Use as a conventional-conflict baseline or comparator alongside cyber incident data. GED is not a cyber incident or attribution dataset; its fatality-based event scope omits latent cyber activity and many non-fatal events. |
| [POLECAT Weekly Data](https://doi.org/10.7910/DVN/AJGVIT) | 2023 (initial deposit; versioned releases) | Derived (machine-coded news reports) | Program on Geostrategic Risk and POLECAT contributors | Geolocated and time-stamped political events coded from news in multiple languages | Weekly data releases via Harvard Dataverse; see [companion documentation](https://doi.org/10.7910/DVN/LMFPIP) | Provides non-fatal political-event context for conflict early warning. It is not a cyber-specific incident or attribution dataset; news coverage, coding, and source access constrain interpretation. |
| [ICEWS Coded Event Data (historical)](https://doi.org/10.7910/DVN/28075) | 2015 (Version 37.0; collection discontinued in 2023) | Derived (automatically coded news reports) | Integrated Crisis Early Warning System (ICEWS) contributors; Harvard Dataverse | Historical coded interactions between sociopolitical actors | Versioned archive and documentation on Harvard Dataverse | Useful for reproducing or comparing legacy event-based forecasting studies. Collection ended on April 11, 2023; POLECAT is a related successor. Not a cyber-specific dataset or a substitute for current POLECAT releases. |

## Critical infrastructure and service disruption

| Source | Publication year | Data origin | Publisher or maintainer | Coverage and unit | Access | Research use and limitations |
| --- | --- | --- | --- | --- | --- | --- |
| [Critical Infrastructure Tracker](https://cit.eurepoc.eu/) | Unverified | Derived (real-world EuRepoC records) | EuRepoC | Critical infrastructure incidents in EuRepoC | Public dashboard | Sector filtering. Records share provenance with the parent dataset. |
| [SMICI](https://smici.umd.edu/smici_database) | Unverified | Real-world (coded incidents) | University of Maryland, START | Cyber-physical and cyber-operational incidents affecting critical infrastructure | Public subset. Full data by request | Find cases with physical or operational impact. |
| [Critical Infrastructure Ransomware Attacks](https://sites.temple.edu/care/cira/) | Unverified | Real-world (reported ransomware incidents) | Temple University, CARE Lab | Ransomware incidents affecting critical infrastructure | Public project and dataset page | Build ransomware case samples and corroborate operational effects with original reporting. |
| [ROCCA](https://orionpolicy.org/records-of-critical-cyber-attacks-project/) | Unverified | Real-world (reported incidents) | Orion Policy Institute | Critical incidents affecting governments, infrastructure, and industry | Public dashboard | Compare significant cases across sectors. Review source and attribution on each record. |
| [The Observatory](https://www.16sectors.org/) | Unverified | Real-world (reported incidents) | The Observatory project | Cross-sector critical infrastructure incidents | Public web catalog | Track verification status when selecting records. |
| [Cyber Incident Tracer #HEALTH](https://cybilportal.org/publications/cyber-incident-tracer-health/) | Unverified | Real-world (reported incidents) | CyberPeace Institute | Disruptive cyberattacks affecting healthcare | Public resource listing | Identify reported impacts on care and corroborate recovery milestones. |
| [Breach Portal](https://ocrportal.hhs.gov/ocr/breach/breach_frontpage.jsf) | Unverified | Real-world (regulatory disclosures) | U.S. HHS Office for Civil Rights | U.S. reports of breaches of protected health information | Public regulatory portal | Confirm disclosures and affected organizations. Patient counts measure breach scope. |
| [Electric Disturbance Events](https://www.eia.gov/electricity/data/disturbance/disturb_events_archive.html) and [Event-Correlated Outage Dataset](https://catalog.data.gov/dataset/event-correlated-outage-dataset-in-america) | Unverified (two distinct sources) | Real-world (outage records); derived for correlated dataset | U.S. Department of Energy and Energy Information Administration | U.S. electric disturbances and outages from multiple causes | Public archive and downloadable dataset | Corroborate outage scope and timing. Establish the cyber link independently. |
| [EDGAR](https://www.sec.gov/edgar/search/) | Unverified (portal; 8-K Item 1.05 effective 2023) | Real-world (regulatory filings) | U.S. Securities and Exchange Commission | Public company filings, including Form 8-K Item 1.05 disclosures | Public search | Corroborate reported business and operational impact. Track incident, discovery, and filing dates separately. |

## Attribution and CTI benchmarks

| Source | Publication year | Data origin | Credit | Unit and access | Research use |
| --- | --- | --- | --- | --- | --- |
| [CTIBench - CTI-TAA](https://github.com/maveryn/cti-bench) | 2024 (associated paper) | Derived (CTI reports and benchmark annotations) | CTIBench authors and contributors | Downloadable threat actor attribution examples | Evaluate attribution from CTI descriptions against benchmark labels. |
| [AttackER](https://arxiv.org/abs/2408.05149) | 2024 (preprint) | Derived (annotated CTI text) | AttackER paper authors and dataset contributors | Annotated CTI text for named entity recognition. See publication for dataset details | Evaluate entity extraction as an input to attribution analysis. |

## Actor- and campaign-labeled malware datasets

These sources explicitly associate samples with reported groups or campaigns. For a Windows PE study, validate file format before inclusion and exclude other file types from the PE-only experiment.

| Source | Publication year | Data origin | Credit | Coverage and access | Research use and limitations |
| --- | --- | --- | --- | --- | --- |
| [APTMalware](https://github.com/cyber-research/APTMalware) | Unverified | Real-world (collected malware; report-derived labels) | Cyber Research contributors | 3,594 malware samples associated with 12 APT groups. Downloadable sample archives and a CSV mapping sample hashes to public threat intelligence reports | Supports sample-level attribution research. Filter to Windows PE and review the cited reports to distinguish observed group use from authorship or sponsorship. |
| [ADAPT](https://github.com/SecPriv/adapt) | 2024 (associated paper) | Real-world (collected samples; curated labels) | Aakanksha Saha and the ADAPT project, SecPriv | The project reports 6,134 samples associated with 92 threat groups and a separate test set of 230 samples with campaign and group labels. Executables and documents are represented. Full samples and feature files require a research access request to the maintainers | Supports campaign-level and group-level association across file types. Confirm access, release identity, labeling provenance, and the usable PE subset before selecting it as an experimental dependency. |
| [Cyber Science Lab APT Malware Dataset](https://cybersciencelab.com/datasets/apt-malware/) | 2020 (associated paper) | Real-world (malware samples and derived features) | Cyber Science Lab. Research by H. Haddadpajouh, A. Azmoodeh, A. Dehghantanha, and R. M. Parizi | 1,200 malware samples associated with five APT groups. The project describes header, opcode, bytecode, and system-call views and links to its dataset repository | The static views support comparison with the [MVFCC study](https://doi.org/10.1109/ACCESS.2020.3012907). Confirm which views and files are available before reproducing the benchmark. |

Reported group use does not establish who wrote the code or who operated every copy. Shared malware, code reuse, collection bias, and historical attribution changes can affect these labels.

## CTI reports and attribution knowledge bases

These resources provide context and reported relationships. They are not interchangeable with sample-level ground truth.

| Source | Publication year | Data origin | Credit | Unit and access | Research use and limitations |
| --- | --- | --- | --- | --- | --- |
| [APTnotes](https://github.com/aptnotes/data) | Unverified | Real-world (public reports) | APTnotes contributors | Public reports and blogs indexed by title, publisher, date, report hash, and link in CSV and JSON; report files are hosted externally | Supports evidence retrieval, CTI extraction, and source tracing. The index's SHA-1 identifies the report file, not a malware sample. Deduplicate reports and trace shared underlying sources. |
| [MITRE ATT&CK Groups](https://attack.mitre.org/groups/) | Unverified (continuously updated) | Real-world-derived knowledge base | MITRE ATT&CK | Public mappings from activity groups to reported techniques, software, campaigns, and source references | Supports behavior-based hypothesis comparison. Associated group names can overlap only partially; do not merge all names automatically. Technique coverage reflects public reporting rather than complete actor behavior. |
| [MISP Galaxy](https://github.com/MISP/misp-galaxy) | Unverified (continuously updated) | Real-world-derived knowledge base | MISP Project and contributors | Machine-readable clusters covering threat actors, tools, malware, and related concepts | Supports vocabulary alignment and enrichment. Distinguish actors, operations, campaigns, and activity clusters; retain source-specific names and provenance when resolving aliases. |
| [Malpedia](https://malpedia.caad.fkie.fraunhofer.de/) | Unverified (continuously updated) | Real-world (malware catalog and references) | Fraunhofer FKIE | Public malware family catalog with aliases and references, plus [mappings to actor groups](https://malpedia.caad.fkie.fraunhofer.de/actors). Sample access requires an invite-only account | Normalize family labels and corroborate reported group use. Check sample-level evidence before assigning an actor label. |
| [dAPTaset](https://github.com/GiuseppeLaurenza/dAPTaset) | 2019 (associated paper) | Derived (public CTI); tooling | Giuseppe Laurenza and Riccardo Lazzeretti | Research code associated with a semi-automatic method for collecting and mapping APT-related data from public sources | Supports dataset construction and relationship mapping. The repository description does not establish that a complete, current, ready-to-download sample corpus is available; verify data artifacts and dependencies separately. |
| [Brandefense Threat Actor Dataset](https://github.com/BRANDEFENSE/threat-actor-dataset) | Unverified (repository release date) | Derived (real-world CTI reports and curated relationships) | Brandefense and contributors | Threat actor profiles, aliases, malware, tools and reported techniques; repository advertises JSON, CSV and STIX 2.1 formats and CC BY 4.0. Confirm current release and license before use. | Alias reconciliation and evidence enrichment. Group-level relationships do not establish sample-level attribution; trace each assertion to its original source. |

## System provenance and attack investigation datasets

These datasets record or represent relationships among system activities. Their principal role is detection and reconstruction, not independent confirmation of real-world actor identity.

| Source | Publication year | Data origin | Credit | Coverage and access | Research use and limitations |
| --- | --- | --- | --- | --- | --- |
| [DARPA Transparent Computing (TC)](https://github.com/darpa-i2o/Transparent-Computing) | 2020 (Engagement 5 documentation) | Controlled / Emulated (instrumented testbeds) | DARPA and TC program performers | Engagement data, CDM schemas, tools, and red-team ground-truth documentation. The main README describes Engagement 5; bulk data are hosted externally | Supports process, file, and network relationship analysis and attack reconstruction. Record engagement, performer, schema, and subset. CADETS, THEIA, TRACE, and other performer streams belong to this program and should not be counted as unrelated corpora. Research-prototype data can be incomplete. |
| [DARPA OpTC](https://github.com/FiveDirections/OpTC-data) | 2019 (collection; release year unverified) | Controlled / Emulated (enterprise testbed) | DARPA, Boston Fusion, Five Directions, BAE, and Provatek | Windows 10 endpoint telemetry in eCAR, Bro network data, and red-team documentation. The release covers about 500 collected hosts from a 1,000-host test environment; the README reports about 1 TB of compressed JSON-compatible data. Bulk data are hosted externally | Supports enterprise-scale and cross-host investigation. Preserve host, time, and entity identifiers; review the project's errata. Red-team documentation is not equivalent to a complete event-by-event actor label. |
| [ATLAS](https://github.com/purseclab/ATLAS) | 2021 (associated paper) | Controlled / Emulated (attack scenarios and audit logs) | Abdulellah Alsaheel and coauthors, PurSec Lab | Audit logs, processed experiment inputs, graph and sequence generation code, and attack-investigation experiments | Supports attack-entity identification and reconstruction. The documented evaluation includes manual cleaning and result editing; define and report those decisions when reproducing or automating it. This project is distinct from MITRE ATLAS. |
| [StreamSpot](https://github.com/sbustreamspot/sbustreamspot-data) | 2016 (associated paper) | Controlled / Emulated (scenario graphs) | StreamSpot researchers; raw data credited to the University of Illinois Chicago team | The ALL dataset contains edges from 600 graphs covering five benign scenario types and one drive-by-download attack scenario type | Supports graph anomaly detection. The published preprocessing removes timestamps, encodes entity and edge types, and collapses some repeated edges. It is less suitable for detailed temporal or text-based forensic reconstruction. |

## SOC and multi-source security logs

| Source | Publication year | Data origin | Credit | Coverage and access | Research use and limitations |
| --- | --- | --- | --- | --- | --- |
| [SIEVE](https://www.cybersuite.it/en/sieve-cybersecurity-log-dataset-collection-forsiem-event-classification/) | 2025 (associated paper) | Synthetic (generated from log patterns) | Pierpaolo Artioli, Vincenzo Dentamaro, Stefano Galantucci, Alessio Magrì, Gianluca Pellegrini, and Gianfranco Semeraro; CYBERSUITE/BV TECH access contact | Six synthetic log datasets generated with SPICE from public log samples, with different perturbation levels and 30 balanced event classes. CSV columns: `category` and `log`. Access by email request to sieve.requests@bvtech.com, with affiliation, intended use, and a citation commitment | Supports SIEM event classification and log-text robustness evaluation. Class labels follow Elastic Common Schema categorization guidelines. Synthetic event categories are not actor-attribution labels or a provenance graph. Check source-pattern overlap across splits. See the [recommended BibTeX citation](#sieve-dataset-citation). |
| [OTRF Security Datasets](https://github.com/OTRF/Security-Datasets) | Unverified (multiple releases) | Controlled / Emulated (dataset-specific provenance varies) | Roberto Rodriguez, Jose Luis Rodriguez, and OTRF contributors | Collections of benign and malicious security events from multiple platforms, with project documentation and dataset links | Supports detection analytics and analyst or agent investigation. Choose a specific package and inspect its scenario, background activity, collection method, and labels; the repository is not one uniform provenance dataset. |
| [LANL Comprehensive, Multi-Source Cybersecurity Events](https://csr.lanl.gov/data/cyber1/) | 2015 (dataset citation) | Hybrid (operational telemetry and red-team activity) | Alexander D. Kent, Los Alamos National Laboratory | 58 consecutive days of de-identified authentication, process, DNS, network-flow, and red-team event data. Approximately 1.65 billion events and 12 GB compressed, according to the publisher | Supports lateral-movement and cross-source analysis. The red-team file labels selected authentication compromise events, not all malicious events or actor identities. De-identification limits semantic interpretation. |
| [Splunk BOTS v3](https://github.com/splunk/botsv3) | 2018 (documented release) | Controlled / Emulated (simulated enterprise activity) | Splunk BOTS authors and contributors | SOC investigation data spanning endpoint, network, cloud, and service sources; distributed as a pre-indexed Splunk package | Supports multi-source investigation and query-based agent evaluation. Installation depends on Splunk and documented add-ons; check version compatibility. It is not a neutral raw-log archive or a sample-to-actor attribution benchmark. |
| [LLNL Wintap ACME](https://gdo-wintap.llnl.gov/) | Unverified | Controlled / Emulated (simulated Windows enterprise) | Lawrence Livermore National Laboratory (LLNL) | Windows process, file and network telemetry in Parquet; data dictionary and downloads at source | Evaluate event-to-asset and evidence-source linkage. Testbed observations are not independent actor-attribution labels. |
| [SOCBED](https://github.com/fkie-cad/socbed-eval-acsac-2021) | 2021 (ACSAC evaluation) | Controlled / Emulated (testbed) | Fraunhofer FKIE and SOCBED contributors | Logs and alerts from 40 runs across two logging configurations; evaluation repository links to data | Evaluate how collection coverage changes visible evidence and analyst conclusions. Repeated runs are not independent real-world incidents. |
| [LANL Unified Host and Network Data Set](https://csr.lanl.gov/data/2017/) | 2017 (dataset designation) | Real-world (de-identified enterprise telemetry) | Los Alamos National Laboratory (LANL) | Approximately 90 days of Windows host events (JSON) and NetFlow (CSV), with consistent anonymized identities; download form at source | Link endpoints to network activity across sources. Anonymization and aggregation limit interpretation; no actor-attribution ground truth is established. |
| [Microsoft GUIDE](https://arxiv.org/abs/2407.09017v4) | 2024 (associated paper) | Real-world (analyst-labeled security incidents) | Microsoft; Scott Freitas, Jovan Kalajdjieski, Amir Gharib, and Robert McCann | Approximately 13 million evidence records across one million incidents with analyst triage labels; dataset access described in paper | Evaluate evidence-to-alert-to-incident triage traceability. Triage labels are not actor identity or state responsibility labels; verify available join keys. |

## Telemetry coverage and evidence availability

| Source | Publication year | Data origin | Credit | Coverage and access | Research use and limitations |
| --- | --- | --- | --- | --- | --- |
| [EDR Telemetry Project](https://www.edr-telemetry.com/) | Live resource (no fixed release) | Third-party capability assessment (community-maintained) | EDR Telemetry Project maintainers and contributors | Feature-level comparison of endpoint telemetry capabilities across EDR products and endpoint agents; website and [source repository](https://github.com/tsale/EDR-Telemetry). External link only; source license [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/). | Assess potential evidence availability and collection bias. Product capability is not proof of enabled collection, retention, successful ingestion, detection, prevention, or actor attribution. Verify version, configuration, platform and actual sensor health locally; pending responses are unknown, not confirmed absence. |

This is a capability reference, not an event dataset. See [evidence observability assessment](../Frameworks/Source-and-Evidence-Evaluation.md#telemetry-coverage-and-evidence-observability) for the proposed analytical method.

## Actor-inspired emulation datasets

| Source | Publication year | Data origin | Credit | Coverage and access | Research use and limitations |
| --- | --- | --- | --- | --- | --- |
| [APT Simulation Datasets](https://github.com/skrghosh/apt-dataset) | Unverified | Controlled / Emulated (actor-inspired scenarios) | Sutanu Kumar Ghosh and project collaborators | Controlled Windows 10 simulations using CALDERA and adversary-emulation guidance, including FIN6, APT29, menuPass, OilRig, and Wizard Spider scenarios; additional malware scenarios and ground-truth documentation are provided | Supports reconstruction and matching observed activity to an emulated behavior profile. A scenario name is an emulation target, not evidence that the real group generated the logs. Hold out complete scenarios or independent runs and avoid learning environment artifacts. |

## Network intrusion detection datasets

| Source | Publication year | Data origin | Publisher or maintainer | Coverage and unit | Access | Research use and limitations |
| --- | --- | --- | --- | --- | --- | --- |
| [BCCC-DLLayer-IDS-2025](https://www.yorku.ca/research/bccc/ucs-technical/cybersecurity-datasets-cds/data-link-layer-intrusion-detection-dataset-bccc-dllayer-ids-2025/) | 2025 (publisher dataset designation) | Controlled / Emulated (physical testbed) | Behaviour-Centric Cybersecurity Center (BCCC), York University | Over 4.6 million labeled Layer-2 flows; 503.4 GB of raw Ethernet PCAP across 17 recording days; 352 features in 14 categories extracted using DLLFlowLyzer. Physical enterprise-style testbed with Cisco switches; benign traffic and 10 attack classes spanning ARP, DHCP, VLAN, CDP, STP, impersonation, switch spoofing, and CAM flooding. | Available by request through the dataset page; license and actual download access should be confirmed with the publisher. | Supports protocol-aware intrusion detection, temporal behavior analysis, explainable AI, and network-level evidence extraction. Hold out recording days or independent attack runs and check for MAC-address, topology, and scenario leakage. Attack-class labels are not real-world actor attribution labels. |
| [MTA-KDD'19](https://github.com/IvanLetteri/MTA-KDD-19) | 2020 (paper; data through 2019) | Derived / Controlled (captured malware traffic and benign source traces) | Ivan Letteri and research collaborators | Public CSV files containing legitimate and malware traffic features | Public repository; verify dataset-specific reuse terms | Malware traffic classification; not malware binaries or actor ground truth. |
| [CIC-IDS2017](https://www.unb.ca/cic/datasets/ids-2017.html) | 2017 (dataset designation) | Controlled / Emulated (generated traffic and executed attacks) | Canadian Institute for Cybersecurity, University of New Brunswick | Labeled benign and attack flows, PCAP and CSV | Public research download via form; citation required | Intrusion detection and flow analysis; split by recording day or scenario and check leakage. |
| [UNSW-NB15](https://research.unsw.edu.au/projects/unsw-nb15-dataset) | 2015 (dataset designation) | Controlled / Emulated (testbed normal and synthetic attack traffic) | UNSW Canberra at ADFA | 2,540,044 network records, nine attack categories; PCAP and extracted features | Publisher provides research downloads; consult terms and cite original work | Network attack classification; synthetic attack labels do not establish actor identity. |
| [NSL-KDD](https://www.unb.ca/cic/datasets/nsl.html) | 2009 (associated paper) | Derived (controlled KDD Cup 1999 data) | Canadian Institute for Cybersecurity; NSL-KDD research team | 125,973 standard training records and 22,544 standard test records; derived from KDD Cup 1999 | Public research download links; consult source terms | Historical intrusion classification benchmark; not representative of modern traffic and not independent of KDD Cup 1999. |
| [ISCX IDS 2012](https://www.unb.ca/cic/datasets/ids.html) | 2012 (dataset designation) | Controlled / Emulated (testbed traffic) | University of New Brunswick, ISCX | Labeled testbed network traffic, including benign and attack activity | Publisher research dataset page; follow access instructions | Historical flow and intrusion detection benchmark. Hold out scenarios or recording periods. |
| [KDD Cup 1999](https://kdd.ics.uci.edu/databases/kddcup99/kddcup99.html) | 1999 (competition release) | Derived (controlled DARPA traffic) | KDD Cup organizers; UCI archive | Historical connection records derived from DARPA intrusion evaluation data | Public archive | Historical baseline only; duplicates, outdated traffic and shared ancestry with NSL-KDD constrain evaluation. |

Suggested catalog citation: Behaviour-Centric Cybersecurity Center. (2025). *Data link layer intrusion detection dataset (BCCC-DLLayer-IDS-2025)* [Data set]. York University. https://www.yorku.ca/research/bccc/ucs-technical/cybersecurity-datasets-cds/data-link-layer-intrusion-detection-dataset-bccc-dllayer-ids-2025/

Associated paper (as listed by the publisher): Ahmadnejad Roudsari, A., & Lashkari, A. H. (2026). DLLFlowLyzer: Late-fusion deep learning for data link layer intrusion detection using CNN-LSTM-attention hybrid architecture (CLAH-IDS). *13th International Conference on Information Systems Security and Privacy (ICISSP).* Publication metadata and DOI have not been independently verified.

## IoT intrusion detection datasets

| Source | Publication year | Data origin | Publisher or maintainer | Coverage and unit | Access | Research use and limitations |
| --- | --- | --- | --- | --- | --- | --- |
| [BCCC-IoT-APT-ZWave-2026](https://www.yorku.ca/research/bccc/ucs-technical/cybersecurity-datasets-cds/multi-source-iot-apt-detection-dataset-bccc-iot-apt-zwave-2026/) | 2026 (publisher dataset designation) | Controlled / Emulated (smart-home testbed) | Behaviour-Centric Cybersecurity Center (BCCC), York University | 11 labeled, multi-stage APT scenarios in a Z-Wave smart-home testbed (April-May 2025). Five data sources: IP network traffic, Z-Wave communications, MQTT traffic, device telemetry, and application/service logs. | Available by request through the dataset page. | Evaluate multi-source intrusion detection and attack-stage analysis. Hold out entire episodes to reduce leakage across data sources. The testbed labels describe simulated activity and provide no ground truth for real-world actor attribution. |
| [ToN_IoT](https://research.unsw.edu.au/projects/toniot-datasets) | 2020 (associated dataset papers; release year unverified) | Controlled / Emulated (IoT/IIoT testbed) | UNSW Canberra at ADFA | IoT/IIoT sensor telemetry, network flows and Windows/Linux telemetry | Free academic research use with required citations; commercial use requires permission | Multi-source detection and investigation; preserve scenario boundaries and avoid interpreting simulated labels as real actor identity. |

Suggested citation: Behaviour-Centric Cybersecurity Center. (2026). *Multi-source IoT APT detection dataset (BCCC-IoT-APT-ZWave-2026)* [Data set]. York University. https://www.yorku.ca/research/bccc/ucs-technical/cybersecurity-datasets-cds/multi-source-iot-apt-detection-dataset-bccc-iot-apt-zwave-2026/

## Static malware research datasets

| Source | Publication year | Data origin | Credit | Coverage and access | Research use and limitations |
| --- | --- | --- | --- | --- | --- |
| [EMBER 2018](https://github.com/elastic/ember) | 2018 (version designation; exact release date unverified) | Derived (real-world PE files) | Hyrum S. Anderson and Phil Roth. Hosted by Elastic | Version 2 static features extracted from 1 million Windows PE files scanned in or before 2018. Downloadable feature archive | Historical baseline for static malware detection. The feature archive supports feature-based experiments. Evaluating YARA rules directly requires separately obtained samples. |
| [EMBER2024](https://github.com/FutureComputing4AI/EMBER2024) | 2025 (associated paper and dataset release) | Derived (real-world files and labels) | Robert J. Joyce, Gideon Miller, Phil Roth, Richard Zak, Elliott Zaresky-Williams, Hyrum Anderson, Edward Raff, and James Holt | Downloadable features and labels for approximately 3.2 million benign and malicious files across Win32, Win64, .NET, APK, ELF, and PDF | Supports detection, family classification, and behavior prediction. Restrict to Windows PE for PE-only comparisons and align feature definitions across releases. |
| [MOTIF](https://github.com/boozallen/MOTIF) | 2022 (associated paper) | Real-world (disarmed samples and derived features) | Robert J. Joyce and coauthors. Hosted by Booz Allen Hamilton | 3,095 disarmed Windows PE malware samples from 454 families. Downloadable samples, JSONL metadata, EMBER v2 features, and family aliases | Supports family classification and alias analysis using labels curated from threat intelligence. Account for modified PE header fields when extracting features from the disarmed samples. |
| [WinMalware2025](https://github.com/acsr-du/WinMalware2025) | 2025 (dataset designation; publication year unverified) | Real-world (collected malware; curated labels) | ACSR contributors, University of Delhi | The [dataset paper](https://ieeexplore.ieee.org/abstract/document/11290447) reports 401,508 Windows malware samples across 160 families and 16 categories. The repository lists dataset and metadata directories and the CyberClassify curation tool | Supports large-scale family classification research. Verify binary availability and review the automated curation and labeling workflow before selecting a reproducible subset. |
| [RawMal-TF](https://github.com/CS-and-AI/RawMal-TF) | 2025 (preprint) | Real-world (collected binaries and derived features) | David Bálik, Martin Jureček, and Mark Stamp | Windows PE binaries grouped by type and family, plus precomputed features. The [dataset paper](https://arxiv.org/abs/2506.23909) reports 17 families and 14 types. The project links to an external download | Supports static feature extraction and YARA evaluation. Family labels were parsed from filenames. Check hash overlap with VirusShare and MalwareBazaar, both used as source collections. |
| [MalwareBazaar](https://bazaar.abuse.ch/) | 2020 (project launch) | Real-world (submitted malware samples) | abuse.ch and Spamhaus | Continuously updated malware samples and metadata. The [Community API](https://bazaar.abuse.ch/api/) requires an authentication key and supports queries by hash, signature, tag, and file type | Build a dated Windows PE sample set for temporal evaluation. Corroborate family labels and check hash overlap with other collections. |
| [SOREL-20M](https://github.com/sophos/SOREL-20M) | 2020 (associated paper) | Real-world (disarmed samples and derived features) | Sophos AI and ReversingLabs | Approximately 20 million benign and malicious Windows PE records with EMBER v2 features, labels, and metadata. Downloadable data include disarmed malware binaries | Large-scale static detection and false-positive evaluation. Account for modified PE header fields when extracting features from disarmed binaries. |
| [BODMAS](https://whyisyoung.github.io/BODMAS/) | 2021 (associated paper) | Real-world (collected PE files and derived features) | Limin Yang and the BODMAS project collaborators | 57,293 malicious and 77,142 benign PE samples, with 581 malware families and first-seen metadata. Features and metadata are downloadable. Access to malware binaries is by request | Family classification and temporal evaluation. Use first-seen dates to build chronological splits. |
| [MalDICT](https://github.com/rjjoyce/MalDICT) | Unverified | Derived (real-world malware and capability tags) | Robert J. Joyce and the MalDICT paper coauthors | Malware datasets with behavior, platform, vulnerability exploitation, and packer tags. The project provides static features and disarmed PE downloads | Test whether static features reflect shared capabilities or packers. Check for hash overlap with VirusShare, which supplies the source samples. |
| [Microsoft BIG 2015](https://www.kaggle.com/competitions/malware-classification/data) | 2015 (competition release) | Derived (real-world malware byte dumps and assembly) | Microsoft, hosted by Kaggle | Nine malware families. Competition data include hexadecimal byte dumps with PE headers removed and assembly listings | Historical baseline for family classification using bytes or opcodes. Full PE header analysis and structure-dependent YARA evaluation require other samples. |

Maliciousness, malware family, and threat actor identity are separate labels. Use independent campaign evidence when evaluating actor attribution.

## Mobile malware research datasets

| Source | Publication year | Data origin | Credit | Coverage and access | Research use and limitations |
| --- | --- | --- | --- | --- | --- |
| [CICMalDroid2020](https://www.unb.ca/cic/datasets/maldroid-2020.html) | 2020 (associated dataset paper) | Real-world-derived (APK samples and sandbox-extracted features) | Canadian Institute for Cybersecurity, University of New Brunswick; Mahdavifar et al. | 17,341 collected Android APKs; 11,598 samples in final feature tables; static and dynamic features and network traces. Public research access via download form; citation required | Android malware category classification and robustness evaluation. Categories are not actor labels. The original release is distinct from any augmented or multimodal derivative; exact derivative access is not verified. |

## Insider threat and user behavior datasets

| Source | Publication year | Data origin | Credit | Coverage and access | Research use and limitations |
| --- | --- | --- | --- | --- | --- |
| [CERT Insider Threat Test Dataset](https://doi.org/10.1184/R1/12841247.v1) | Unverified (r4.2; archive version may differ) | Synthetic (simulated users and insider scenarios) | Carnegie Mellon University, Software Engineering Institute and CERT | Synthetic organizational user activity across releases, including r4.2; logon, email, file, web and device events. Public dataset record; consult release-specific terms | UEBA, insider threat detection and identity-risk assessment. Hold out users or scenarios where appropriate; synthetic personas and scenario labels do not identify real threat actors. |

## Synthetic media and deepfake datasets

| Source | Publication year | Data origin | Credit | Coverage and access | Research use and limitations |
| --- | --- | --- | --- | --- | --- |
| [FaceForensics++](https://github.com/ondyari/FaceForensics) | 2019 (associated paper) | Hybrid (real source videos and manipulated videos) | Andreas Rössler and coauthors | Original and manipulated facial videos; public documentation and code; dataset access requires application and acceptance of terms | Evaluate visual forgery detection; split by source video or identity. Manipulation labels are not operator, author or influence-operation attribution labels. |
| [Celeb-DF](https://github.com/yuezunli/celeb-deepfakeforensics) | 2020 (associated paper) | Hybrid (real source videos and generated deepfakes) | Yuezun Li and coauthors | Real and synthetic celebrity face videos; public documentation; follow dataset access instructions and terms | Evaluate deepfake detection and cross-dataset generalization. Preserve identity/video separation and do not infer campaign or actor identity from synthetic-media labels. |

## Binary code similarity and authorship datasets

| Source | Publication year | Data origin | Credit | Coverage and access | Research use and limitations |
| --- | --- | --- | --- | --- | --- |
| [BinKit](https://github.com/SoftSec-KAIST/BinKit) | 2021 (initial publication; version 2 release date unverified) | Controlled (compiled open-source programs) | SoftSec, KAIST and BinKit contributors | Cross-architecture, compiler and optimization benchmark; repository links to artifacts. Verify release-specific access and file formats. | Quantify compiler and optimization confounding. Source or function identity is not threat actor identity; do not assume Windows PE coverage. |
| [Assemblage](https://github.com/Assemblage-Dataset/Assemblage) | 2024 (associated paper) | Controlled (compiled open-source projects) | Assemblage project contributors | Compiled programs with build and source/function metadata. Repository provides project documentation and access instructions; confirm exact subset and release. | Evaluate source lineage, compiler effects and similarity across builds. Split by project and source lineage; verify Windows PE subset. |
| [Cisco Talos Binary Function Similarity](https://github.com/Cisco-Talos/binary_function_similarity) | 2022 (associated USENIX Security paper) | Controlled (compiled software and function representations) | Cisco Talos and research contributors | Benchmark artifacts and code for evaluating binary function similarity. Consult release documentation and terms. | Compare function matching across builds. Shared library functions are not independent evidence of common authorship or actor association. |
| [CEBin](https://github.com/Hustcw/CEBin) | 2024 (associated paper); 2025 (reported data release, exact date unverified) | Controlled / Derived (compiled software and extracted functions) | CEBin research team | Binary code similarity research framework with linked data and evaluation artifacts. Confirm current availability and source corpus. | Evaluate code reuse and similarity; control for shared libraries and overlapping training corpora. Verify PE coverage before selecting a PE-only subset. |

## Malware family evolution and concept drift datasets

| Source | Publication year | Data origin | Credit | Coverage and access | Research use and limitations |
| --- | --- | --- | --- | --- | --- |
| [BenchMFC](https://github.com/crowdma/benchmfc) | 2024 (associated paper) | Derived (real-world malware and controlled evaluation splits) | BenchMFC research team | Reported approximately 223,000 samples across 526 families; metadata, static features and benchmark splits are described by the project. Verify downloadable artifacts and terms. | Evaluate temporal drift and family classification. Preserve time order; family labels are not actor labels. [Associated paper](https://doi.org/10.1016/j.cose.2024.103706). |
| [LLM-MFC](https://github.com/CyberSaR-KAUST/LLM-MFC-A-Large-Language-Model-Based-Malware-Family-Classification-Dataset) | Unverified | Derived (existing binary corpora and analysis representations) | CyberSaR, KAUST and research contributors | Malware family classification dataset with binary-analysis representations; consult repository documentation for source datasets, labels, access and terms. | Evaluate LLM-assisted static analysis and family classification. Check overlap with upstream corpora and avoid treating generated or extracted representations as independent samples. |

## Dynamic malware analysis datasets

| Source | Publication year | Data origin | Credit | Coverage and access | Research use and limitations |
| --- | --- | --- | --- | --- | --- |
| [API Traces for Malware Detection](https://zenodo.org/records/11079764) | 2024 (Zenodo record) | Real-world / Controlled (collected malware executed under instrumentation) | University of Passau and G DATA research collaborators | Reported approximately 330,000 execution traces with API calls and associated metadata; consult Zenodo record for files, sizes, license and version. | Evaluate dynamic behavior and compare static versus dynamic evidence. Sandbox observations depend on execution environment; family labels do not identify actors. Outside a static-only PE experiment unless used as a separate comparison. |

## Corrected datasets and research tooling

| Resource | Publication year | Data origin | Credit | Type and access | Research use and limitations |
| --- | --- | --- | --- | --- | --- |
| [A New Hope for DARPA OpTC](https://correctedoptc.inria.fr/) | 2025 (project citation) | Derived (controlled OpTC data) | F. Majorczyk, B. Pilastre, and F. Dijoud; PIRAT team | Corrected OpTC data and host/network labeling, with links to data and correction scripts | Addresses identifier inconsistencies and labeling limitations reported by the authors. Record the correction release and labeling procedure. This is derived from OpTC and must not be used as an independent external test corpus against the original. |
| [PIDSMaker](https://github.com/ubc-provenance/PIDSMaker) | Unverified | Derived (controlled provenance corpora); tooling | Tristan Bilot, Baoxiang Jiang, Thomas Pasquier, and collaborators | Research framework and preprocessed datasets, including DARPA TC, OpTC, ATLASv2, and CARBANAKv2 | Supports consistent experimental pipelines and baseline comparisons. Record code commit, source dataset, preprocessing, retained fields, and splits. Preprocessed subsets are not new independent observations. |
| [Cybersecurity Dataset Observatory](https://traffic-arclab.github.io/observatory/) | 2026 (associated preprint) | Curated secondary index and research infrastructure | Francesco Cerasuolo, Gabriele Mangiacapre, and Antonio Pescapè; Traffic Research Group, University of Napoli Federico II | Open catalog of network-traffic datasets for AI in cybersecurity, including dataset descriptions, access links, and introducing papers; the associated [paper](https://arxiv.org/abs/2611.20812) describes the observatory | Use it to discover candidate network-traffic sources and follow each record to its original publisher. The observatory is an index, not a dataset or an actor-attribution benchmark; verify source metadata, labels, access, and terms at the original source. |

## Research resources requiring access verification

| Resource | Publication year | Data origin | Published description | Access finding and research implication |
| --- | --- | --- | --- | --- |
| [APT-ClaritySet paper](https://arxiv.org/abs/2512.15039) and [project repository](https://github.com/APT-ClaritySet/Dataset) | 2025 (preprint; dataset release unverified) | Reported real-world-derived; access unverified | The paper reports 34,363 samples across 305 groups before deduplication, 25,923 samples across 303 groups after deduplication, and a function-reuse resource | On November 24, 2026, the GitHub repository returned an empty-repository response. The paper's description is not confirmation of accessible data. Treat it as a candidate requiring author contact or a verified alternative release before planning an experiment. |
| [From Investigation Failures to Reliable SOC Agents: Understanding and Improving LLM-Based Alert Triage](https://arxiv.org/abs/2610.10608) | 2026 (preprint; dataset release unverified) | Unknown (underlying dataset not verified) | Research paper on investigation failures and LLM-based SOC alert triage | Candidate reference for evaluating investigation reliability and triage failures. Verify dataset availability, licensing, labels, and evaluation protocol before experimental use. Not an actor-attribution benchmark. |
| [Randomized Controlled Trials for Phishing Triage Agent](https://arxiv.org/abs/2511.13860) | 2025 (preprint; dataset release unverified) | Unknown (underlying dataset not verified) | Research paper on randomized controlled trials for a phishing triage agent | Candidate reference for controlled evaluation of phishing triage. Verify underlying data access, licensing, and trial design before reuse. Not an actor-attribution benchmark. |
| APTClass - [related authorship survey](https://doi.org/10.1145/3653973) | 2024 (associated survey; dataset release unverified) | Reported real-world-derived (malware metadata and CTI labels) | Candidate actor-labeled malware metadata resource; versions and coverage may differ. | Exact primary dataset location, version, hash-to-actor mapping and reuse terms require verification. Do not treat the linked survey as a dataset download. |
| [APTracker](https://doi.org/10.1109/ACCESS.2024.3473021) | 2024 (associated paper; data release unverified) | Reported real-world (collected malware and curated attribution labels) | Paper reports 64,440 samples associated with 22 APT groups and at least 40 malware families. | Primary download, licensing, PE subset and family-to-actor mapping not independently verified. Candidate for shared-family and temporal attribution evaluation. |


## Selecting data for an attribution study

The following are research-design recommendations, not publisher guarantees.

| Study objective | Suggested starting resources | Required control |
| --- | --- | --- |
| Static Windows PE evidence and reported group association | APTMalware; ADAPT if access is obtained; Cyber Science Lab APT data after checking available views | Validate PE files, document label sources, and separate group association from family recognition and authorship. |
| Campaign or actor hypothesis assessment from CTI | APTnotes, ATT&CK, MISP Galaxy, and CTIBench CTI-TAA | Separate retrieval evidence from answer labels; apply a time cutoff and prevent actor names or benchmark answers leaking into inputs. |
| Attack-chain reconstruction from telemetry | ATLAS, DARPA TC, or a defined OpTC subset | Score recovered entities, steps, and relationships against the scenario evidence; do not report reconstruction accuracy as actor-attribution accuracy. |
| SOC agent investigation | OTRF, BOTS v3, or LANL | Specify available tools, query budget, evidence required, and a held-out investigation set. |
| SIEM event classification and log-text robustness | [SIEVE](https://www.cybersuite.it/en/sieve-cybersecurity-log-dataset-collection-forsiem-event-classification/) after obtaining access | Keep `category` labels out of model inputs; check shared source patterns across splits and report perturbation levels. Separate classification accuracy from any independently annotated evidence-retention measure; do not treat event classification as actor attribution. |
| Layer-2 intrusion detection and behavioral evidence extraction | [BCCC-DLLayer-IDS-2025](https://www.yorku.ca/research/bccc/ucs-technical/cybersecurity-datasets-cds/data-link-layer-intrusion-detection-dataset-bccc-dllayer-ids-2025/) after obtaining access | Hold out recording days or independent runs, audit MAC-address and topology leakage, and evaluate per-class performance. Do not interpret attack-type classification as actor attribution. |
| Controlled matching to actor-inspired behavior | APT Simulation Datasets | Evaluate scenario or behavior-profile identification and state the simulation boundary explicitly. |
| Open-set attribution with abstention | Actor-labeled samples plus held-out groups and appropriately sourced unrelated malware | Keep entire unknown groups out of training and validation; report false attribution, coverage, and calibration alongside classification metrics. |

## Experimental validity and reproducibility

- Preserve source-native labels, normalized labels, supporting report IDs, dates, uncertainty, and conflicts. Do not silently collapse partially overlapping actor names.
- Deduplicate by cryptographic hash and inspect near-duplicates, shared code, family overlap, and common source collections before splitting data.
- Separate training, validation, and testing by the unit the claim concerns. Use time-, campaign-, or family-separated tests where feasible; disclose missing timestamps and limits of the split.
- Keep report titles, actor-named paths, labels, and answer-bearing metadata out of model inputs unless the task explicitly evaluates retrieval of known attribution. For LLMs, discuss possible prior exposure to public reports and benchmarks.
- Compare actor classification against a family-recognition baseline to test whether the system mainly learns malware lineage. A shared tool or packer alone is not sufficient attribution evidence.
- Report class imbalance, per-group results, unknown-group behavior, false-attribution rates, and uncertainty. Define abstention thresholds on validation data rather than tuning them on the test set.
- Freeze data manifests, file hashes, preprocessing code, model versions, prompts, split membership, and random seeds. Corrected or repackaged copies must retain links to their original data.
- This catalog links to external resources and does not redistribute sample binaries. Each source retains its own terms and access requirements.

## References for added resources

Related ACIG studies: [Ransomware targeting and state association](https://doi.org/10.60097/ACIG/219041); [continuous identity risk assessment](https://doi.org/10.60097/ACIG/221412); [image-based deepfake detection](https://doi.org/10.60097/ACIG/221087); [intrusion detection using sparse autoencoders](https://doi.org/10.60097/ACIG/213872); [ensemble threat detection](https://doi.org/10.60097/ACIG/210525). These papers describe research uses, not blanket permissions to redistribute datasets. The two synthetic-media datasets have access conditions and are not unrestricted open downloads. Historical IDS sources are included for benchmarking, not as independent modern corpora.

Use the exact release citation supplied by a dataset's maintainers when conducting a study. The following references identify the catalog sources; repository titles use sentence case.

Alsaheel, A., Nan, Y., Ma, S., Yu, L., Walkup, G., Celik, Z. B., Zhang, X., & Xu, D. (2021). ATLAS: A sequence-based learning approach for attack investigation. In *30th USENIX Security Symposium (USENIX Security 21)* (pp. 3005-3022). USENIX Association. https://github.com/purseclab/ATLAS

APTnotes contributors. (n.d.). *APTnotes* [Report collection]. GitHub. Retrieved November 24, 2026, from https://github.com/aptnotes/data

Cyber Research contributors. (n.d.). *APT malware dataset* [Data set]. GitHub. https://github.com/cyber-research/APTMalware

Defense Advanced Research Projects Agency. (2020). *Transparent computing engagement 5 data release* [Data set documentation]. GitHub. https://github.com/darpa-i2o/Transparent-Computing

Five Directions. (n.d.). *Operationally transparent cyber (OpTC) data release* [Data set documentation]. GitHub. https://github.com/FiveDirections/OpTC-data

Ghosh, S. K., & contributors. (n.d.). *APT datasets* [Data set]. GitHub. https://github.com/skrghosh/apt-dataset

Kent, A. D. (2015). *Comprehensive, multi-source cybersecurity events* [Data set]. Los Alamos National Laboratory. https://doi.org/10.17021/1179829

Laurenza, G., & Lazzeretti, R. (2019). dAPTaset: A comprehensive mapping of APT-related data. In *Computer security* (pp. 217-225). Springer. https://github.com/GiuseppeLaurenza/dAPTaset

MISP Project. (n.d.). *MISP galaxy* [Knowledge base]. GitHub. Retrieved November 24, 2026, from https://github.com/MISP/misp-galaxy

MITRE. (n.d.). *Groups*. MITRE ATT&CK. Retrieved November 24, 2026, from https://attack.mitre.org/groups/

Open Threat Research Forge. (n.d.). *Security datasets* [Data set collection]. GitHub. https://github.com/OTRF/Security-Datasets

Cerasuolo, F., Mangiacapre, G., & Pescapè, A. (2026). *The cybersecurity dataset observatory: Which data for AI in cybersecurity?* [Preprint]. arXiv. https://arxiv.org/abs/2611.20812

PIRAT team. (2025). *A new hope for DARPA OpTC: Correction and labeling of the dataset DARPA OpTC* [Project website]. https://correctedoptc.inria.fr/

SecPriv. (n.d.). *ADAPT: Automating APT campaign and group attribution* [Software and data documentation]. GitHub. https://github.com/SecPriv/adapt

Splunk. (2018). *Boss of the SOC (BOTS) dataset version 3* [Data set]. GitHub. https://github.com/splunk/botsv3

StreamSpot contributors. (n.d.). *StreamSpot data* [Data set]. GitHub. https://github.com/sbustreamspot/sbustreamspot-data

UBC Provenance. (n.d.). *PIDSMaker* [Software and data documentation]. GitHub. https://github.com/ubc-provenance/PIDSMaker

Yin, Z., Yan, H., Lu, H., Xiong, J., Li, X., Mei, R., & Zang, T. (2025). *APT-ClaritySet: A large-scale, high-fidelity labeled dataset for APT malware with alias normalization and graph-based deduplication* [Preprint]. arXiv. https://doi.org/10.48550/arXiv.2512.15039

### SIEVE dataset citation

Use the following BibTeX entry when citing the SIEVE dataset paper:

```bibtex
@article{artioli2025sieve,
  title={SIEVE: Generating a cybersecurity log dataset collection for SIEM event classification},
  author={Artioli, Pierpaolo and Dentamaro, Vincenzo and Galantucci, Stefano and Magr{\`\i}, Alessio and Pellegrini, Gianluca and Semeraro, Gianfranco},
  journal={Computer Networks},
  pages={111330},
  year={2025},
  publisher={Elsevier}
}
```

## Research notes

- Record the dataset version, retrieval date, terms of use, original record ID, and underlying source. Use the publisher's recommended citation where provided.
- Code the attribution basis separately from analyst confidence. Distinguish claims of responsibility, vendor assessments, official attribution, and researcher coding. Check whether multiple reports rely on the same underlying evidence.
- For service resilience research, code disruption onset, minimum service restoration, full recovery, and the next attack wave separately. Mark missing timestamps as unknown.

See [Source and Evidence Evaluation](../Frameworks/Source-and-Evidence-Evaluation.md) and [Static PE Evidence and Attribution Comparison](../Frameworks/Static-PE-Evidence-and-Attribution-Comparison.md).
