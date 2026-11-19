# Glossary

The codes that appear in file names, commit messages, the records and the dashboard, decoded in one place. Every abbreviation and record code used on the assurance pages and figures is also listed, one line each, in [assurance/terms.md](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/terms.md), the list those pages and figures are checked against.

## Work product prefixes

Each work product is named `WP`, a letter for its area, and a number, for example `WP-C-03` is the HARA. The
[work product register](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/01-management/WP-M-00-work-product-register.md) <sub>v0.5.0</sub> lists every one with its
revision and status.

| Prefix | Area | Folder |
|---|---|---|
| `WP-M` | Management: plans, strategy, impact analysis | `01-management/` |
| `WP-C` | Concept: item definition, HARA, safety concepts, TARA | `02-concept/` |
| `WP-S` | System: requirements, technical safety concept, HSI | `03-system/` |
| `WP-H` | Hardware: requirements, FMEDA, metrics | `04-hardware/` |
| `WP-W` | Software: requirements, architecture, verification, ML | `05-software/` |
| `WP-V` | Validation: safety validation, SOTIF scenarios, fault injection | `06-validation/` |
| `WP-P` | Supporting processes: configuration, change, tools, release | `07-supporting/` |
| `WP-A` | Analyses: decomposition, DFA, FTA and FMEA, STPA | `08-analyses/` |
| `WP-O` | Operation: installation, user information, field monitoring, incident response | `09-production-operation/` |
| `WP-K` | Safety case and cybersecurity case | `10-safety-case/` |

## Record identifiers

