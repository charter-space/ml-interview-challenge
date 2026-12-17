# Senior ML engineer take-home: mission knowledge graph

DRAFT · Dec 17, 2026 · @Yukun

## Overview

Build a bi-temporal graph based retrieval-augmented generation (RAG) tool.

The graph should hold information about:

- about the satellite’s systems graph
- the requirements for each system&#32;
- the properties of each system
- a small set of underwriter data points (details below).&#32;

Every fact in the graph cites the source page(s) and chunk(s) it came from.

## Context

Space insurance underwriters price the risk of a mission from its engineering evidence. The evidence is spread across hundreds of pages of review documents, spreadsheets and reports. An underwriter needs answers to a few questions:

- What are the systems, and how do they connect?
- Which requirements apply to each system, and which ones have been verified?
- Do the mass and power budgets close, and with what margin?
- Which systems are single points of failure?

Your pipeline turns the documents into a graph that answers these questions with citations. A human reviewer must be able ask questions, to click any answer and obtain the full provenance chain

## Dataset

Use the public AcubeSAT corpus. AcubeSAT is a 3U CubeSat from the SpaceDot team at Aristotle University of Thessaloniki. The corpus has about 1,100 PDF pages, plus spreadsheets and Markdown.&#32;

| Source | Format | What it gives you |
| --- | --- | --- |
| `critical-design-review/DDJF/DDJF_*.pdf` | PDF, 11 files, \~670 pages | Design justification per subsystem: AOCS, OBDH, OBSW, TTC, MCH, PL, SYS, thermal, EMC, GS, link budget |
| `systems-engineering/ts-vcd/ASAT_TS-VCD_*.xlsx` | Excel, 3 versions (v0.1, v1.0, v1.1) | \~300 requirements with ID, text, owner, parent, children and verification method |
| `critical-design-review/SWRS file/SWRS.pdf` | PDF | Software requirements |
| `systems-engineering/physical-architecture/Mass_Budget.md` | Markdown tables | Mass per component, mass margin, source of each value |
| `electrical-power-supply/power-budget/Power_Budget_v3.xlsx` | Excel | Power per mode, energy budget, EPS efficiency |
| `critical-design-review/FMEA file/FMEA.pdf`, `systems-engineering/fmea/*.xlsx` | PDF, Excel | Failure modes per subsystem |
| `critical-design-review/MAIVP file/MAIVP.pdf` | PDF | Assembly, integration and verification plan |
| `critical-design-review/SDMR/*.pdf` | PDF | Space debris mitigation and re-entry |
| `critical-design-review/Mission Analysis Reports/*.pdf` | PDF | Radiation and orbit analysis |

We send you a zip of the corpus with this brief. References to the original gitlab repositories are present in selected readme files. If you enhance the corpora with additional information from other sources online, please make explicit mention of it.

Please do not hardcode / tune the pipeline for AcubeSAT file names or ID formats.

## Tasks

Build the pipeline with retrieval and prompting only. Do not fine-tune or train models. You choose the models, chunking, embeddings, retrieval method and graph store.

#### Ingest

Parse the PDFs, spreadsheets and Markdown into chunks. Keep the source file, page and table location for each chunk.

#### Build the system graph

Find the systems, subsystems and components, connect them using the following convention:

&#91;image\]

in case you’re wondering, there are edge cases involving systems where the physical parent (`contains`) is not the functional parent (`owned_by`), and is mounted elsewhere (`mounted_on`).&#32;&#32;

Also, functional in this sense means for the function of mission planning / system engineering e.g. ADCS is a functional grouping of subsystems / components so that the requirements / tests / and properties are sensibly grouped and easy to reason about. The subsystems and components themselves do not necessarily all sit together.

#### Extract requirements

For each requirement, record it’s verification method and status if possible. Do capture the relationship between:

- parent and child requirements
- systems that the requirements constrain

#### Extract properties

Extract typed properties for each system: mass, power per mode, voltage, temperature range, data rate, heritage or TRL. Store the value, the unit and the margin. Relevant relationships include:

- system that the properties describe
- tests that the properties are involved in
- requirements that constrains the properties

#### Extract tests

Extract the tests from the corpora, include test runs, also link to:

- relevant requirements that the tests verify using `verifed_by`&#32;&#32;
- relevant properties that the tests involve using `involved_in`

#### Answer questions

We include a set list of questions the RAG should attempt answering. If the rag cannot find information, it should say so.&#32;

Your query interface must answer questions about the past, for example:

- “What was the power margin at PDR, and what changed it by CDR?”
- “Which requirements changed after the thermal vacuum test failure?”

For the sake of efficiency, also pls dig up some questions that are worth asking (based on what exists in the corpora that changes over time)

See appendix for questions.&#32;

## Graph schema

Use at least these node and edge types. You may add more. Explain each addition in the README.

*Diagram: Every fact hangs off a system and cites a source page (minimum graph schema · 5 node types, 7 edge types)*

The System node is the hub. Requirements, properties and data points all resolve to a system, and every element cites a source page.

