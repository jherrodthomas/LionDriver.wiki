# Work product versions

Every work product of the [assurance record](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/README.md) with its current version, status and the date
it last changed. Versions here: the change ledger, row 18291 (c4e00163, 2026-11-16).

Nobody types these numbers. Each version is computed by the [change ledger](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/07-supporting/ledger/README.md)
from the merged changes, in the form **X.Y.Z**:

| Part | Goes up when | Resets |
|---|---|---|
| **X** | A gate approves the work product (recorded in [gate-approvals.yaml](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/07-supporting/ledger/gate-approvals.yaml)). 0 means not yet approved | Y and Z |
| **Y** | A merged change alters its content | Z |
| **Z** | A merged change only fixes wording, links or layout (label `editorial`) | |

The ledger started from the version each header carried at the time (0.68 became 0.68.0), so a work product with
X above 0 that no gate has approved kept that number from before the ledger. A version shown as `0.68.0+1` has one
change the ledger has not recorded yet; it catches up at the next ledger run.

The same version is printed on every exported copy of a work product, with a footer on each page and its revision
history ([how to export](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/07-supporting/ledger/README.md#exporting-a-work-product)). The status is the one
in the work product's own header.

| Work product | Version | Status | Last changed |
|---|---|---|---|
| [WP-A-01](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/08-analyses/WP-A-01-asil-decomposition.md) ASIL Decomposition Rationale | 0.7.0 | Draft | 2026-10-19 |
| [WP-A-02](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/08-analyses/WP-A-02-coexistence-freedom-from-interference.md) Coexistence of Elements and Freedom from Interference | 0.14.0 | Draft | 2026-10-27 |
| [WP-A-03](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/08-analyses/WP-A-03-dependent-failure-analysis.md) Dependent Failure Analysis | 0.24.0 | Draft | 2026-10-27 |
| [WP-A-04](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/08-analyses/WP-A-04-system-fta-fmea.md) System-Level Safety Analyses (FTA, FMEA) | 1.21.0 | Draft | 2026-10-29 |
| [WP-A-05](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/08-analyses/WP-A-05-stpa.md) System-Theoretic Process Analysis (STPA) | 0.15.0 | Draft | 2026-10-26 |
| [WP-C-01](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/02-concept/WP-C-01-item-definition.md) Item Definition | 0.24.0 | Draft | 2026-10-26 |
| [WP-C-02](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/02-concept/WP-C-02-odd-and-intended-functionality.md) ODD and Intended Functionality Specification | 0.12.0 | Draft | 2026-10-25 |
| [WP-C-03](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/02-concept/WP-C-03-hara.md) Hazard Analysis and Risk Assessment (HARA) | 0.12.1 | Draft — ratings are proposals for review. They are not approved and must not be used to argue safety until the confirmation review | 2026-10-30 |
| [WP-C-04](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/02-concept/WP-C-04-functional-safety-concept.md) Functional Safety Concept | 0.32.0 | Draft | 2026-11-01 |
| [WP-C-05](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/02-concept/WP-C-05-sotif-hazard-identification.md) SOTIF Hazard Identification and Risk Evaluation | 0.11.1 | Draft | 2026-10-30 |
| [WP-C-06](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/02-concept/WP-C-06-sotif-insufficiencies-triggering-conditions.md) Functional Insufficiencies and Triggering Conditions | 0.7.0 | Draft | 2026-10-30 |
| [WP-C-07](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/02-concept/WP-C-07-sotif-functional-modifications.md) Functional Modifications Addressing SOTIF Risk | 0.6.0 | Draft | 2026-10-30 |
| [WP-C-08](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/02-concept/WP-C-08-driver-hmi-misuse-analysis.md) Driver Interaction, HMI and Foreseeable Misuse Analysis | 0.8.0 | Draft | 2026-10-23 |
| [WP-C-09](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/02-concept/WP-C-09-tara.md) Threat Analysis and Risk Assessment (TARA) | 0.10.0 | Draft — ratings are engineering proposals for review, not approved. They must not be used to argue cybersecurity until the preliminary assessment | 2026-10-26 |
| [WP-C-10](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/02-concept/WP-C-10-cybersecurity-goals-and-concept.md) Cybersecurity Goals, Claims and Concept | 0.8.0 | Draft — goals and CAL proposals are for review; not approved until the preliminary cybersecurity assessment passes | 2026-10-26 |
| [WP-C-11](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/02-concept/WP-C-11-ai-system-definition-and-safety-requirements.md) AI System Definition and AI Safety Requirements | 0.9.0 | Draft | 2026-11-02 |
| [WP-C-12](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/02-concept/WP-C-12-item-and-environment-models.md) Item and Environment Models | 0.1.0 | Draft. AI-drafted | 2026-10-24 |
| [WP-H-01](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/04-hardware/WP-H-01-hardware-safety-requirements.md) Hardware safety requirements specification | 0.11.0 | Draft | 2026-11-02 |
| [WP-H-02](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/04-hardware/WP-H-02-hardware-design.md) Hardware architectural and detailed design | 0.15.0 | Draft | 2026-11-13 |
| [WP-H-03](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/04-hardware/WP-H-03-hardware-safety-analysis-fmeda.md) Hardware safety analysis (FMEA / FMEDA) | 0.12.0 | Draft | 2026-11-13 |
| [WP-H-04](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/04-hardware/WP-H-04-hardware-metrics.md) Hardware architectural metrics (SPFM, LFM) | 0.13.0 | Draft | 2026-11-02 |
| [WP-H-05](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/04-hardware/WP-H-05-random-hardware-failures-pmhf.md) Evaluation of safety goal violations due to random hardware failures (PMHF) | 0.8.0 | Draft | 2026-11-01 |
| [WP-H-06](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/04-hardware/WP-H-06-hardware-integration-verification.md) Hardware integration and verification specification and report | 0.13.0 | Draft | 2026-10-27 |
| [WP-H-07](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/04-hardware/WP-H-07-hardware-component-qualification.md) Qualification of hardware components | 0.5.0 | Draft | 2026-11-01 |
| [WP-K-01](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/10-safety-case/WP-K-01-safety-case.md) Safety Case | 0.9.1 | Draft — living document. At this baseline the argument structure is defined; almost all evidence is missing or partial. This safety case does not support any release or public-road claim | 2026-10-30 |
| [WP-K-02](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/10-safety-case/WP-K-02-sotif-release-argument.md) SOTIF Achievement Evaluation and Release Argument | 0.3.1 | Skeleton — structure, criteria and evidence checklist only. The evaluation has not been performed. Results sections are templates marked "Not yet executed" | 2026-10-30 |
| [WP-K-03](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/10-safety-case/WP-K-03-cybersecurity-case.md) Cybersecurity Case | 0.3.0 | Draft — argument structure written; almost all evidence is Missing or Partial. This case does not support a release at this version | 2026-10-28 |
| [WP-K-04](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/10-safety-case/WP-K-04-functional-safety-assessment.md) Functional Safety Assessment (Plan and Report) | 0.2.0 | Skeleton — plan and report template. No assessment has been performed and no assessor has been engaged | 2026-10-12 |
| [WP-K-05](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/10-safety-case/WP-K-05-cybersecurity-assessment.md) Cybersecurity Assessment (Plan and Report) | 0.1.0 | Skeleton — plan and report template. No assessment has been performed and no assessor has been engaged | 2026-10-09 |
| [WP-K-06](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/10-safety-case/WP-K-06-release-record.md) Release Record | 0.4.0 | Skeleton — template. No LionDriver release has been made. One copy of §2–§8 is filled per release | 2026-11-11 |
| [WP-M-00](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/01-management/WP-M-00-work-product-register.md) Work Product Register | 0.5.0 | Draft | 2026-10-24 |
| [WP-M-01](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/01-management/WP-M-01-assurance-strategy.md) Assurance Strategy and Lifecycle Tailoring | 0.11.0 | Draft | 2026-10-23 |
| [WP-M-02](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/01-management/WP-M-02-safety-plan.md) Functional Safety Plan | 0.7.0 | Draft | 2026-10-23 |
| [WP-M-03](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/01-management/WP-M-03-project-plan.md) Project Plan | 0.11.0 | Draft | 2026-10-23 |
| [WP-M-04](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/01-management/WP-M-04-organization-competence-safety-culture.md) Organization-Specific Rules, Safety Culture and Competence Management | 0.4.0 | Draft | 2026-10-19 |
| [WP-M-05](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/01-management/WP-M-05-quality-assurance-plan.md) Quality Management and Quality Assurance Plan | 0.4.0 | Draft | 2026-11-11 |
| [WP-M-06](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/01-management/WP-M-06-confirmation-measures-plan.md) Confirmation Measures Plan | 0.5.0 | Draft | 2026-10-23 |
| [WP-M-07](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/01-management/WP-M-07-risk-management.md) Project Risk Management Plan and Register | 0.11.0 | Draft | 2026-11-11 |
| [WP-M-08](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/01-management/WP-M-08-sotif-plan.md) SOTIF Plan | 0.10.0 | Draft | 2026-11-02 |
| [WP-M-09](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/01-management/WP-M-09-cybersecurity-plan.md) Cybersecurity Plan | 0.10.0 | Draft | 2026-11-11 |
| [WP-M-10](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/01-management/WP-M-10-ai-safety-plan.md) AI Safety Management Plan | 0.4.0 | Draft | 2026-11-02 |
| [WP-M-11](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/01-management/WP-M-11-upstream-and-supplier-management.md) Upstream and Supplier Management | 0.3.10 | Draft | 2026-11-11 |
| [WP-M-12](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/01-management/WP-M-12-impact-analysis.md) Impact Analysis of the openpilot-Derived Baseline | 0.4.0 | Draft | 2026-10-20 |
| [WP-M-13](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/01-management/WP-M-13-aspice-capability-baseline.md) ASPICE Capability Baseline (Self-Assessment) | 0.5.0 | Draft | 2026-10-23 |
| [WP-M-14](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/01-management/WP-M-14-iso26262-6-implementation-specification.md) ISO 26262-6 Software Lifecycle Implementation Specification | 0.6.0 | Draft. Phase A | 2026-11-11 |
| [WP-O-01](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/09-production-operation/WP-O-01-installation-and-provisioning-control.md) Installation, Provisioning and Production Control | 0.6.0 | Draft | 2026-11-11 |
| [WP-O-02](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/09-production-operation/WP-O-02-operation-service-decommissioning.md) Operation, Service and Decommissioning | 0.3.0 | Draft | 2026-10-26 |
| [WP-O-03](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/09-production-operation/WP-O-03-user-information-safety-warnings.md) User Information and Safety Warnings | 0.4.0 | Draft | 2026-10-23 |
| [WP-O-04](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/09-production-operation/WP-O-04-field-monitoring.md) Field Monitoring and Crash Reporting | 0.5.0 | Draft | 2026-11-11 |
| [WP-O-05](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/09-production-operation/WP-O-05-cybersecurity-incident-response-updates.md) Cybersecurity Incident Response, Vulnerability Management and Software Updates | 0.7.0 | Draft — process defined; not running. No monitoring, intake or incident record exists yet | 2026-11-11 |
| [WP-P-01](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/07-supporting/WP-P-01-configuration-management-plan.md) Configuration Management Plan | 0.6.0 | Draft | 2026-10-22 |
| [WP-P-02](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/07-supporting/WP-P-02-change-management.md) Change Management Plan | 0.5.0 | Draft | 2026-11-12 |
| [WP-P-03](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/07-supporting/WP-P-03-problem-resolution.md) Problem Resolution Management | 0.3.0 | Draft | 2026-10-14 |
| [WP-P-04](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/07-supporting/WP-P-04-documentation-management.md) Documentation Management | 0.8.0 | Draft | 2026-11-12 |
| [WP-P-05](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/07-supporting/WP-P-05-verification-review-procedure.md) Verification and Review Procedure | 0.1.0 | Draft | 2026-10-11 |
| [WP-P-06](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/07-supporting/WP-P-06-requirements-management-traceability.md) Requirements Management and Traceability Procedure | 0.3.0 | Draft | 2026-10-22 |
| [WP-P-07](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/07-supporting/WP-P-07-tool-classification-qualification.md) Software Tool Classification and Qualification | 0.9.36 | Draft | 2026-11-12 |
| [WP-P-08](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/07-supporting/WP-P-08-software-component-qualification.md) Qualification of Software Components | 0.4.0 | Draft | 2026-10-23 |
| [WP-P-09](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/07-supporting/WP-P-09-proven-in-use.md) Proven-in-Use Argument Evaluation | 0.1.0 | Draft | 2026-10-09 |
| [WP-P-10](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/07-supporting/WP-P-10-release-management.md) Release Management and Baseline Procedure | 0.7.0 | Draft | 2026-11-11 |
| [WP-S-01](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/03-system/WP-S-01-system-requirements.md) System Requirements Specification (Functional, Non-Safety) | 0.8.0 | Draft | 2026-10-26 |
| [WP-S-02](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/03-system/WP-S-02-technical-safety-requirements.md) Technical Safety Requirements Specification | 0.69.0 | Draft | 2026-11-16 |
| [WP-S-03](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/03-system/WP-S-03-technical-safety-concept-architecture.md) Technical Safety Concept and System Architectural Design | 0.25.0 | Draft | 2026-11-01 |
| [WP-S-04](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/03-system/WP-S-04-timing-ftti-budget.md) Timing Analysis: FTTI, Fault Detection and Reaction Budget | 0.31.0 | Draft — kinematic estimates and code-derived times, cross-checked in simulation | 2026-11-02 |
| [WP-S-05](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/03-system/WP-S-05-hsi-specification.md) Hardware-Software Interface (HSI) Specification | 0.25.0 | Draft | 2026-11-16 |
| [WP-S-06](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/03-system/WP-S-06-requirements-production-operation.md) Requirements for Production, Operation, Service and Decommissioning | 0.5.0 | Draft | 2026-11-02 |
| [WP-S-07](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/03-system/WP-S-07-cybersecurity-requirements-architecture.md) Cybersecurity Requirements and Architectural Design | 0.12.0 | Draft — requirements are proposals derived from code review and the concept; not verified, not approved | 2026-11-03 |
| [WP-S-08](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/03-system/WP-S-08-system-integration-test.md) System Integration and Test | 0.9.0 | Draft | 2026-11-02 |
| [WP-S-09](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/03-system/WP-S-09-system-verification.md) System Verification (Qualification) | 0.7.0 | Draft | 2026-10-26 |
| [WP-V-01](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/06-validation/WP-V-01-safety-validation.md) Safety Validation | 0.12.0 | Draft | 2026-11-02 |
| [WP-V-02](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/06-validation/WP-V-02-sotif-vv-strategy.md) SOTIF Verification and Validation Strategy | 0.16.2 | Draft | 2026-11-02 |
| [WP-V-03](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/06-validation/WP-V-03-sotif-known-scenarios.md) Evaluation of Known Hazardous Scenarios | 0.13.0 | Draft | 2026-11-02 |
| [WP-V-04](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/06-validation/WP-V-04-sotif-unknown-scenarios.md) Evaluation of Unknown Hazardous Scenarios | 0.10.0 | Draft | 2026-10-26 |
| [WP-V-05](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/06-validation/WP-V-05-fault-injection.md) Fault Injection | 0.14.0 | Draft | 2026-11-01 |
| [WP-V-06](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/06-validation/WP-V-06-cybersecurity-validation.md) Cybersecurity Validation and Penetration Testing | 0.4.0 | Draft — plan and specification written; no validation or penetration test has been executed and no tester is engaged | 2026-10-23 |
| [WP-V-07](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/06-validation/WP-V-07-vehicle-test-operations.md) Vehicle Test Operations and Safety-Driver Procedures | 0.4.0 | Draft | 2026-11-02 |
| [WP-W-01](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/05-software/WP-W-01-software-development-environment-guidelines.md) Software Development Environment, Languages and Coding Guidelines | 0.8.0 | Draft | 2026-11-02 |
| [WP-W-02](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/05-software/WP-W-02-software-safety-requirements.md) Software Safety Requirements Specification | 0.55.0 | Draft | 2026-11-11 |
| [WP-W-03](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/05-software/WP-W-03-software-architecture.md) Software Architectural Design | 0.22.0 | Draft | 2026-11-02 |
| [WP-W-04](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/05-software/WP-W-04-software-safety-analysis.md) Software Safety Analysis and Software-Level Dependent Failure Analysis | 1.8.0 | Draft | 2026-11-02 |
| [WP-W-05](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/05-software/WP-W-05-software-unit-design.md) Software Unit Design and Implementation | 0.9.8 | Draft | 2026-11-03 |
| [WP-W-06](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/05-software/WP-W-06-software-unit-verification.md) Software Unit Verification Specification and Report | 0.6.8 | Draft | 2026-11-02 |
| [WP-W-07](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/05-software/WP-W-07-software-integration-verification.md) Software Integration and Verification Specification and Report | 0.3.0 | Draft | 2026-10-13 |
| [WP-W-08](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/05-software/WP-W-08-embedded-software-testing.md) Testing of the Embedded Software | 0.4.3 | Draft | 2026-11-11 |
| [WP-W-09](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/05-software/WP-W-09-configuration-calibration-data.md) Safety-Related Configuration and Calibration Data | 0.7.0 | Draft | 2026-10-27 |
| [WP-W-10](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/05-software/WP-W-10-ml-engineering.md) ML Engineering | 0.5.0 | Draft | 2026-11-11 |
| [WP-W-11](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/05-software/WP-W-11-cybersecurity-implementation-verification.md) Cybersecurity Implementation and Verification | 0.8.0 | Draft — rules and plan proposed; no verification activity of this plan | 2026-11-11 |

Built at `c4e0016`, 2026-11-17.