| Code | Reads as | Where it lives |
|---|---|---|
| `H-`, `HE-` | Hazard, hazardous event | [HARA, WP-C-03](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/02-concept/WP-C-03-hara.md) <sub>v0.12.1</sub> |
| `SG-` | Safety goal, with its ASIL | HARA; recorded in [`assurance/case-records/`](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/case-records/README.md) |
| `FSR-` | Functional safety requirement | [Functional safety concept, WP-C-04](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/02-concept/WP-C-04-functional-safety-concept.md) <sub>v0.32.0</sub> |
| `TSR-` | Technical safety requirement | [WP-S-02](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/03-system/WP-S-02-technical-safety-requirements.md) <sub>v0.69.0</sub> |
| `HWSR-`, `SWSR-` | Hardware and software safety requirement | [WP-H-01](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/04-hardware/WP-H-01-hardware-safety-requirements.md) <sub>v0.11.0</sub>, [WP-W-02](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/05-software/WP-W-02-software-safety-requirements.md) <sub>v0.55.0</sub>; trace data in [`assurance/trace/`](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/trace/README.md) |
| `AOU-` | Assumption of use: what the analysis assumes about the car, the driver or the environment | [`assurance/case-records/`](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/case-records/README.md) |
| `SM-` | Safety mechanism | [Technical safety concept, WP-S-03](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/03-system/WP-S-03-technical-safety-concept-architecture.md) <sub>v0.25.0</sub> |
| `SFM-` | System failure mode | [System FTA and FMEA, WP-A-04](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/08-analyses/WP-A-04-system-fta-fmea.md) <sub>v1.21.0</sub> |
| `SWF-` | Software failure mode | [Software safety analysis, WP-W-04](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/05-software/WP-W-04-software-safety-analysis.md) <sub>v1.8.0</sub> |
| `DFI-` | Dependent failure initiator | [Dependent failure analysis, WP-A-03](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/08-analyses/WP-A-03-dependent-failure-analysis.md) <sub>v0.24.0</sub> |
| `DF-` | Defeater: known counter-evidence against a claim | [`assurance/case-records/defeaters/`](https://github.com/jherrodthomas/LionDriver/tree/liondriver-dev/assurance/case-records/defeaters) |
| `ACT-` | Action recorded against the safety case | [`assurance/case-records/actions/`](https://github.com/jherrodthomas/LionDriver/tree/liondriver-dev/assurance/case-records/actions) |
| `BL-` | Baseline: a frozen, named state of the record. The dashboard names the baseline and the commit it was taken at | [`assurance/case-records/baselines/`](https://github.com/jherrodthomas/LionDriver/tree/liondriver-dev/assurance/case-records/baselines) |
| `CFG-` | Vehicle configuration | [`assurance/case-records/configurations/`](https://github.com/jherrodthomas/LionDriver/tree/liondriver-dev/assurance/case-records/configurations), [vehicle register](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/docs/liondriver/vehicles/README.md) |
| `DQ-` | Decision question for the project lead | [Decision register](How-decisions-are-made) |
| `DEC-`, `IR-` | ASIL decomposition record and independence requirement; `B(C)` is an element developed to ASIL B for an ASIL C goal ([explained](ASIL-decomposition)) | [WP-A-01](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/08-analyses/WP-A-01-asil-decomposition.md) <sub>v0.7.0</sub> |
| `GAP-` | A gap between the inherited baseline and what the safety goals need | [Gap assessment](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/00-assessment/gap-assessment.md) |
| `TL-` | A tool, with its classification | [WP-P-07](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/07-supporting/WP-P-07-tool-classification-qualification.md) <sub>v0.11.0</sub> |
| `FI-` | Field incident case, for example `FI-2026-001` | [Field monitoring register](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/docs/safety/field-monitoring/REGISTER.md) |
| `G0` to `G6` | Lifecycle gates | [Project plan, WP-M-03](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/01-management/WP-M-03-project-plan.md) <sub>v0.11.0</sub> |

## Safety-case vocabulary

| Term | Meaning |
|---|---|
| **Claim** | A statement the safety case argues is true. |
| **Evidence item** | A test result, analysis or review that supports a claim. Each one carries a review state; it is *accepted* only after confirmation review. |
| **Defeater** | Known counter-evidence, or a reason the argument might not hold. Open defeaters are published, not hidden. |
| **Confirmation review** | An independent check that a work product does what its standard asks. Nothing leaves draft without one ([WP-P-05](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/07-supporting/WP-P-05-verification-review-procedure.md) <sub>v0.1.0</sub>). |
| **Baseline** | A frozen, named state of the whole record against which the dashboard is computed. |
| **Doer and checker** | The learned driving stack proposes; the small deterministic panda safety layer checks before anything reaches the car. |
| **Upstream compatible, LionDriver evaluated, assurance supported** | The three vehicle classifications, from "openpilot supports it" to "accepted evidence for specific claims on this configuration". See [vehicle compatibility](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/docs/liondriver/compatibility.md). |
| **ODD** | Operational design domain: the conditions under which the system is meant to operate ([WP-C-02](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/02-concept/WP-C-02-odd-and-intended-functionality.md) <sub>v0.12.0</sub>). |

## Standards named in the record

| Standard | The question it answers | Main work products |
|---|---|---|
| ISO 26262 | What if something breaks? | HARA, functional and technical safety concepts, hardware and software requirements |
| ISO 21448 (SOTIF) | What if nothing breaks but the system still gets it wrong? | [WP-C-05](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/02-concept/WP-C-05-sotif-hazard-identification.md) <sub>v0.12.0</sub>, [WP-C-06](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/02-concept/WP-C-06-sotif-insufficiencies-triggering-conditions.md) <sub>v0.7.0</sub>, [WP-V-02](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/06-validation/WP-V-02-sotif-vv-strategy.md) <sub>v0.16.2</sub> |
| ISO/SAE 21434 | What if someone attacks it? | [TARA, WP-C-09](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/02-concept/WP-C-09-tara.md) <sub>v0.10.0</sub>, [cybersecurity case, WP-K-03](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/10-safety-case/WP-K-03-cybersecurity-case.md) <sub>v0.3.0</sub> |
| ISO/PAS 8800 | How far can a learned component be trusted? | [WP-C-11](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/02-concept/WP-C-11-ai-system-definition-and-safety-requirements.md) <sub>v0.9.0</sub>, [ML engineering, WP-W-10](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/05-software/WP-W-10-ml-engineering.md) <sub>v0.5.0</sub> |
| UL 4600 | Is the whole argument convincing? | [Safety case, WP-K-01](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/10-safety-case/WP-K-01-safety-case.md) <sub>v0.9.1</sub> |
| Automotive SPICE | Are the processes capable? | [WP-M-13](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/01-management/WP-M-13-aspice-capability-baseline.md) <sub>v0.5.0</sub> |
