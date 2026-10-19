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

### 2026-10-19

- [#299](https://github.com/jherrodthomas/LionDriver/pull/299) Merged under DQ-401 A: documentation-only change (WP-V-02 v0.13, KS-27 in scenario family SF-3). Every own check is green (static analysis, build docs, trace and link, living safety case, sysml, simulation, pages). The only red jobs are the five scons jobs, which failed in op.sh setup on the upstream Hugging Face git-lfs 404 before any test ran.
- [#292](https://github.com/jherrodthomas/LionDriver/pull/292) Merged at the lead's request (2026-10-19). Every check that ran is green on ed7c1b4: static analysis (ty), build docs, trace and link checks, living safety case, sysml, the simulation jobs and pages. The five scons jobs (build release, build macOS, unit tests, process replay, UI report) failed in op.sh setup on the upstream Hugging Face git-lfs 404 before any test ran, as on liondriver-dev. test_stock_aeb.py ran locally only (4 of 4 pass).
- [#298](https://github.com/jherrodthomas/LionDriver/pull/298) Merged under DQ-401 A. Simulation files only (assurance/sim). Every check of this PR's content passes: simulation known scenarios (KS-27 replay, 18 checks), plant model, L2 column, trace and links, living safety case, sysml, docs, pages, static analysis, Octave. The five scons jobs fail in setup on the Hugging Face LFS 404, as on liondriver-dev.
- [#294](https://github.com/jherrodthomas/LionDriver/pull/294) Merged under DQ-401 A, at the lead's request to merge once CI is green. Documents and assurance/ tooling only. Every check of this PR's own content passes: trace and links, living safety case, sysml, docs, pages, static analysis, the simulation jobs (known scenarios with KS-27 accounted for, plant model, L2 column) and Octave. The only red jobs are the five scons jobs (unit tests, build release, build macOS, process replay, UI report). They fail in setup on the Hugging Face LFS 404 for the 26 missing upstream objects, as on liondriver-dev.
- [#287](https://github.com/jherrodthomas/LionDriver/pull/287) Merged at the lead's request (2026-10-19). Every check that ran is green: static analysis (ty), build docs, trace and link checks, living safety case, sysml, the simulation jobs, SM-TOY-AUTH and pages. The five scons jobs (build release, build macOS, unit tests, process replay, UI report) failed in op.sh setup on the upstream Hugging Face git-lfs 404 before any test ran, as on liondriver-dev. So the new selfdrived tests and process replay have not run in CI; they ran locally (22 of 24 pass; the 2 that need the compiled Params library fail the same way without the change).
- [#286](https://github.com/jherrodthomas/LionDriver/pull/286) SOTIF modification cards: Figures 3-1 and 3-2 of WP-C-07, one card per FM
- [#274](https://github.com/jherrodthomas/LionDriver/pull/274) FSC FTTI scene cards: Figures 8-1 to 8-3, one card per safety goal
- [#285](https://github.com/jherrodthomas/LionDriver/pull/285) Merged under DQ-401 A: documentation-only change (trace Figure 9 embedded in assurance/README and wiki/For-the-assessor). Every own check is green (static analysis, build docs, trace and link, living safety case, sysml, simulation, pages). The only red jobs are the five scons jobs, which failed in op.sh setup on the upstream Hugging Face git-lfs 404 before any test ran.
- [#284](https://github.com/jherrodthomas/LionDriver/pull/284) Merged under DQ-401 A: documentation and assurance-tooling change (README figure embeds; fta_diagrams, gsn_diagrams and gallery generators). Every own check is green, including fta_diagrams --check (trace and link checks) and gsn_diagrams --check (living safety case), static analysis, build docs, sysml, simulation, SM-TOY-AUTH, pages and snapshot. The only red jobs are the five scons jobs, which failed in op.sh setup on the upstream Hugging Face git-lfs 404 before any test ran.
- [#283](https://github.com/jherrodthomas/LionDriver/pull/283) Merged under DQ-401 A: documentation and assurance-tooling change (lifecycle figure, its generator and test, CI run line). Every own check is green (static analysis, build docs, trace and link, living safety case, sysml, simulation, pages). The only red jobs are the five scons jobs, which failed in op.sh setup on the upstream Hugging Face git-lfs 404 before any test ran.
- [#281](https://github.com/jherrodthomas/LionDriver/pull/281) Merged under DQ-401 A: documentation and assurance-tooling change (figures, their generator and test, CI run line). Every own check is green (static analysis, build docs, trace and link, living safety case, sysml, simulation, pages). The only red jobs are the five scons jobs, which failed in op.sh setup on the upstream Hugging Face git-lfs 404 before any test ran.
- [#282](https://github.com/jherrodthomas/LionDriver/pull/282) Merged under DQ-401 A: documentation-only change. Every own check is green (static analysis, build docs, trace and link, living safety case, sysml, simulation, pages, snapshot). The only red jobs are the five scons jobs (unit tests, build release, build macOS, Create UI Report, process replay), which failed in op.sh setup on the upstream Hugging Face git-lfs 404 before any test ran.
- [#276](https://github.com/jherrodthomas/LionDriver/pull/276) Merged under DQ-401 A. All assurance, trace, case, sim, lint and docs checks pass. Only the five scons jobs are red, on the upstream LFS 404.
- [#280](https://github.com/jherrodthomas/LionDriver/pull/280) Merged under DQ-401 A (lead, 2026-10-19). Static analysis and build docs pass. The five scons jobs are red only because 26 objects are missing from the upstream LFS store.
- [#272](https://github.com/jherrodthomas/LionDriver/pull/272) Wiki: a page for the assessor

### 2026-10-18

- [#275](https://github.com/jherrodthomas/LionDriver/pull/275) SW FMEA: HZ-006 effects on SWF-055 and SWF-089 (FTA BE-1.25, SG-04)
- [#273](https://github.com/jherrodthomas/LionDriver/pull/273) WP-C-04 v0.13: §8 RX-loss and SoC-command-loss rows match the reference build
- [#266](https://github.com/jherrodthomas/LionDriver/pull/266) SOTIF: apply DQ-096 B and DQ-108 A; propose the R3 stop threshold (DQ-262 queued)
- [#268](https://github.com/jherrodthomas/LionDriver/pull/268) TARA threat scene cards: Figures 9-2 and 9-3, one card per threat scenario
- [#262](https://github.com/jherrodthomas/LionDriver/pull/262) WP-A-04 v1.12: SG-03 G3.3 for HE-03.7 (DQ-364 A); BE-1.25 in SG-03 G3.3.1 and SG-04 G4.6.1
- [#269](https://github.com/jherrodthomas/LionDriver/pull/269) Apply DQ-085 B: no spare units; VS-FI-07 on the reference device, TC-05 without destructive steps
- [#265](https://github.com/jherrodthomas/LionDriver/pull/265) WP-C-08 v0.7: controllability pass criteria drafted for the lead's approval (DQ-034 A)
- [#270](https://github.com/jherrodthomas/LionDriver/pull/270) WP-C-10 v0.3: CSG-05 also addresses TS-14 (OI-8 for the CAL)
- [#271](https://github.com/jherrodthomas/LionDriver/pull/271) Wiki: the Session log shows the most recent 120 merges, and says so
- [#267](https://github.com/jherrodthomas/LionDriver/pull/267) RT-3: AIAG-VDA handbook MSR AP table for S 9–10 (DQ-207 A); re-rate MSR rows
- [#263](https://github.com/jherrodthomas/LionDriver/pull/263) HARA README: a ribbon to move between the guide-word sheets
- [#261](https://github.com/jherrodthomas/LionDriver/pull/261) WP-H-07 v0.4: close OI-6 (residual risks recorded as R-30 and DF-42)
- [#264](https://github.com/jherrodthomas/LionDriver/pull/264) Decisions: record batch 11, apply four answers, open batch 12
- [#243](https://github.com/jherrodthomas/LionDriver/pull/243) Wiki: check the pages on every pull request and sync on every merge
- [#260](https://github.com/jherrodthomas/LionDriver/pull/260) STPA scene cards: Figures 4-2 to 4-4, one sheet per controller
- [#257](https://github.com/jherrodthomas/LionDriver/pull/257) Decisions: record batch 10, apply the management answers, open batch 11
- [#259](https://github.com/jherrodthomas/LionDriver/pull/259) WP-A-04 v1.11: apply the lead's FTA answers of 2026-10-18 (DQ-360, DQ-361, DQ-362, DQ-300 A)
- [#258](https://github.com/jherrodthomas/LionDriver/pull/258) FMEA-MSR: apply DQ-206 A (closing a cause needs measured timing inside the FTTI)
- [#256](https://github.com/jherrodthomas/LionDriver/pull/256) Hardware: apply DQ-066 A, DQ-068 A, DQ-069 B, DQ-078 A, DQ-211 C
- [#255](https://github.com/jherrodthomas/LionDriver/pull/255) SOTIF: apply DQ-057 A, release confidence one-sided 95 %
- [#254](https://github.com/jherrodthomas/LionDriver/pull/254) Apply DQ-206 A (measured timing closes an FMEA cause) and DQ-082 B (refused request ignored)
- [#253](https://github.com/jherrodthomas/LionDriver/pull/253) Decision register: DQ-037, DQ-364, DQ-369 applied
- [#252](https://github.com/jherrodthomas/LionDriver/pull/252) HARA v0.5: HE-03.7 (DQ-364 A), ratings per vehicle family (DQ-369 A), engagement speed floor (DQ-280 A)
- [#251](https://github.com/jherrodthomas/LionDriver/pull/251) SOTIF: DQ-361 A in WP-C-05/06; SH-08 analysed (FI-23, TC-34); TC-33 row SH-06 only
- [#248](https://github.com/jherrodthomas/LionDriver/pull/248) Apply the lead's schedule, ASPICE, G1-scope and mission-profile answers
- [#250](https://github.com/jherrodthomas/LionDriver/pull/250) Apply lead answers of 2026-10-18: DQ-300, DQ-360, DQ-221, DQ-280 (all A)
- [#249](https://github.com/jherrodthomas/LionDriver/pull/249) FMEDA rev 0.5: reuse SG-001/SG-009 rows for SG-02, SG-03, SG-05, SG-06 (DQ-362 A)
- [#247](https://github.com/jherrodthomas/LionDriver/pull/247) WP-A-05 v0.11: DQ-280 A, off a highway the item refuses to engage
- [#246](https://github.com/jherrodthomas/LionDriver/pull/246) System FMEA rev 0.29: SFM-ACT-020 open per DQ-300 A (stand down during stock AEB)
- [#245](https://github.com/jherrodthomas/LionDriver/pull/245) Decision register: record batch 9 answers, open batch 10
- [#244](https://github.com/jherrodthomas/LionDriver/pull/244) Guide-word scenes for every HARA function, and SOTIF scenes per hazard
- [#242](https://github.com/jherrodthomas/LionDriver/pull/242) Guide-word scenes: looping animation, labelled function axis
- [#241](https://github.com/jherrodthomas/LionDriver/pull/241) HARA guide-word scenes: one card per guide word for F-01, generated
- [#240](https://github.com/jherrodthomas/LionDriver/pull/240) Hazard scenes: scanned CC0 plants, verge grass and urban street furniture
- [#124](https://github.com/jherrodthomas/LionDriver/pull/124) Simulation S4: MetaDrive bridge as the reference Corolla, panda safety in the loop, CI re-enabled
- [#239](https://github.com/jherrodthomas/LionDriver/pull/239) Sim README §1.1: how to read a scene dashboard
- [#237](https://github.com/jherrodthomas/LionDriver/pull/237) Apply the management answers DQ-016, DQ-035, DQ-074, DQ-111, DQ-113
- [#238](https://github.com/jherrodthomas/LionDriver/pull/238) Sim README: tag the out-of-ODD scenes in the 3D compilation
- [#236](https://github.com/jherrodthomas/LionDriver/pull/236) Sim README: looping 3D compilation of the three Blender clips
- [#235](https://github.com/jherrodthomas/LionDriver/pull/235) Scene library: dikhololo_night for the night sky (follow-up to #232)
- [#234](https://github.com/jherrodthomas/LionDriver/pull/234) README: link the simulation track and its ASIL C loops
- [#232](https://github.com/jherrodthomas/LionDriver/pull/232) Blender HE scenes: scene library (environments, conditions, traffic, CC0 assets) and condition variants
- [#233](https://github.com/jherrodthomas/LionDriver/pull/233) Sim README §3.7: loop diagram and animation for each ASIL C hazardous event the plant runs
- [#231](https://github.com/jherrodthomas/LionDriver/pull/231) Sim README: hero strip, a figure per section, renders and dashboards embedded
- [#230](https://github.com/jherrodthomas/LionDriver/pull/230) Simulation: 3D Blender scenes and dashboards for every hazardous event and SOTIF hazard

### 2026-10-17

- [#229](https://github.com/jherrodthomas/LionDriver/pull/229) Decision register: platform follow-on questions DQ-369 and DQ-370
- [#227](https://github.com/jherrodthomas/LionDriver/pull/227) sim: Corolla E210 for MetaDrive: Blender export script, vehicle class, bridge hook (unrun)
- [#224](https://github.com/jherrodthomas/LionDriver/pull/224) sim: Corolla E210 3D-model note for layer 3, and DQ-368
- [#228](https://github.com/jherrodthomas/LionDriver/pull/228) Sim: retire the Julia reachability pilot, keep the bound in numpy
- [#226](https://github.com/jherrodthomas/LionDriver/pull/226) Wiki infographic: say what the b2b workflow does in plain words
- [#225](https://github.com/jherrodthomas/LionDriver/pull/225) WP-A-04 v1.10: EPS-fault siren persistence 0.7 s in the fault trees (DQ-048)
- [#223](https://github.com/jherrodthomas/LionDriver/pull/223) Wiki: two infographics rendered from the records at every sync
- [#222](https://github.com/jherrodthomas/LionDriver/pull/222) Wiki: figures on eight pages, embedded from the repository; two flows as Mermaid
- [#221](https://github.com/jherrodthomas/LionDriver/pull/221) TSR-634: wheel-touch reminders also bounded by distance driven (SWSR-634)
- [#220](https://github.com/jherrodthomas/LionDriver/pull/220) WP-M-01 v0.7: §3.1 records why the Corolla E210 is the reference configuration; wiki cites it
- [#219](https://github.com/jherrodthomas/LionDriver/pull/219) README: link the wiki from the navigation line and the Contributing table
- [#216](https://github.com/jherrodthomas/LionDriver/pull/216) DFMEA rev 0.8: EPS-fault siren persistence 0.7 s (DQ-048)
- [#218](https://github.com/jherrodthomas/LionDriver/pull/218) TSR-634 and WP-A-05 LS-09 / OI-6 point to the WP-C-08 §5.4 speed table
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

Older history: [all closed pull requests](https://github.com/jherrodthomas/LionDriver/pulls?q=is%3Apr+is%3Amerged+base%3Aliondriver-dev).
