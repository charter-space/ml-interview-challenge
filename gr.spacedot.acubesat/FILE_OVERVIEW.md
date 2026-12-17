# File Overview

## Package summary

This is the public **AcubeSAT Critical Design Review** repo (a 3U CubeSat under ESA's Fly Your Satellite! programme, CC-BY-SA 4.0). It holds two layers of content:

1. **The original CDR document set** — 21 PDFs from 2021–2025, student-authored design and analysis documents.
2. **Team additions** — the `Key/` folder and `GreekSat Kickoff.pptx`. These support an internal project ("GreekSat") to extract this CDR package into Ubik and grade the Athena AI-extraction output against human-built key data.

47 files, ~141 MB total. PDFs are stored via Git LFS (`.gitattributes`).

## Root files

| File | Type | Content |
|---|---|---|
| `README.md` | Markdown | Repo guide. Describes each directory and PDF. ESA disclaimers. |
| `LICENSE` | Text | CC Attribution-ShareAlike 4.0. |
| `.gitattributes` | Git config | Routes `*.pdf` through Git LFS. |
| `GreekSat Kickoff.pptx` | PowerPoint, 15 slides (2026-06-10) | Internal kickoff deck for the extraction project. Sets extraction order (architecture → properties/modes → requirements → verification → tests/interfaces), weekly milestones 6/12–7/13, and expected data gaps (no test executions or anomalies in this early snapshot). |

## DDJF/ — Design Definition & Justification Files (PDF)

One document per subsystem. All follow the same template (authors, changelog, abbreviations). Most are v1.x–v2.x from 2021.

| File | Pages | Content |
|---|---|---|
| `DDJF_AOCS.pdf` | 129 | Attitude/orbit control: hardware, modes, pointing budgets, MEKF and B-dot algorithms. Half prose, half simulation plots and budget tables. |
| `DDJF_EMC.pdf` | 33 | EMC control plan: threats, PCB shielding, grounding. Analysis prose plus board figures. |
| `DDJF_GS.pdf` | 17 | Ground station: antennas, RF chains, SDR, software. Prose with block diagrams. |
| `DDJF_LINK_ARPT.pdf` | 43 | UHF and S-band link and data budgets per mode. Budget tables dominate. |
| `DDJF_MCH.pdf` | 42 | Mechanisms: antenna deployment (melt-line release), springs, switches. Prose, CAD renders, schematics. |
| `DDJF_OBDH.pdf` | 35 | On-board data handling: OBC board, memory, redundant CAN bus. Appendix defines the custom CAN message set. |
| `DDJF_OBSW.pdf` | 47 | On-board software: RTOS scheduling, fault handling, memory budgets, in-orbit patching. |
| `DDJF_PL.pdf` | 177 | Biology payload: lab-on-a-chip microfluidics, imaging, gene selection, experiment procedures. Largest document, 10 appendices. |
| `DDJF_SYS.pdf` | 40 | System-level: operational modes, boot sequence, mass/power/link/memory budgets, radiation mitigation. |
| `DDJF_TTC.pdf` | 29 | Telemetry/telecommand: COMMS board, antennas, CCSDS/PUS packets, error correction. |
| `DDJF_THR_ARPT.pdf` | 77 | Thermal analysis report: thermal model, hot/cold cases at 500–600 km, sensitivity. Missing from the README listing. |

## Other report folders (PDF)

- **`FMEA file/FMEA.pdf`** (41 p) — Failure modes and effects analysis: FMEA/HSIA worksheets, FDIR concept per mode, critical item list. Analysis tables dominate.
- **`MAIVP file/MAIVP.pdf`** (81 p) — Manufacturing, assembly, integration, verification plan. v3.0, dated 2025-12-09; four years newer than the rest. Procedures and test plans.
- **`MDO file/MDO.pdf`** (57 p) — Mission description and operations: objectives, phases, orbit analysis, pass timelines.
- **`Mission Analysis Reports/`** — `BMSA_ARPT.pdf` (20 p): baseline orbit and sensitivity simulation. `RAA_ARPT.pdf` (43 p): radiation flux, dose, and SEE analysis per altitude. Mostly plots and tables. The README lists a third report (SAA) that is absent.
- **`SDMR/`** — Space debris mitigation set. `SDMR.pdf` (63 p): compliance matrix, passivation, disposal. `MDAR_ARPT.pdf` (19 p): decay-altitude analysis. `OCRA_ARPT.pdf` (18 p): collision probability. `RECRA_ARPT.pdf` (11 p): re-entry casualty risk.
- **`SWRS file/SWRS.pdf`** (13 p) — Software repository system: version control, CI, repo links. Process document.

## Key/ — extraction ground truth and exports (Excel)

**`Sources Cited.xlsx`** (13 sheets, ~12k rows) — The human-built ground-truth key. Each sheet maps claims to source PDF and page with an evidence quote, marked Verbatim/Inferred/Calculated. Sheets: Systems Architecture (~762 rows + a ~1.9k-row tree layout), Properties (~2.9k), Requirements (~1k), Modes (~107), Tests (~3.8k), Verification Criteria, Tasks, Test Procedures/Attempts, Failure Modes (~573), Interfaces (~1.2k). Several sheets carry Athena quality-check columns (Match/New/Noise).

**`Bugs and Suggestions.xlsx`** (~1k rows) — Bug and suggestion tracker for the Athena and Ubik software: classification, description, submitter, dates, version fixed, re-extraction flag.

**Three UUID-named export sets** (`0b7_Jul-2/`, `1fc_Jul-14/`, `16a_Jul-20/`) — LLM-extraction run exports, one folder per run, five domains each: modes, properties, requirements, systemHierarchy, tests. Every file has two sheets:

- **Section**: long-format extracted data — entity, field, value, quote, source doc, page, confidence, verified. Row counts range from ~400 (modes) to ~9k (properties).
- **Evidence**: per-claim support — reasoning, quote, character offsets, confidence, derivation. Identical 14-column schema across all 20 files.

The sets show pipeline evolution: the Jul-2 run has the bare core schema, the Jul-14 run adds human-review columns (Status, Checked By, Correction, Reasoning) on every sheet, and the Jul-20 run adds an `identity_key` column. The three "Copy of ..." files are snapshots of the same exports at a different review stage; they differ only in review/summary columns and small row-count deltas.

## Notes

- The README describes only the original CDR PDFs. It does not mention `Key/`, the pptx, or `DDJF_THR_ARPT.pdf`, and it lists two files that are absent (BMA/SAA reports; `BMSA_ARPT.pdf` covers both).
