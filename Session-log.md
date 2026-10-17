# Session log

Every pull request merged into `liondriver-dev`, newest first. The list is generated at each sync from the merge
commits in the repository, so it is never typed by hand and never falls behind. Each line is the pull request's
title; the [glossary](Glossary) decodes the codes in them.

What the log does not show: a change pushed to the branch without a pull request, and the state of a work
product. For the state, use the [roadmap](Roadmap-and-status) and the
[work product register](https://github.com/jherrodthomas/LionDriver/blob/liondriver-dev/assurance/01-management/WP-M-00-work-product-register.md). For named states of the
whole record, see the [baselines](https://github.com/jherrodthomas/LionDriver/tree/liondriver-dev/assurance/case/baselines) and the
[snapshot releases](https://github.com/jherrodthomas/LionDriver/releases/tag/snapshot-latest).

## Merged pull requests

### 2026-10-17

- [#217](https://github.com/jherrodthomas/LionDriver/pull/217) Wiki: the remaining five pages, and a Session log generated from merge commits
- [#215](https://github.com/jherrodthomas/LionDriver/pull/215) EPS-fault siren persistence 0.7 s (DQ-048) in the SW FMEA, WP-W-04, MSR plan and rating tables
- [#214](https://github.com/jherrodthomas/LionDriver/pull/214) SOTIF: speed table and supervision bound for TSR-634, and its validation
- [#213](https://github.com/jherrodthomas/LionDriver/pull/213) WP-C-03 v0.4.4: fallback ASILs confirmed by the lead (DQ-031); OI-9 closed
- [#210](https://github.com/jherrodthomas/LionDriver/pull/210) Register: open DQ-300 in batch 9; F-22/F-32/F-33/F-34 asked in batch 8 (stacked on #209)
- [#212](https://github.com/jherrodthomas/LionDriver/pull/212) DQ-048: EPS-fault siren persistence 0.7 s; siren within the 1 s warning budget
- [#211](https://github.com/jherrodthomas/LionDriver/pull/211) Add the wiki as wiki/ in the repository, mirrored to the GitHub wiki on merge
- [#209](https://github.com/jherrodthomas/LionDriver/pull/209) Decision register: open batch 8 (ten questions)
- [#205](https://github.com/jherrodthomas/LionDriver/pull/205) Apply DQ-077 A: faster wheel-touch reminders at highway speed (TSR-634; WP-A-05 v0.8)
- [#204](https://github.com/jherrodthomas/LionDriver/pull/204) SWSR-408: only accepted command frames keep authority; EPS-fault siren kept (B2B-04, B2B-05)
- [#203](https://github.com/jherrodthomas/LionDriver/pull/203) DFA: apply lead decision DQ-055 A (safety limits derived apart from controller tuning)
- [#208](https://github.com/jherrodthomas/LionDriver/pull/208) WP-A-04 v1.9: BE-1.25 and BE-4.21 cite SM-F1 (SWF-089) and DM-25 (SWF-090)
- [#206](https://github.com/jherrodthomas/LionDriver/pull/206) Apply DQ-104 B and DQ-087 B: closed courses until legality is confirmed; SGO assessed by the project
- [#207](https://github.com/jherrodthomas/LionDriver/pull/207) SOTIF: apply DQ-025 B and DQ-026 B
- [#201](https://github.com/jherrodthomas/LionDriver/pull/201) Apply DQ-086 option A: release signing key on a hardware token with an escrowed backup
- [#202](https://github.com/jherrodthomas/LionDriver/pull/202) Apply DQ-052 A (false-FCW re-rating route) and DQ-061 A (TSR-516(a) reworded)
- [#200](https://github.com/jherrodthomas/LionDriver/pull/200) DFA rev 0.14 / WP-A-03 v0.17: DFI-07 cites SWF-090
- [#199](https://github.com/jherrodthomas/LionDriver/pull/199) System FMEA rev 0.28: SFM-034 latch mechanism cites SWF-090
- [#198](https://github.com/jherrodthomas/LionDriver/pull/198) Record the lead's pre-check ratings (DQ-028): all eleven as proposed
- [#197](https://github.com/jherrodthomas/LionDriver/pull/197) Decision register: copy the lead's 14 Oct inbox answers to batches 6 and 7
- [#196](https://github.com/jherrodthomas/LionDriver/pull/196) SW FMEA rev 1.4 at BL-006: SWF-054/055 and SWF-088 re-rated; new SWF-089 (SM-F1) and SWF-090 (DM-25)

### 2026-10-16

- [#195](https://github.com/jherrodthomas/LionDriver/pull/195) WP-A-04 v1.8: DQ-363 A, accelerator override moves from SG-05 to SG-04
- [#194](https://github.com/jherrodthomas/LionDriver/pull/194) Automated pre-check of WP-C-03, the HARA of record
- [#190](https://github.com/jherrodthomas/LionDriver/pull/190) Baseline BL-006 proposed; System FMEA rev 0.27 moves to BL-006 (SFM-038.C1 re-rated)
- [#193](https://github.com/jherrodthomas/LionDriver/pull/193) Register: open DQ-363 in batch 8 (stuck accelerator signal: SG-04 or SG-05)
- [#192](https://github.com/jherrodthomas/LionDriver/pull/192) WP-C-01 Figure 3-2: envelope badge and legend B‡ → ASIL C (DQ-341)
- [#185](https://github.com/jherrodthomas/LionDriver/pull/185) System FMEA rev 0.26: SFM-018.C3, the panda-side override cause (SWF-087)
- [#191](https://github.com/jherrodthomas/LionDriver/pull/191) WP-A-04 v1.7: BE-2.08 and MCS-02.1 after the TSR-607 (b)/(c) fix (SWF-088)
- [#189](https://github.com/jherrodthomas/LionDriver/pull/189) DFA rev 0.13: panda 0a7da85 pinned (panda#17), DM-25 fully coded, DFI-07 stays open
- [#187](https://github.com/jherrodthomas/LionDriver/pull/187) SW FMEA rev 1.3: lead answers DQ-342, DQ-366, DQ-365 applied; SWF-088 EPS-fault warning; SWF-ACT-055 in progress
- [#186](https://github.com/jherrodthomas/LionDriver/pull/186) Pin opendbc 62b89a3: a wrong-length RX frame is an RX fault (ATC-25, B2B-01 closed)
- [#188](https://github.com/jherrodthomas/LionDriver/pull/188) FTA map and F-38: UE-8.11 names AOU-16 (follow-up to #172)
- [#177](https://github.com/jherrodthomas/LionDriver/pull/177) System FMEA rev 0.25: SFM-ACT-023 completed for the code (#174, DQ-342 A)
- [#184](https://github.com/jherrodthomas/LionDriver/pull/184) fmea_lint: warn when an inherited System FMEA rating leaves the linked mode's range
- [#182](https://github.com/jherrodthomas/LionDriver/pull/182) panda pin to 0a7da85: relay malfunction latched for the ignition cycle (DFA DM-25)
- [#173](https://github.com/jherrodthomas/LionDriver/pull/173) SW FMEA figures 3-14..3-16: baseline delta, reaction time by layer, SOTIF boundary
- [#181](https://github.com/jherrodthomas/LionDriver/pull/181) WP-S-02 v0.28: TSR-607 (c) decided (DQ-366 A) and implemented
- [#180](https://github.com/jherrodthomas/LionDriver/pull/180) WP-A-03 v0.15: OI-11 points at the SW FMEA actions for DFI-25 and DFI-29…33
- [#164](https://github.com/jherrodthomas/LionDriver/pull/164) SW FMEA rev 1.2: no driver-override check on the LKA path in the envelope (SWF-087, BE-5.05)
- [#169](https://github.com/jherrodthomas/LionDriver/pull/169) Envelope ASIL B‡ → C in the SysML model, WP-S-03 and WP-W-03 (closes WP-S-03 OI-6)
- [#179](https://github.com/jherrodthomas/LionDriver/pull/179) EPS fault while steering: lighter prompt after 1.5 s (TSR-607 (c), DQ-366 A); host tests collected by CI
- [#178](https://github.com/jherrodthomas/LionDriver/pull/178) B2B: the harness drives the heartbeat; the model has the engagement window (OI-1)
- [#171](https://github.com/jherrodthomas/LionDriver/pull/171) Apply DQ-342 (A): EPS fault after an override escalates after 1.5 s
- [#166](https://github.com/jherrodthomas/LionDriver/pull/166) SW FMEA: DFA cross-references (DFI-25, DFI-29..33), OI-11 measures as actions, DQ-220 → DQ-365
- [#170](https://github.com/jherrodthomas/LionDriver/pull/170) WP-A-05 v0.7: apply DQ-365 to the STPA (stop in lane, stay held, lock out until the driver responds)
- [#155](https://github.com/jherrodthomas/LionDriver/pull/155) Sim: reachability pilot with Julia and JuliaReach (CI only)
- [#121](https://github.com/jherrodthomas/LionDriver/pull/121) WP-A-05 v0.6: every STPA figure generated (control loops, block diagrams, Figure 3-1), checked in CI
- [#174](https://github.com/jherrodthomas/LionDriver/pull/174) EPS-fault prompt after an override escalates after 1.5 s (TSR-607 (b), DQ-342 A)
- [#172](https://github.com/jherrodthomas/LionDriver/pull/172) SG-08 safe state from DQ-365 A; AOU-16, the PCM standstill hold (after #159, #162)
- [#175](https://github.com/jherrodthomas/LionDriver/pull/175) DFA rev 0.12: opendbc 515b9a2 pinned (opendbc#15), DFI-07 insufficient → open
- [#168](https://github.com/jherrodthomas/LionDriver/pull/168) Bench checklist and result sheet for the harness box (VS-HW-02, VS-HW-22…24)
- [#167](https://github.com/jherrodthomas/LionDriver/pull/167) FTA: SG-08 safe state (DQ-365 A), SFM-011/037/038 links, BE-2.08 wording (WP-A-04 v1.6)
- [#162](https://github.com/jherrodthomas/LionDriver/pull/162) HARA and item-definition pre-checks refreshed; items for the lead to rate (DQ-028) (after #159)
- [#159](https://github.com/jherrodthomas/LionDriver/pull/159) ODD capped at 110 km/h (DQ-260), gas override kept (DQ-022), item-definition reviewer named (DQ-027) (after #154)
- [#165](https://github.com/jherrodthomas/LionDriver/pull/165) System FMEA rev 0.24: apply DQ-365 A (stop in lane, hold, lock out) to SFM-ACT-005
- [#147](https://github.com/jherrodthomas/LionDriver/pull/147) Sim: override.py --scales, ready for the M-08 torque scales (SIM-OI-8)
- [#151](https://github.com/jherrodthomas/LionDriver/pull/151) Apply DQ-341 (envelope ASIL C) and DQ-365 (stop in lane, stay stopped and held)
- [#163](https://github.com/jherrodthomas/LionDriver/pull/163) System FMEA rev 0.23: SFM-038, lateral-control warning late, not escalated or missing (FTA BE-2.08, BE-2.24)
- [#157](https://github.com/jherrodthomas/LionDriver/pull/157) System FMEA rev 0.21: hazard end effects the SG-03 and SG-05 fault trees rely on
- [#153](https://github.com/jherrodthomas/LionDriver/pull/153) System FMEA rev 0.20: HZ-013 end effects on SFM-026 and SFM-027 (FTA F-37)
- [#152](https://github.com/jherrodthomas/LionDriver/pull/152) DFA: host-software shared root causes from the SW FMEA (WP-A-03 §4.8, DFI-29…33)
- [#161](https://github.com/jherrodthomas/LionDriver/pull/161) FMEA schema: optional fields for the baseline delta, reaction time by layer and the SOTIF boundary
- [#156](https://github.com/jherrodthomas/LionDriver/pull/156) Decision register: one question for the unresponsive-driver reaction (DQ-365)
- [#154](https://github.com/jherrodthomas/LionDriver/pull/154) HARA: the lead's answers to DQ-210 and DQ-212 recorded; DQ-211 deferred
- [#150](https://github.com/jherrodthomas/LionDriver/pull/150) System FMEA rev 0.19: steering-override and N-3 simulation evidence (no rating credit)
- [#114](https://github.com/jherrodthomas/LionDriver/pull/114) WP-A-05 v0.5: lead's answers applied to the STPA; every known gap dispositioned
- [#148](https://github.com/jherrodthomas/LionDriver/pull/148) SG-08: correct BE-8.06 / MCS-08.4, DM demo mode does not switch monitoring off (WP-A-04 v1.5)
- [#146](https://github.com/jherrodthomas/LionDriver/pull/146) SW FMEA rev 1.1: driver-monitoring demo mode (SWF-085) and the forced stop (SWF-086), for FTA finding F-37
- [#144](https://github.com/jherrodthomas/LionDriver/pull/144) SW FMEA: SWF-062.C1 occurrence 6 → 8, as the other by-design gaps
- [#145](https://github.com/jherrodthomas/LionDriver/pull/145) WP-S-04 v0.11: steering-override simulation against the SG-05 budget
- [#143](https://github.com/jherrodthomas/LionDriver/pull/143) System FMEA rev 0.17: link 17 host-software causes to the SW FMEA P2/P3 rows
- [#137](https://github.com/jherrodthomas/LionDriver/pull/137) Simulation S3: L2 steering column (OpenModelica FMU) and the SG-05 driver-override study
- [#140](https://github.com/jherrodthomas/LionDriver/pull/140) System FMEA rev 0.16: inherited rows follow the SW FMEA at BL-005; ODD up to 110 km/h
- [#141](https://github.com/jherrodthomas/LionDriver/pull/141) SOTIF: simulation credit per scenario family (DQ-139 A); CARLA deferred to G3 (DQ-261 A)
- [#142](https://github.com/jherrodthomas/LionDriver/pull/142) SG-07: apply DQ-209 option A (keep comma's harness box) to the fault tree (WP-A-04 v1.4)
- [#139](https://github.com/jherrodthomas/LionDriver/pull/139) DFA: cite the merged SW FMEA rows SWF-054…057 instead of their pull requests
- [#138](https://github.com/jherrodthomas/LionDriver/pull/138) WP-S-04 v0.10: simulation cross-check at the 110 km/h ODD bound
- [#132](https://github.com/jherrodthomas/LionDriver/pull/132) SW FMEA figures 3-12 and 3-13: O×D per element, and what each D rating rests on
- [#112](https://github.com/jherrodthomas/LionDriver/pull/112) SW FMEA rev 1.0: P3 elements (modeld, localization, camerad, sensord, messaging, manager, updated)
- [#136](https://github.com/jherrodthomas/LionDriver/pull/136) Simulation at the 110 km/h ODD bound (DQ-260); 120 km/h kept as margin cases
- [#133](https://github.com/jherrodthomas/LionDriver/pull/133) System FMEA rev 0.15: monitoring actions linked to their TSRs; warning paths compared with WP-S-04 §3.8
- [#134](https://github.com/jherrodthomas/LionDriver/pull/134) DFA: apply DQ-209 option A (keep comma's harness box, bench-test it)
- [#111](https://github.com/jherrodthomas/LionDriver/pull/111) SW FMEA rev 0.9: P2 elements (card and Toyota port, driver monitoring, plannerd, radard)
- [#135](https://github.com/jherrodthomas/LionDriver/pull/135) FSC/TSC: apply HARA v0.4 ASILs (SG-02/03/06 C, SG-08 A)
- [#127](https://github.com/jherrodthomas/LionDriver/pull/127) Simulation S5: failure search over the plant model (Scenic/VerifAI blocked by an unlicensed dependency)
- [#95](https://github.com/jherrodthomas/LionDriver/pull/95) SW FMEA rev 0.8: P1 elements re-baselined at BL-005, reference build credited
- [#126](https://github.com/jherrodthomas/LionDriver/pull/126) Simulation results carry the WP-V-02 §5.3.5 labels; §5.3.1 simulator status updated
- [#128](https://github.com/jherrodthomas/LionDriver/pull/128) WP-P-07: classify OpenModelica (TL-44) and the simulation stack (TL-45)
- [#110](https://github.com/jherrodthomas/LionDriver/pull/110) Apply DQ-209 and DQ-320 (option A): keep comma's harness box, bench-test it, SG-07 SPFM shortfall as a recorded deviation
- [#120](https://github.com/jherrodthomas/LionDriver/pull/120) WP-S-04 v0.8: simulation cross-check of the FTTI estimates and code-derived times
- [#105](https://github.com/jherrodthomas/LionDriver/pull/105) TSRs from the System FMEA monitoring actions; WP-S-04 warning-path budgets
- [#94](https://github.com/jherrodthomas/LionDriver/pull/94) FSC/TSC: apply the lead decisions of 2026-10-14 (concept and requirement side)
- [#116](https://github.com/jherrodthomas/LionDriver/pull/116) FMEA-MSR: simulation results are evidence, not a timing basis or a measurement
- [#129](https://github.com/jherrodthomas/LionDriver/pull/129) SG-08 fault tree and FTA-FMEA mapping (WP-A-04 v1.3)
- [#131](https://github.com/jherrodthomas/LionDriver/pull/131) SOTIF: ODD-H speed bound 110 km/h (DQ-260, answered by the lead)
- [#122](https://github.com/jherrodthomas/LionDriver/pull/122) FTA-FMEA map: add SG-02, SG-03, SG-05, SG-06; correct their trees (WP-A-04 v1.2)
- [#117](https://github.com/jherrodthomas/LionDriver/pull/117) System FMEA rev 0.11: cite the plant-model results as MSR evidence
- [#113](https://github.com/jherrodthomas/LionDriver/pull/113) DFA rev 0.9: shared root causes from the SW FMEA (a mode cycle clears the panda's fault reactions)
- [#103](https://github.com/jherrodthomas/LionDriver/pull/103) FMEA-MSR M3: MSR sheet in the System FMEA and DFMEA review workbooks
- [#101](https://github.com/jherrodthomas/LionDriver/pull/101) FMEA-MSR M3: Figure 4-2, the MSR overview of the System FMEA and DFMEA
- [#119](https://github.com/jherrodthomas/LionDriver/pull/119) HARA counts quoted elsewhere: eight safety goals and the new goal ASILs (after #96)
- [#118](https://github.com/jherrodthomas/LionDriver/pull/118) WP-V-03 §5.4: first simulation result recorded (synthetic, no credit); OI-7
- [#115](https://github.com/jherrodthomas/LionDriver/pull/115) Simulation track S2: WP-V-03 known scenarios as OpenSCENARIO/OpenDRIVE, replayed in esmini
- [#96](https://github.com/jherrodthomas/LionDriver/pull/96) HARA v0.4: the lead's answers applied (highway-only ODD, H-09 with SG-08, SG-02/03/06 to ASIL C)
- [#102](https://github.com/jherrodthomas/LionDriver/pull/102) DFMEA rev 0.7: move to baseline BL-005
- [#109](https://github.com/jherrodthomas/LionDriver/pull/109) Simulation track: one plant behind the interface, packaged as an FMI 2.0 FMU
- [#108](https://github.com/jherrodthomas/LionDriver/pull/108) DFA rev 0.7/0.8: insufficient initiators re-checked; DFA part of answered lead decisions
- [#107](https://github.com/jherrodthomas/LionDriver/pull/107) SG-07 tree re-based on the harness box switches; FTA-FMEA map adds SG-07 (WP-A-04 v1.1)
- [#106](https://github.com/jherrodthomas/LionDriver/pull/106) Simulation track S0: fault catalog, plant interface spec, stock PCS cases
- [#104](https://github.com/jherrodthomas/LionDriver/pull/104) Simulation track, layer 1: fault-injection plant model with the panda safety code in the loop
- [#100](https://github.com/jherrodthomas/LionDriver/pull/100) SOTIF: simulation fidelity-case plan (WP-V-02 §5.3), CARLA assessed; DQ-139 to the lead, DQ-261 queued
- [#97](https://github.com/jherrodthomas/LionDriver/pull/97) System FMEA rev 0.10: record the lead's answers DQ-022, DQ-053, DQ-060, DQ-205
- [#91](https://github.com/jherrodthomas/LionDriver/pull/91) SOTIF: apply the lead's answered decisions; queue DQ-260 (ODD speed bound)
- [#99](https://github.com/jherrodthomas/LionDriver/pull/99) FMEDA rev 0.4: sourced failure rate for the harness box switches; WP-H-03/04/05 and metric figures
- [#98](https://github.com/jherrodthomas/LionDriver/pull/98) Hardware: apply the lead's answered decisions (DQ-011, -049, -051, -063, -064, -065, -114)
- [#88](https://github.com/jherrodthomas/LionDriver/pull/88) Harness box follow-ups: DG419LE ratings (RR-2026-010 F-05) and bench procedures for VS-HW-22…24
- [#89](https://github.com/jherrodthomas/LionDriver/pull/89) FTA-FMEA map: add SG-01; correct the SG-01 tree (WP-A-04 v1.0)
- [#93](https://github.com/jherrodthomas/LionDriver/pull/93) WP-A-05 v0.4: STPA re-baselined to 1033d98; harness box re-based on RR-2026-010
- [#92](https://github.com/jherrodthomas/LionDriver/pull/92) System FMEA rev 0.9: baseline BL-005, MSR re-rated with the host supervision
- [#90](https://github.com/jherrodthomas/LionDriver/pull/90) DFA: harness-box supply and release default as dependent-failure initiators (RR-2026-010)

Older history: [all closed pull requests](https://github.com/jherrodthomas/LionDriver/pulls?q=is%3Apr+is%3Amerged+base%3Aliondriver-dev).