## Underwriter data points

Compute these eight data points from the graph. Each one is a value plus the list of graph nodes and source pages it came from. If the corpus cannot support a data point, return “not determinable” and say what is missing. Do not return 0 in place of a missing value.

| # | Data point | Definition | Output |
| --- | --- | --- | --- |
| 1 | Mass margin | Allowed launch mass minus total mass with margins, divided by allowed launch mass | % and kg, with the mass allowance source |
| 2 | Power margin | Orbit-average generated power minus orbit-average consumed power, per operating mode | W and %, per mode |
| 3 | Property within margin rate | Share of properties that have a limit and whose value is inside that limit | Fraction, plus the list of properties that fail |
| 4 | Requirement verification rate | Share of requirements with a verification method and a closed or passed status | Fraction, per subsystem |
| 5 | Requirement trace coverage | Share of requirements linked to at least one system and to a parent requirement (top-level mission requirements need no parent) | Fraction, plus orphan requirements |
| 6 | Test pass rate | Share of planned tests that are complete and passed | Fraction, or “not determinable” |
| 7 | Single points of failure | Systems with no redundancy whose failure ends the mission. Use the graph structure and the FMEA. | List, with the reason for each |
| 8 | Debris compliance | Predicted orbital lifetime against the 25-year guideline | Years, and pass or fail |

We expect some of these to be “not determinable” for AcubeSAT.&#32;

## Deliverables

Single git repo, including:

1. code (obvious)
2. Sane, easily understood UI (no one likes staring at walls of text)
   1. graph view
      1. systems graph subview
   2. underwriter data points
3. eval related stuff
   1. datasets
   2. eval runs
   3. prompts / pipelines
4. **README.**&#32;
   1. Two pages or less
   2. Cover:
      1. &#32;architecture
      2. key decisions
      3. &#32;reasons for either
      4. the known failures / struggles

## Stretch 1: synthetic GEO mission

Objective: Generate a realistic synthetic corpus for a large geostationary (GEO) spacecraft, then run your pipeline on it.&#32;

