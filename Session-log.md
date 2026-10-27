# Session log

The most recent 120 pull requests merged into `liondriver-dev`, newest first. The list is generated at each sync from
the merge commits in the repository, so it is never typed by hand and never falls behind; older merges are in the
[commit history](https://github.com/jherrodthomas/LionDriver/commits/liondriver-dev). Each line is the pull request's
title; the [glossary](Glossary) decodes the codes in them.

What the log does not show: a change pushed to the branch without a pull request, and the state of a work
product. For the state, use the [roadmap](Roadmap-and-status) and the
[work product register](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/01-management/WP-M-00-work-product-register.md). For named states of the
whole record, see the [baselines](https://github.com/jherrodthomas/LionDriver/tree/liondriver-dev/assurance/case/baselines) and the
[snapshot releases](https://github.com/jherrodthomas/LionDriver/releases/tag/snapshot-latest).

## Merged pull requests

### 2026-10-26

- [#509](https://github.com/jherrodthomas/LionDriver/pull/509) FMEA figures: restyle the failure-chain and structure trees like the fault trees
- [#507](https://github.com/jherrodthomas/LionDriver/pull/507) Harness box switch path: ngspice DC points and a Falstad link, checked against each other
- [#508](https://github.com/jherrodthomas/LionDriver/pull/508) Figure 2-1: name the DFI range in the description
- [#506](https://github.com/jherrodthomas/LionDriver/pull/506) Figure 2-1: wrap measure chips that would run past the figure edge
- [#505](https://github.com/jherrodthomas/LionDriver/pull/505) manager: test-only environment switches have no effect in the reference build on the device (DQ-425)
- [#504](https://github.com/jherrodthomas/LionDriver/pull/504) Prove the host safety tests by mutation in CI (SWF-ACT-078)
- [#503](https://github.com/jherrodthomas/LionDriver/pull/503) Freeze BL-007 and re-rate every FMEA against it
- [#502](https://github.com/jherrodthomas/LionDriver/pull/502) DFA: one DFI numbering across dfa.yaml and WP-A-03
- [#486](https://github.com/jherrodthomas/LionDriver/pull/486) Clause-check register (ISO 26262-3 pilot) and trace check K5
- [#500](https://github.com/jherrodthomas/LionDriver/pull/500) HSI page: SysML internal block diagram (V-24) and the MCU parts behind each HSI
- [#497](https://github.com/jherrodthomas/LionDriver/pull/497) WP-A-03 v0.22: Figure 4-1, the DFA on the two decomposition channels
- [#499](https://github.com/jherrodthomas/LionDriver/pull/499) Production page: SysML life-cycle activity (V-23) and 8xx requirement diagram
- [#495](https://github.com/jherrodthomas/LionDriver/pull/495) FTA viewer and restyled sheets: every fault tree on one interactive page, sheets in the same style
- [#498](https://github.com/jherrodthomas/LionDriver/pull/498) TSR page: lead with SysML views, add V-22 TSR requirement diagrams
- [#496](https://github.com/jherrodthomas/LionDriver/pull/496) System requirements page drawn from the SysML model: use case and requirement diagrams
- [#493](https://github.com/jherrodthomas/LionDriver/pull/493) HSI hardware/software responsibilities in the SysML model (WP-S-05 §11.4, view V-20, check H4)
- [#494](https://github.com/jherrodthomas/LionDriver/pull/494) Technical safety requirements page: where the 128 TSRs sit and what is in the code
- [#490](https://github.com/jherrodthomas/LionDriver/pull/490) Apply batch 17 (ten answers, all A) and open batch 18
- [#489](https://github.com/jherrodthomas/LionDriver/pull/489) WP-A-03 0.21: §5.1 shows the DFA figures (5-2 to 5-6)
- [#483](https://github.com/jherrodthomas/LionDriver/pull/483) DQ-421 follow-up: TARA scene cards, Figure 9-1, summary pages and wiki animations; DQ-423 opened
- [#492](https://github.com/jherrodthomas/LionDriver/pull/492) Production and operation page: the TSR-8nn requirements over the life of the installed item
- [#488](https://github.com/jherrodthomas/LionDriver/pull/488) Dashboard card: keep long hazard entries clear of the rating rows; HE-01.6 at ASIL C

### 2026-10-25

- [#491](https://github.com/jherrodthomas/LionDriver/pull/491) SysML timing budgets and HSI signals in the model
- [#487](https://github.com/jherrodthomas/LionDriver/pull/487) SysML behaviour: state-machine records and the start-up sequence in the model
- [#479](https://github.com/jherrodthomas/LionDriver/pull/479) DFA README: the item boundary in the DFA view, four more figures, review notes
- [#482](https://github.com/jherrodthomas/LionDriver/pull/482) Apply the lead's batch 16 answers (DQ-127, 129, 131, 132, 134, 137, 138, 140, 421)
- [#485](https://github.com/jherrodthomas/LionDriver/pull/485) System requirements page, and SysML end to end: stakeholder needs and use cases
- [#484](https://github.com/jherrodthomas/LionDriver/pull/484) Verification page: the vehicle cases, what each covers and which come first
- [#478](https://github.com/jherrodthomas/LionDriver/pull/478) Physics plan round 3: the plan, and phase A (wet curves, crests, a stopped car, fan dust)
- [#481](https://github.com/jherrodthomas/LionDriver/pull/481) Integration page: the steps, the bench and the 27 test cases with their expected results
- [#477](https://github.com/jherrodthomas/LionDriver/pull/477) Cybersecurity requirements page: zones, boot chain, mode lock and the 64 CSRs
- [#476](https://github.com/jherrodthomas/LionDriver/pull/476) Decision register: batch 16 answers copied in, batch 17 opened
- [#475](https://github.com/jherrodthomas/LionDriver/pull/475) Timing page: the FTTIs, the budgets and where each timing requirement stands
- [#474](https://github.com/jherrodthomas/LionDriver/pull/474) HSI page: the interfaces of the safety MCU and what the SoC can ask of it
- [#468](https://github.com/jherrodthomas/LionDriver/pull/468) Physics plan phases B and C: gusts, tunnels, headlights, sun on the device, mount modes, cranking dip
- [#472](https://github.com/jherrodthomas/LionDriver/pull/472) Decision register: DQ-421 (disclosure of unfixed security gaps), DQ-420 queued

### 2026-10-24

- [#473](https://github.com/jherrodthomas/LionDriver/pull/473) Apply DQ-419 A: next vehicles stay on unsigned CAN and ISO CAN FD
- [#469](https://github.com/jherrodthomas/LionDriver/pull/469) Apply DQ-126 B: panda housekeeping code developed to ASIL C
- [#471](https://github.com/jherrodthomas/LionDriver/pull/471) TSC page: freedom from interference as a generated figure
- [#470](https://github.com/jherrodthomas/LionDriver/pull/470) System views: functional flow and the safety envelope's states
- [#464](https://github.com/jherrodthomas/LionDriver/pull/464) SysML MBSE extension: functions, security zones, integration build-up and system modes (V-10 to V-13)
- [#466](https://github.com/jherrodthomas/LionDriver/pull/466) Comms: vehicle networks and E2E protection, a CAN wiki page and its figures
- [#467](https://github.com/jherrodthomas/LionDriver/pull/467) AI system page: the models, what bounds them and the AI safety requirements
- [#462](https://github.com/jherrodthomas/LionDriver/pull/462) SysML model as record of the architecture tables (SY-05): every column in the model, gen_tables.py, T1 check
- [#465](https://github.com/jherrodthomas/LionDriver/pull/465) ODD page: where the item is meant to work, and what happens at the edge
- [#463](https://github.com/jherrodthomas/LionDriver/pull/463) Cybersecurity concept page: goals, claims and the concept on the item
- [#461](https://github.com/jherrodthomas/LionDriver/pull/461) Item definition page: the item, its elements and its four views
- [#460](https://github.com/jherrodthomas/LionDriver/pull/460) Abbreviations: one list, defined on every covered page and figure
- [#459](https://github.com/jherrodthomas/LionDriver/pull/459) TARA page: the analysis itself, with the item boundary in the cybersecurity view
- [#458](https://github.com/jherrodthomas/LionDriver/pull/458) HARA page: the analysis itself, with the item's functions in the hazard view
- [#457](https://github.com/jherrodthomas/LionDriver/pull/457) 03-system README: systems-engineering alignment (INCOSE, NASA) with N2 and VCRM from the SysML model
- [#456](https://github.com/jherrodthomas/LionDriver/pull/456) SOTIF page: the analysis itself, with the ODD in the SOTIF view
- [#455](https://github.com/jherrodthomas/LionDriver/pull/455) FSC and TSC pages: the concepts themselves, with the item boundary in the safety view
- [#442](https://github.com/jherrodthomas/LionDriver/pull/442) Blender scenes: emergency vehicles (SH-06 fire engine at a crash scene; proposed: not yielding to an ambulance, move-over)
- [#452](https://github.com/jherrodthomas/LionDriver/pull/452) WP-O-05 §6: update path, update threats and update states figures
- [#451](https://github.com/jherrodthomas/LionDriver/pull/451) Concept phase: item and environment models (WP-C-12, CON-15)

### 2026-10-23

- [#450](https://github.com/jherrodthomas/LionDriver/pull/450) Link the hazard-scene gallery page from the READMEs
- [#449](https://github.com/jherrodthomas/LionDriver/pull/449) Apply the lead's answered decisions to their work products
- [#448](https://github.com/jherrodthomas/LionDriver/pull/448) Wiki: ASIL decomposition, what it is and what it isn't
- [#447](https://github.com/jherrodthomas/LionDriver/pull/447) Wiki: How LionDriver works, second batch (who is in charge, failures, stock, ODD)
- [#446](https://github.com/jherrodthomas/LionDriver/pull/446) Wiki: How LionDriver works, three animated explainers of the product

### 2026-10-22

- [#444](https://github.com/jherrodthomas/LionDriver/pull/444) Trace: link the LionDriver Toyota tests and panda host suites to their requirements
- [#443](https://github.com/jherrodthomas/LionDriver/pull/443) Trace: link the inherited safety tests to their requirements (links/verification.yaml)
- [#441](https://github.com/jherrodthomas/LionDriver/pull/441) Trace: bring the ASPICE lane (SYS) into the trace data
- [#440](https://github.com/jherrodthomas/LionDriver/pull/440) Trace: bring the cybersecurity lane (TS, CSG, CSR) into the trace data
- [#431](https://github.com/jherrodthomas/LionDriver/pull/431) Blender scenes: CC-BY building, car and trailer kits (busy city streets, farmsteads, varied traffic)
- [#439](https://github.com/jherrodthomas/LionDriver/pull/439) Trace: bring the AI lane (AIR, DSR) into the trace data
- [#438](https://github.com/jherrodthomas/LionDriver/pull/438) Trace: bring the SOTIF chain (SH, FI, TC, FM) into the trace data
- [#437](https://github.com/jherrodthomas/LionDriver/pull/437) Clips of the four longitudinal and hand-over edge-case scenes
- [#436](https://github.com/jherrodthomas/LionDriver/pull/436) wiki: Integrated standards, one system not five; name DS-04/DS-06 in the hazard log
- [#435](https://github.com/jherrodthomas/LionDriver/pull/435) wiki: ASPICE, is the process capable? Seven animated explainers
- [#434](https://github.com/jherrodthomas/LionDriver/pull/434) wiki: AI safety and ISO/PAS 8800, eight animated explainers
- [#433](https://github.com/jherrodthomas/LionDriver/pull/433) wiki: Cybersecurity and ISO/SAE 21434, eight animated explainers
- [#432](https://github.com/jherrodthomas/LionDriver/pull/432) TE-03 P3/P4: realizability with Kind 2 and Copilot monitors over the panda code
- [#430](https://github.com/jherrodthomas/LionDriver/pull/430) wiki: SOTIF and ISO 26262, seven animated explainers
- [#427](https://github.com/jherrodthomas/LionDriver/pull/427) fmdtools: SG-01 and SG-03 fault models, sweeps and Fault Lab pages; DQ-417 applied
- [#428](https://github.com/jherrodthomas/LionDriver/pull/428) Low-sun scenes under the real I-85 corridor sun; HE-01.6 dashboard
- [#429](https://github.com/jherrodthomas/LionDriver/pull/429) Apply batch 15 (ten answers, all A) and open batch 16
- [#426](https://github.com/jherrodthomas/LionDriver/pull/426) Apply four answers (DQ-406, DQ-407, DQ-411, DQ-416) and open batch 15

### 2026-10-21

- [#425](https://github.com/jherrodthomas/LionDriver/pull/425) Open DQ-406 and DQ-407; cite low-sun hours for TC-01
- [#423](https://github.com/jherrodthomas/LionDriver/pull/423) DQ-417: fmdtools SG-06 model, sweeps and Fault Lab page
- [#424](https://github.com/jherrodthomas/LionDriver/pull/424) records: bring four stale statements up to date
- [#422](https://github.com/jherrodthomas/LionDriver/pull/422) Clips of the nine lateral edge-case scenes; render long clips in parts
- [#421](https://github.com/jherrodthomas/LionDriver/pull/421) wiki: After release (ISO 26262 Part 7), general overview and LionDriver's retrofit lifecycle
- [#419](https://github.com/jherrodthomas/LionDriver/pull/419) Decision register: DQ-409 applied (Fault Lab page)
- [#420](https://github.com/jherrodthomas/LionDriver/pull/420) wiki: Hardware safety and interference (FIT, SPFM, LFM, PMHF and FFI explained)
- [#418](https://github.com/jherrodthomas/LionDriver/pull/418) wiki: From hazard to test, one requirement chain (SG-01) in seven animations
- [#417](https://github.com/jherrodthomas/LionDriver/pull/417) TE-02 P5: SG-02 Fault Lab page, generated from the records
- [#416](https://github.com/jherrodthomas/LionDriver/pull/416) wiki: What is a safety case?, four animated explainers drawn from the case records
- [#415](https://github.com/jherrodthomas/LionDriver/pull/415) DFA: check every fault tree AND gate against the WP-A-03 claims and a shared-resource map
- [#412](https://github.com/jherrodthomas/LionDriver/pull/412) WP-W-02 v0.44: Δ_down rule in SWSR-104, worded to dist_to_meas_check (FRET FF-08)
- [#411](https://github.com/jherrodthomas/LionDriver/pull/411) TSR-103, TSR-104: wording aligned with dist_to_meas_check (FRET realizability FF-08)
- [#413](https://github.com/jherrodthomas/LionDriver/pull/413) wiki: Building a fault tree, a page for first-timers (symbols, item → tree, AND/OR, two traps)
- [#409](https://github.com/jherrodthomas/LionDriver/pull/409) sim: vehicle specs, the reference Corolla from public data and physics
- [#410](https://github.com/jherrodthomas/LionDriver/pull/410) wiki: animated requirement explainers (anatomy, vague → verifiable), colour-coded by part
- [#408](https://github.com/jherrodthomas/LionDriver/pull/408) Workbook viewer rebuilt after #87
- [#407](https://github.com/jherrodthomas/LionDriver/pull/407) sim: Project Chrono pilot, the silent assist loss on a multibody vehicle
- [#406](https://github.com/jherrodthomas/LionDriver/pull/406) VS-FI-10 (b): test_16 is in the pin since 3a8b7c2
- [#402](https://github.com/jherrodthomas/LionDriver/pull/402) VS-FI-10 (b): reference the engaged-mismatch HIL test
- [#405](https://github.com/jherrodthomas/LionDriver/pull/405) Pin panda 3a8b7c2: HIL test for the engaged mismatch (no firmware change)
- [#398](https://github.com/jherrodthomas/LionDriver/pull/398) System FMEA rev 0.33: SFM-005.C2 and SFM-006.C1 record the panda siren on a SoC stall
- [#403](https://github.com/jherrodthomas/LionDriver/pull/403) FSR-02.05 trigger widened to match TSR-516(b)/(c); six-routes page follow-ups
- [#404](https://github.com/jherrodthomas/LionDriver/pull/404) Wiki: embed the generated route, anatomy and TSR-516(c) figures in the requirements page
- [#401](https://github.com/jherrodthomas/LionDriver/pull/401) WP-A-05 v0.15: siren triggers in LS-05/LS-20; new LS-37, selfdrived stops while the heartbeat goes on
- [#399](https://github.com/jherrodthomas/LionDriver/pull/399) SW FMEA rev 1.8: engaged-mismatch 0.3 s and siren cases since panda f4803c5 (text only)
- [#395](https://github.com/jherrodthomas/LionDriver/pull/395) FSC: one requirement, six routes, and the anatomy of a requirement
- [#396](https://github.com/jherrodthomas/LionDriver/pull/396) Stale records from the requirement-routes walk: fmdtools README counts, WP-V-05 v0.7
- [#400](https://github.com/jherrodthomas/LionDriver/pull/400) WP-A-04 v1.17: BE-2.14 lists the TSR-516(c) siren and the (b) triggers still missing
- [#397](https://github.com/jherrodthomas/LionDriver/pull/397) TE-03: NASA FRET pilot, panda TSRs in FRETish, formalised by FRET and checked in CI
- [#392](https://github.com/jherrodthomas/LionDriver/pull/392) WP-W-02 v0.43: SWSR wording aligned with the code and TSR v0.53; envelope SWSR ASILs follow their TSRs
- [#390](https://github.com/jherrodthomas/LionDriver/pull/390) Dashboards of the longitudinal and hand-over edge-case scenes

### 2026-10-20

- [#394](https://github.com/jherrodthomas/LionDriver/pull/394) Wiki: deriving and writing safety requirements
- [#391](https://github.com/jherrodthomas/LionDriver/pull/391) TSR-103, TSR-307(a), TSR-516, FSR-01.02: wording aligned with the code (FRET pilot FF-01…FF-07)
- [#393](https://github.com/jherrodthomas/LionDriver/pull/393) Process: plan view, the process model as one linked Jantt chart (WP-P-11 §7)
- [#389](https://github.com/jherrodthomas/LionDriver/pull/389) FMEDA: phone cards, a spreadsheet view and a live worksheet
- [#388](https://github.com/jherrodthomas/LionDriver/pull/388) WP-A-04 v1.16: SG-02 siren cue after the TE-02 fmdtools sweep; SG-05 FMEDA estimate
- [#387](https://github.com/jherrodthomas/LionDriver/pull/387) Blender scenes: surroundings (horizon, terrain, 3D verge plants, distant objects, cloud shadows, spray, road wear, camera look)
- [#386](https://github.com/jherrodthomas/LionDriver/pull/386) Failure search: longitudinal and hand-over families (HE-03, HE-04, HE-06, HE-07.3)

Older history: [all closed pull requests](https://github.com/jherrodthomas/LionDriver/pulls?q=is%3Apr+is%3Amerged+base%3Aliondriver-dev).
