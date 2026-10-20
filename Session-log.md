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

### 2026-10-20

- [#359](https://github.com/jherrodthomas/LionDriver/pull/359) WP-S-04 v0.19: FHTI and EOTI, warning paths in Figure 5-1, M-06 at 0.1 s
- [#358](https://github.com/jherrodthomas/LionDriver/pull/358) assurance: bring controlsMismatch, cruiseMismatch and SYS-040 texts up to the code
- [#356](https://github.com/jherrodthomas/LionDriver/pull/356) docs: speed planning and perception models pages with ten generated figures
- [#357](https://github.com/jherrodthomas/LionDriver/pull/357) assurance: move the selfdrived.py citations of the living documents with the code
- [#355](https://github.com/jherrodthomas/LionDriver/pull/355) docs: driving and path planning page with three generated figures
- [#354](https://github.com/jherrodthomas/LionDriver/pull/354) Gallery: re-render HE-02.1, HE-07.1 and HE-07.2 for the siren on revocation
- [#352](https://github.com/jherrodthomas/LionDriver/pull/352) Gallery: heavy-traffic, low-visibility variants of the nine edge-case scenes
- [#330](https://github.com/jherrodthomas/LionDriver/pull/330) Blender gallery: the remaining new-look clips (follow-up to #279)

### 2026-10-19

- [#351](https://github.com/jherrodthomas/LionDriver/pull/351) Lateral edge-case search: families as data, edge-case catalogue mapped to the HARA, nine scenes
- [#350](https://github.com/jherrodthomas/LionDriver/pull/350) Wiring follow-ups: Figure 2-1 probes, VS-HW-13 bus check, FMEDA wire-end IDs
- [#349](https://github.com/jherrodthomas/LionDriver/pull/349) Register: DQ-404 applied record names the code change (#345 merged)
- [#348](https://github.com/jherrodthomas/LionDriver/pull/348) HWSR-701 and FM-HAR-02: a flipped reading also swaps logical CAN buses 0 and 2
- [#345](https://github.com/jherrodthomas/LionDriver/pull/345) DQ-404: siren when the panda revokes because openpilot stopped (pins opendbc 4d1a056, panda 8a69ccf)
- [#344](https://github.com/jherrodthomas/LionDriver/pull/344) Harness and bench wiring drawings (WireViz) for 04-hardware
- [#347](https://github.com/jherrodthomas/LionDriver/pull/347) SW FMEA rev 1.7: apply DQ-403 A (#342) to SWF-067.C2, SWF-ACT-079 completed
- [#346](https://github.com/jherrodthomas/LionDriver/pull/346) Register: DQ-402 and DQ-403 applied (#342 merged)
- [#342](https://github.com/jherrodthomas/LionDriver/pull/342) DQ-403: hold a setting changed while engaged until disengagement (reference platform); DQ-402 recorded
- [#337](https://github.com/jherrodthomas/LionDriver/pull/337) Blender gallery: re-render all 90 dashboards with the look fixes
- [#341](https://github.com/jherrodthomas/LionDriver/pull/341) Decision register: DQ-404 applied (#339, TSR-516(b))
- [#340](https://github.com/jherrodthomas/LionDriver/pull/340) SOTIF: R3 stop threshold approved (DQ-262 A) in WP-V-04 and WP-V-02
- [#338](https://github.com/jherrodthomas/LionDriver/pull/338) Decision register: batch 13 answered (all five, recommended options)
- [#336](https://github.com/jherrodthomas/LionDriver/pull/336) Workbook viewer for every assurance workbook; decision register batch 12 answered, batch 13 opened
- [#335](https://github.com/jherrodthomas/LionDriver/pull/335) CI: backfill the 24 LFS objects the upstream store lost
- [#334](https://github.com/jherrodthomas/LionDriver/pull/334) WP-A-02 v0.11: generate Figure 3-1 (FFI interference map) and check it in CI
- [#333](https://github.com/jherrodthomas/LionDriver/pull/333) WP-A-04 v1.14: close the opendbc ramp-down residual of MCS-07.10 (BE-7.13)
- [#329](https://github.com/jherrodthomas/LionDriver/pull/329) Trace Figure 5 fits its last column; state charts get descriptive alt text
- [#328](https://github.com/jherrodthomas/LionDriver/pull/328) Every check was green on 724b6f61b. f32d4f85d only adds liondriver-dev's later commits (#326 and the folder index), none of which touch this PR's files. vehicle_figures.py --check, fig_sim_readme/fig_sim_plots --check, and the link and table checks pass locally on f32d4f85d. Pins are unchanged.
- [#327](https://github.com/jherrodthomas/LionDriver/pull/327) Folder index: wrap a long subtitle so it stays inside the 640 px figure
- [#326](https://github.com/jherrodthomas/LionDriver/pull/326) Simulation: the failure search and the reachability bound as loops
- [#325](https://github.com/jherrodthomas/LionDriver/pull/325) CI: fail a change that moves the opendbc or panda pin without a change record (WP-P-07 TL-47)
- [#324](https://github.com/jherrodthomas/LionDriver/pull/324) CI: run the opendbc Toyota car tests by name in the unit-tests job (pin-e233362 OI-5)
- [#323](https://github.com/jherrodthomas/LionDriver/pull/323) Every check was green on c442fdf25, including the new top-view step in "simulation known scenarios" and the five scons jobs. 70adda305 adds only liondriver-dev's TARA and HATARA commits, none of which touch this PR's files. fig_sim_ks.py --check, its test, the sim checks and the repo-wide checks pass locally on 70adda305. The README-visuals session approved the look and did the final render check against the pinned Kenney sprites (CC0). Pins are unchanged.
- [#321](https://github.com/jherrodthomas/LionDriver/pull/321) WP-C-09 v0.8: DS-13 (H-07) and DS-14 (H-09) reached by TS-04; HATARA IX-11 closed
- [#322](https://github.com/jherrodthomas/LionDriver/pull/322) Every check was green on 4169c8b47, including the five scons jobs; the "comment" job was cancelled and only posts the process-replay report. 5007650cd adds only liondriver-dev's later commits (HARA, FMEA cards, assurance.yaml), none of which touch this PR's assurance/sim files. The sim, link, table, trace and process-model checks pass locally on 5007650cd. Pins are unchanged.
- [#320](https://github.com/jherrodthomas/LionDriver/pull/320) SOTIF: off-highway situations OS-19…OS-21 in WP-C-05, DQ-213 A in WP-C-06
- [#300](https://github.com/jherrodthomas/LionDriver/pull/300) Merged at the lead's request ("merge #300 when green"). Every check was green on 8bba7c52b, including the five scons jobs now that the LFS store is back. befc0caa5 only adds liondriver-dev's #297 and #316, which touch the FMEA, TARA and field-monitoring docs; none of them overlaps this PR's assurance/sim files. The repo-wide checks (links, tables, trace, process model) and the sim checks pass locally on befc0caa5. Pins are unchanged: opendbc e233362, panda bf8102a.
- [#311](https://github.com/jherrodthomas/LionDriver/pull/311) Pin opendbc e233362: final ACCEL_CMD rate limit, no positive command during stock AEB (OI-15, SWSR-713h)
- [#279](https://github.com/jherrodthomas/LionDriver/pull/279) Blender gallery: re-render all 90 dashboards and 16 clips with the CC0 assets and the Corolla mesh
- [#308](https://github.com/jherrodthomas/LionDriver/pull/308) WP-A-04 v1.13: stock-AEB stand-down implemented (DQ-300 A, #292)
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

Older history: [all closed pull requests](https://github.com/jherrodthomas/LionDriver/pulls?q=is%3Apr+is%3Amerged+base%3Aliondriver-dev).