- The corpus mission must contain lifecycle stages that show mission design evolution over time\
&#91;image\]
- The mission is assumed to be run by a team of cracked space engineers e.g.:
  - no bad design choices
  - tests never fail
  - requirements never fail validation and verification (they can still add new requirements as the mission progresses&#32;
- Base the design on a well-known NASA GEO mission, such as the GOES-R series or TDRS, use public facts about that class of spacecraft if possible, cook up the rest if necessary&#32;

The synthetic corpus must contain:

| Artifact | Minimum content |
| --- | --- |
| Systems | systems graph at least 3 levels deep (functional hierarchy wise) with at least 1 redundant pair and at least 1 single point of failure |
| Requirements | At least 60, in 3 levels (mission, system, subsystem), with parent links and verification methods |
| Tests | Test list with ID, linked requirements, status and result |
| Test procedures | At least 3 full procedures: setup, steps, pass criteria |
| Budgets | Mass, power and link budgets with margins |
| Lifecycle documents | One document set per NASA lifecycle review you choose, for example SRR, PDR, CDR and TRR |

## Stretch 2: development history from LLIS

Extend the Stretch 1 corpus into a dated development history. The history must include failures and how the team fixed them. Base each failure on a real lesson from the [NASA Lessons Learned Information System (LLIS)](https://llis.nasa.gov/), and cite the lesson ID.

The history must show:

| Change over time | Minimum content |
| --- | --- |
| Requirement evolution | At least 10 requirements that change across reviews: added, reworded, tightened, relaxed or deleted. Each change has a date and a reason. |
| Test results and test changes | At least 3 tests that fail, then change (new procedure, new limit or new setup) and pass on a later run. At least 2 of these trace to an LLIS lesson. |
| Budget change | Mass and power budgets at each review, with margin erosion and at least 1 recovery action |
| Lifecycle document corrections | At least 3 errors or revisions to earlier documents. Each has a change record that names the error and the fix. |

## Rules

- the ingestion pipeline, RAG, and synthetic data generator must not be hard-coded in any way.&#32;

Other than that, go crazy.

## Appendix: RAG question bank for AcubeSAT

These 30 questions map underwriter questionnaire items to data that exists in the AcubeSAT corpus. Use them to build `eval/questions.md` and the gold answers.

| # | Questionnaire item | RAG question | Main source | Data in corpus | Coverage |
| --- | --- | --- | --- | --- | --- |
| 1 | Mission: orbit elements | What are the orbit type, eccentricity, inclination, semi-major axis, RAAN, argument of perigee and true anomaly? | MDO Table II | SSO, e 0.0001, i 97.379°, SMA 6871 km, RAAN 191.59–266.59°, ω 0°, ν 0° | Full |
| 2 | Mission: lifetime | What is the planned mission duration? | RAA\_ARPT §7.3.2 | 1.5 years | Full |
| 3 | Mission: time to de-orbit | What is the predicted orbital lifetime, and how does it vary with altitude, LTAN and mass? | MDO Table III, MDAR\_ARPT | Lifetime tables per scenario | Full |
| 4 | Mission: de-orbit type | How does the spacecraft de-orbit, and does it meet the 25-year rule? | MDAR\_ARPT, SDMR | Natural decay, compliance argument | Full |
| 5 | Design: cross-section | What is the average drag cross-section? | MDO, MDAR\_ARPT (DRAMA CROC) | 0.0156 / 0.0234 / 0.0335 m² for best, nominal and worst case | Full |
| 6 | Design: suppliers and models | Who supplies each COTS unit, and what is the model number? | `Mass_Budget.md`, DDJF\_SYS | Examples: ISIS ADM, ISIS iEPS Type C, iMTQ | Full |
| 7 | Bus: subsystem summary | Summarise each bus subsystem. | DDJF\_\* (one per subsystem) | One DDJF per subsystem | Full |
| 8 | Bus: redundancy | Which units are redundant? | DDJF\_AOCS, DDJF\_OBDH | Second magnetometer. ADCS takes over FDIR if the OBC fails. | Full |
| 9 | Budgets: mass | What is the dry mass, with and without margin? | `Mass_Budget.md` | 3297.79 g, and 3676.44 g with margins | Full |
| 10 | Budgets: power | What is the power budget per mode, and is the energy balance positive? | `Power_Budget_v3.xlsx`, DDJF\_SYS | Power, energy and sun budgets per mode | Full |
| 11 | Budgets: T&C link margins | What are the UHF and S-band link margins? | DDJF\_LINK\_ARPT §2.9 | Link margin tables and a sensitivity analysis | Full |
| 12 | Budgets: pointing | What is the pointing accuracy budget? | DDJF\_AOCS | APE and AKE results per mode | Full |
| 13 | Requirements | How many requirements are there per subsystem, and how are they verified? | TS-VCD v1.1 | 304 requirements, with method and stage | Full |
| 14 | Product assurance: FMECA | What failure modes does the FMEA list for EPS / COMMS / ADCS, and how severe are they? | FMEA.pdf, FMEA xlsx | FMEA sheets per subsystem | Full |
| 15 | Product assurance: SPF list | Which items are single points of failure? | DDJF\_OBDH, DDJF\_GS, DDJF\_PL, FMEA | Scattered statements. Example: one SDR runs the whole ground station. No SPF list. | Partial |
| 16 | Product assurance: commercial parts | Which parts are COTS, and how were EEE parts selected? | DDJF\_SYS | Space heritage plus ESCIES, GSFC and DoEEEt databases | Full |
| 17 | Flight heritage: model philosophy | Which models (EM, EQM, FM) are built per system? | DDJF\_MCH, ADM\_TRPT, harness folders | EM and EQM umbilicals exist | Full |
| 18 | Integration and test | What is the assembly, integration and test flow? | MAIVP, `maiv-plan` repository | MAIV plan and procedures | Full |
| 19 | Testing: results | What were the antenna deployment module test results? | ADM\_TRPT | Test report | Full |
| 20 | Testing: procedures | What are the steps of a named test procedure? | `maiv-plan` | Procedure files | Full |
| 21 | Radiation | What is the total ionising dose (TID) over the mission? | RAA\_ARPT §8 | TID summary | Full |
| 22 | Ground segment | Describe the ground station and any backup stations. | DDJF\_GS | UHF and S-band chains, backup stations | Full |
| 23 | Time-based: requirement history | How did requirement X change between v0.1, v1.0 and v1.1? | 3 TS-VCD versions | 161, 287 and 304 requirements, dated 2020-03-27, 2020-04-26 and 2020-07-31 | Full |
| 24 | Time-based: design value history | How did the mass budget change, and why? | Git log of `Mass_Budget.md` | 19 commits with reasons | Full |
| 25 | Anomalies and corrective action | List the anomalies found on the ground, and what was done about each. | Test reports, FMEA, git history | Spread across sources. No anomaly list. | Partial |
| 26 | Heritage list | Which items have flown before, and which fly for the first time? | DDJF\_SYS, DDJF\_OBSW, FMEA | Heritage statements. No table. | Partial |
| 27 | Payload: data and storage | What are the payload data volume, storage and downlink needs? | DDJF\_PL, DDJF\_LINK\_ARPT | Biology payload, not imaging. Data budget exists. | Partial |
| 28 | Power at end of life (EOL) | Does the power budget hold at EOL with degradation? | DDJF\_SYS, power budget | EOL mentioned. No analysis with solar array circuit or battery cell failures. | Partial |
| 29 | Test execution count | How many times was each test run? | Test reports, `maiv-plan` history | Only from report history | Partial |
| 30 | Waivers and deviations | Are there any waivers or deviations? | DDJF\_AOCS, DDJF\_OBSW, DDJF\_PL | The word “deviation” appears. Not confirmed as formal waivers. | Partial |

The values in rows 1, 2, 5, 9 and 15 were checked against the source text. For the other rows, only the topic was confirmed in the source. Check each value before you use it as a gold answer.
