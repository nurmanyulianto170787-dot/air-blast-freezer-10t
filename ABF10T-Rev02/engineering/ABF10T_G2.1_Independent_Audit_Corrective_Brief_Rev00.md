# ABF-10T ENGINEERING STUDIO — G2.1 CORRECTIVE IMPLEMENTATION BRIEF

| Document control | Value |
|---|---|
| Document ID | ABF10T-DEV-BRF-003 |
| Brief revision | Rev00 |
| Date | 12 December 2026 |
| Target | Google AI Studio Build — existing ABF-10T Engineering Studio |
| Parent specification | ABF10T_Implementation_Brief_Rev02.md (ABF10T-DEV-BRF-002) |
| Source implementation baseline | abf-10t-engineering-studio (2).zip |
| Engineering baseline | Rev01.1 SIM-FROZEN |
| Software milestone | Rev02 / Gate G2.1 |
| Release status | CORRECTIVE ACTION / FOR REVIEW |
| Required marking | SIMULATION ONLY — NOT FOR CONSTRUCTION |

## 0. EXECUTION DIRECTIVE — READ FIRST

Act as the engineering software development team responsible for closing the independent audit findings of the existing ABF-10T Engineering Studio. Perform actual source-code changes, generate deliverables, execute tests and retain evidence. Do not merely produce a development plan or change UI labels.

This is a corrective addendum to the Master Implementation Brief Rev02, not a replacement for the complete G0–G8 roadmap. Where gate sequencing differs, this addendum governs: **reopen G2 as G2.1 and place G3 on HOLD**. Do not expand the flawed Fan A pattern to other circuits until G2.1 passes review. Preserve the rest of the application and existing functional features.

The owner is acting as drafter/project coordinator. The engineering development team shall supply complete, defensible engineering data for the fictional case study, including clearly identified SIM assumptions where necessary; the drafter shall not be expected to invent missing connections while generating drawings. Do not claim real-world safety validation, verified OEM pinouts or construction readiness from fictional data. Do not provide a real panel commissioning approval.

Follow **SOP First → Data First → Engine First → Evidence First**. A drawing is a representation of approved/versioned engineering data. The solver, drawings, wire schedules, physical views and BIM must share that data. A test is PASS only if executed and supported by evidence; a screenshot, UI badge or generated assertion is not enough.

Keep React/TypeScript/Vite/Three.js, existing navigation, 13 parent drawing IDs, engineering tags, functional export workflows, and accepted QA dispositions. Refactor incrementally. Do not rebuild the app or prioritize cosmetic changes. Do not use LLM-generated runtime guesses for pin assignments, connection routing or engineering calculations.

## 1. AUTHORITY, STARTING POINT AND REOPENED GATES

Read the actual current source and these project documents (use available uploaded copies if repository access fails):

- Master Implementation Brief Rev02 and SOP-ENG-DRF-001 Master Drafting Standard Rev00 (FOR REVIEW); SOP-ENG-DRF-002 if present.
- Project repository: https://github.com/nurmanyulianto170787-dot/air-blast-freezer-10t — Design Freeze, EL003 Panel Assembly Brief, Shop Drawing BIM Gap Map, Simulator Requirements FAT, drawing addendum and QA review records.
- `engineering/implementation-status.md`, `engineering/decision-register.md`, `engineering/data-dictionary.md` and `qa/*.json` in the current source.
- Existing symbol and device libraries, actual terminal model evidence and owner reference drawing(s), including ATS-AMF example where available. Use reference images for drafting conventions, not for copying unrelated circuit connections.

Apply the source priority of the parent brief. Report missing documents explicitly; do not invent vendor references. Do not alter engineering constants without an approved recorded SIM engineering change. Preserve historical versus reconciled loads (167.236/118.236 kW historical; 167.473/118.473 kW reconciled), 553 W lighting and ELQA-01 CLOSED WITH ACCEPTED DEVIATION, and distinct catwalk deck +4.250 m and glazing +4.150 m. Recheck D01–D06/P01–P05 against evidence; do not assume all are closed because a decision register exists.

### 1.1 Reported source baseline

The current implementation status records snapshot `SNAP-ABF-10T-REV02-FNV1A-073FE4EA`, 27 equipment instances, 100 terminals, 57 physical wires, 41 conductive elements, 79 atomic I/O entries, 13 drawing entries, 82 spatial objects and 25 QTO items. These are starting counts, not targets to freeze if an engineering correction legitimately adds or removes records.

The current report claims G0–G2 PASS, 10/10 unit tests and 10/10 virtual FAT, with 42 rendered wires. The preceding independent review reproduced the 10 unit tests but identified additional negative cases that were not covered. Full independent FAT rerun, frontend build and inspection of actual PDF/GLB exports were not completed in that review. Treat earlier reports as historical evidence, not proof of the corrected revision.

| Gate | Required current disposition |
|---|---|
| G0 — Baseline/reconciliation | RECHECK: preserve valid prior decisions and test harness |
| G1 — Canonical data | REOPEN affected integrity and hash checks |
| G2 — Fan A pilot | REOPEN; prior PASS historical only |
| G2.1 — Independent corrective action | ACTIVE; NCR-001 through NCR-004 open |
| G3 — Complete MCC-01 / PLC | HOLD pending G2.1 closure and review |
| G4–G8 | PENDING under parent specification |

### 1.2 Source action map

| Source file | Required corrective focus |
|---|---|
| `src/data/engineering/snapshotSchema.ts` | Model explicit supply, load, switching mechanism, terminal, dependency and content-hash contracts |
| `src/data/engineering/fanAPilotNetlist.ts` | Complete and reconcile physical loop, internal device behavior, pin maps, sources/returns and external boundary |
| `src/data/libraries/deviceModels.ts` | Separate OEM verified evidence and SIM models; physical terminal orientation, internal functional mapping |
| `src/data/engineering/canonicalSnapshot.ts` | Full canonical payload and deterministic hash; remove partial field selection |
| `src/engine/electrical/graphSolver.ts` | Replace coil and safety shortcuts with topology-derived state; invalid-state and fault handling |
| `src/engine/drawing/fanASchematicBuilder.ts` | Complete IEC multi-sheet rendering; actual geometry and full coverage validation |
| `src/engine/qa/snapshotValidator.ts` | Referential integrity, coverage scope, pin compatibility, dependencies and mutation checks |
| `src/engine/simEngine.ts` | Use authoritative graph result for Fan A actual actuator, feedback and plant behavior; avoid stale/cached fallback |
| `src/components/SimulatorStudioView.tsx` | Consistent state inspection, measurement quality, fault and trace UI |
| `src/utils/a3SheetsElecIec.ts`, drawing/export adapters | Publish corrected pilot in actual EL-003 workflow; mark legacy unverified sheets explicitly; remove static PASS for affected scope |
| `src/tests/runAllTests.ts`, `runFatTests.ts`, `runQaGate.ts` | Preserve original tests; add independent corrective tests and real artifact gates |

## 2. NCR REGISTER — REPRODUCIBLE FAILURE BASELINE

Before fixing, reproduce these reported cases on the current snapshot. Save failing traces and counts. If any result differs, record the actual result, source hash and reason; do not fabricate a failure. Then retain the reproduction as a regression fixture.

| NCR | Severity | Reported finding | Required closure |
|---|---|---|---|
| NCR-001 | CRITICAL | Opening ELM-PB-ESTOP, ELM-K1-COIL, ELM-KAFA-COIL or ELM-KMFA-COIL individually leaves Fan A RUN | Every modeled fault affects its relevant physical element, dependent contacts and actual load as defined by engineering |
| NCR-002 | MAJOR | 57 canonical wires, only 42 rendered; 15 absent (73.7% coverage) | 100% of approved pilot-scope wires accounted for by actual multi-sheet drawing and schedules |
| NCR-003 | MAJOR | Deleting WIR-F3A-IN from render metadata still yields PASS | Independent bidirectional set/geometry validation rejects missing, duplicate, invalid or stale output |
| NCR-004 | MAJOR | Mutating a conductive element default state leaves FNV1A-073FE4EA unchanged | Full authoritative engineering content hash, dependency tracking and stale-output rejection |

Source inspection confirms the corresponding structural problems: `graphSolver.ts` computes `k1EstopLoopOk` with named wire/marker conditions and calculates `nextK1`, `nextKaFa`, `nextKmFa` from terminal potentials without consistently considering coil-element integrity; the current drawing validator loops over supplied metadata and checks only five mandatory wires; `computeSnapshotHash` selects a subset of terminals/wires/I/O/refrigeration fields. Correct the architecture, not just these four examples.

## 3. G2.1-A — PHYSICAL ENGINEERING DATA RECONCILIATION

Before generating any revised drawing, issue an engineering decision record defining the complete pilot boundary: incoming AC source, PE/N, PSU/UPS, 24 VDC distribution, PLC power and common, safety relay and channel, trapped-person interface, interface relay, 230 VAC control branch, interlocks, overload, contactor, motor power and feedback paths. Review the existing netlist and all 57 wires. Include dependencies outside the immediate motor loop where required to make its supply, command and feedback understandable.

Maintain existing tags and markers where valid (`CMD-FAN-A`, `%QX0.3`, `KA-FA`, `X4:6`, `FA-1`, `KM-FAN-A`, `FB-FAN-A`, `%IX0.10`). Confirm aliases against real canonical terminal IDs. Resolve `PERM:FANA` if present as an explicit connection or defined derived logical state, not a free-floating potential label. Separate a logical signal name, net ID, individual wire ID, cable ID and core ID. Never put several physical wires in one wire record.

### 3.1 Device and physical connection contracts

For each device within scope, provide:

- Device instance ID, full tag, model/SKU or SIM model ID, revision, location, source authority, applicable data source and explicit evidence status.
- Physical terminal ID, OEM marking or clearly marked SIM marking, connector identity, orientation, row/order, terminal side, voltage domain, electrical role and connection limits. Distinguish real connection-side geometry from symbol anchors.
- Functional internal elements (coil, contact, mechanism, bridge, protective element, supply conversion, load, safety-channel behavior), unique element ID, referenced terminal IDs, normal state, rated domain and dependency on an owning mechanism.
- Actual conductor endpoints, wire ID and markers at both ends, color, cross-section, net, cable/core where applicable, drawing/grid references, source and scope. Include terminal block bridge/jumper links and shared supply/return branches. Represent PE/shield separately.
- I/O ownership, terminal and common, channel/address, signal quality, field feedback, and documented external or simulated boundaries.

Current provisional PSU, safety relay, KA-FA relay socket, KM-FAN-A contactor, FR-FAN-A overload and their pinouts remain `SIM_PROVISIONAL` unless actual applicable evidence justifies a status change. Preserve `HOLD_VENDOR_OEM` boundaries. Explicitly identify the single-channel simulated safety representation and reserved channel in the current data; do not advertise certified redundancy or a safety integrity level. If an external interface is only a stimulus in this pilot (e.g. defrost or trapped-person mechanism), label it as such, specify ownership and model the required interaction without falsely claiming its full circuit has been implemented.

### 3.2 Data integrity exit

All scoped terminals, elements, device models, cable cores, nets, I/O references and wire endpoints must resolve. Reject duplicate IDs, orphan endpoints, invalid terminal ownership/domain, unintended net bridges, inconsistent cable/core endpoints, incompatible coil models and unresolved required dependencies. Produce a revisioned pilot scope manifest and expected connectivity fixture reviewed separately from the renderer. Preserve a baseline-to-corrected wire ID mapping if engineering changes the count. Never delete an inconvenient wire solely to get coverage to 100%.

## 4. G2.1-B — NCR-001: GRAPH SOLVER CORRECTION

### 4.1 Architecture

Implement a deterministic discrete electrical connectivity solver appropriate to this SIM case study, not an analog SPICE/protection-coordination solver. Use canonical terminals as nodes; wires, terminal bridges and enabled ideal switching elements form conductive edges. Coils, motor loads and supply converters are functional elements, **not zero-resistance links across their terminals**. Separate source/reference potentials from inferred node states and load states.

Use model-defined device dependencies, not a global chain of `if (tag === ...)` for operating physics. Existing Fan A compatibility output fields may be retained as adapters derived from the generic result. Device IDs can be used for lookup/diagnostic presentation, but not to bypass topology.

For each solve step:

1. Validate snapshot identity, fault inputs and all modeled dependencies. Separate external commands/stimuli from actual electrical states.
2. Apply physical wire, terminal/bridge and element faults to the relevant canonical records. Resolve conflicting fault inputs deterministically or reject them as invalid; never silently prefer whichever branch was coded first.
3. Determine source availability from the modeled supply boundary and conversion behavior. Explicitly define AC supply, UPS and PSU failure semantics. Preserve return references and approved bonding; do not treat N, DC 0 V and PE as universally interchangeable.
4. Propagate valid source potentials along active edges. Detect incompatible-source conflicts, invalid domains and floating components; retain source/path evidence. Do not overwrite conflicts with whichever source is visited first.
5. Evaluate functional elements using their actual terminal potentials, rated model, element integrity, and any valid required safety-channel continuity/reset state. A voltage across an open coil is not proof that the coil is energized.
6. Update dependent contacts, interlocks, feedback and protective state. Repeat with bounded deterministic iteration until stable. Detect oscillation, contradictory states and non-convergence; report INVALID/UNRESOLVED, not normal RUN or PASS.
7. Evaluate actual motor supply, phase availability, mechanism, protection and feedback. Distinguish powered phases, modeled running state, partial phase fault and contactor coil state. Apply stated load-current assumptions only within model scope.
8. Publish a coherent solution: snapshot/hash, convergence and quality, terminal potentials, component and contact states, active edges, diagnostics, current/power model and trace. No mixture of pre-update nodes with post-update coil state.

### 4.2 Four mandatory reproduced faults

| Test | Injection (independent normal-running fixture) | Required evidence |
|---|---|---|
| G21-E01 | Open `ELM-PB-ESTOP` | Physical channel continuity fails although button command itself is unchanged; K1 loses permissive; normal Fan A power path drops |
| G21-E02 | Open `ELM-K1-COIL` | K1 coil fails even with valid supply at its terminals; healthy linked contacts respond; Fan A stops through modeled path |
| G21-E03 | Open `ELM-KAFA-COIL` | PLC command remains ON; actual relay coil does not energize; healthy relay contact opens; Fan A loses control |
| G21-E04 | Open `ELM-KMFA-COIL` | Valid upstream command can remain; contactor mechanism fails to energize; healthy main contacts open; Fan A loses normal power and feedback responds |

Use actual model normal/contact states; do not hardcode motor OFF for these four IDs. Run them individually from healthy conditions with no other injected failure. Add a new SIM relay/coil instance fixture using different IDs to demonstrate generic behavior. Do not rewrite test expectations to accommodate a defective implementation.

### 4.3 Extended fault, safety and recovery tests

- Sweep all scoped physical wires and supported elements (one at a time) against an independently defined expected-impact table. Include supply, return, power, bridge, feedback and protective/PE-only cases. Not every broken wire necessarily stops a motor: distinguish lost feedback, lost protection indication and load loss. Report unsupported/out-of-scope cases explicitly, never as PASS.
- Model open/stuck contacts independently from coil state. A welded contact may remain closed despite coil dropout; the solver must expose the resulting electrical hazard/mismatch under the modeled topology rather than force a fictional safe result. Test isolated and combined faults and distinguish requested safe state from actual state. Do not claim physical fail-safe certification.
- Test AC failure, PSU/UPS failure, PLC power/common loss, overload trip, defrost lock, trapped-person stimulus, safety channel failure and recovery. Independent hardwired behavior must not depend on waiting for a PLC scan; preserve the approved cause-effect and reset conditions. Reject reset while the cause remains active. Separate alarm operation from fan state.
- Test shorts/incompatible sources, invalid terminals, contradictory fault flags and oscillating feedback fixture. Propagate invalid solver quality into UI, FAT and plant interface. Do not falsely report an invalid electrical model as normal stopped or running. Keep last valid result only if explicitly displayed as historical/stale.
- Test command/coil/contact/power/feedback disagreement with first-out chronology and source trace. Show the evidence available to diagnose the fault; distinguish actual diagnosis from the known injected fault ID.

### 4.4 Virtual multimeter and runtime integration

Retain valid nominal AC L–N, L–L, DC and same-net readings. Report null plus explicit quality for unknown terminals, floating nodes, domain mismatch, conflicts, invalid solver state and unsupported measurements. Use phase-aware AC differential calculation with documented nominal 400/230 V rounding. Do not report a floating terminal as valid zero. Distinguish zero potential from absence of source reference. Continuity mode is a virtual de-energized test only; refuse live/unknown/invalid test state and document ideal connectivity limitations.

Trace terminal selection to canonical ID and the appropriate drawing and physical view. Display PLC command, coil voltage, coil integrity, mechanism/contact state, motor supply/actual status and feedback separately. Ensure `simEngine.ts` consumes the corrected graph result for Fan A; test the actual integrated plant/UI path rather than only direct calls to `solveElectricalGraph`. Keep other not-yet-migrated circuits explicitly labeled legacy/SIM scope. Never silently fall back to old hardcoded Fan A evaluation or reuse a graph solution after changed inputs or snapshot.

## 5. G2.1-C — NCR-002: COMPLETE FAN A IEC AND PHYSICAL DRAWING PACKAGE

### 5.1 Output hierarchy

Produce a coordinated pilot sub-package of EL-003, preserving the parent drawing register. The exact sub-sheet IDs may be adapted to the existing S01–S10 scheme; document the cross-reference map and avoid duplicate IDs. Do not claim the whole MCC-01 is complete. Use A3 landscape and additional pages where required, according to the governing drawing SOP. Schematic diagrams are NTS where appropriate; physical assembly drawings have meaningful dimensions/scale and datum.

| Functional sheet/record | Required output |
|---|---|
| Index/legend | Sheet list, full tags, symbol/terminal conventions, reference state, snapshot ID, revision, SIM status and pilot boundary |
| Power multi-line | Actual phase paths, protection, main contacts, overload, terminals, motor and PE; no grouped phase wire ID |
| Control distribution | PSU/UPS, AC control branch, 24 VDC distribution, PLC power/common, N/0 V/PE, branching/return |
| Safety/interlocks | Model-defined safety channel, reset/monitoring, trapped-person boundary and defrost/overload interfaces; clear difference between actual circuit and SIM stimulus |
| Fan A control | PLC output, KA-FA, controlled contact, terminal/marker, permissive path, KM-FAN-A coil and return |
| Feedback / PLC I/O | Auxiliary contacts, feedback supplies/returns, common, PLC module terminals and addresses |
| Physical terminal plan | Connection-side views, physical orientation, terminal numbering/order, internal/field sides, bridges, markers and cable cores |
| Panel assembly pilot | Dimensioned mounting position, backplate/rail/duct, clearance, device access and wiring routes for modeled pilot equipment; clearly identify SIM geometry |
| Wire list, cable/core list, terminal plan, BOM and I/O map | Exportable records with exact IDs, both endpoints, marker, sheet/grid, source revision and relevant test references |
| Interactive 3D pilot inspection | Open/inspect modeled panel and components, select actual terminal/wire IDs and display synchronized graph state; mark unmodeled equipment explicitly |

### 5.2 Logical IEC schematic versus physical representation

Use the existing versioned IEC symbol library and extend it only with reviewed symbol variants. Apply IEC 60617/IEC 61082-1 as the project's stated drafting basis; do not claim certification from use of those references. The logical schematic must show coils, NO/NC contacts, protection, terminals, functional internal elements and meaningful cross-references, not only device rectangles with numbered pins. Maintain coil-to-contact references and correct reference state. A separate physical view must show the selected SIM/OEM device connection-side arrangement and terminal markers. Generic device cards may supplement inspection but are not a substitute for either deliverable.

Implement deterministic placement and orthogonal routing from the canonical graph. Use actual transformed symbol anchors; draw wires from those anchors and not arbitrary coordinates. Explicit junctions only where connected; crossings of unrelated nets have no connection and must be visually unambiguous. Use proper continuation symbols for sheet transitions with reciprocal destination sheet/grid and ID. Identify wire numbers at both ends and avoid truncated labels; do not merge wires just because they share a net. Use readable monochrome line conventions, not color-only meaning. Show full component tags and terminal IDs, protect title block and printable margins, and split dense sheets. Apply the parent SOP's applicable text, line-weight, layout and export criteria.

### 5.3 Coverage and physical traceability

All 57 baseline wires must be accounted for unless a logged engineering change revises the expected set. Generate a coverage report listing each missing baseline wire, not merely total counts. For the corrected set, every scoped physical conductor must have exactly one logical identity represented by one continuous route or valid multi-sheet continuation chain. Repeated reference views may show the same wire with an explicit reference role; they must not create duplicate physical conductors in the wire list or quantities.

Wire selection in the schematic, physical terminal view, schedule, 3D inspection and simulator must resolve to the same endpoints and snapshot. Test a complete trace in both directions, from field ferrule/terminal to PLC/coil and back; trace shared supply and return as well as the primary command path. Inject one wire open from the inspection UI and observe the same graph fault, drawing highlight and measured states.

Export actual A3 SVG and PDF in color/monochrome plus CSV schedules. Inspect actual exported files, not a screenshot of a canvas. Include a sample 3D GLB if the pilot inspection supports export, verify its object identity/unit/orientation in an independent reader; if not available, retain the relevant test as NOT RUN/HOLD rather than invent an export result. The pilot is virtual-only and must remain marked accordingly.

## 6. G2.1-D — NCR-003: ELIMINATE FALSE PASS

### 6.1 Independent expected set and actual-output extraction

The expected connection set must come from the reviewed pilot boundary and engineering fixture, not from the renderer's list of successfully drawn wires. Keep an independent fixture for key source-to-load and feedback paths with specific device pins and expected states. Compare canonical data against this fixture as well as comparing generated artifacts against canonical data; an incomplete dataset must not validate itself merely because its outputs match.

Build an output extractor for actual generated SVG with explicit wire/segment/terminal/net IDs, sheet IDs, geometric paths, symbol transforms and continuation identities. Resolve transformed coordinates into one sheet coordinate system. Do not accept `wireMetadata` without checking that associated geometry exists and meets its actual anchors. Validate actual schedules and PDF contents against the same manifest. PDF may not preserve SVG IDs; use export manifest, text/geometry checks and independent visual inspection as appropriate, and identify what was and was not measured. Do not equate SVG validation with PDF validation.

Require all of the following counts to be zero for applicable pilot scope: missing wires, unexpected wires, duplicate ownership, missing endpoints, wrong endpoints, invalid/zero-length segments, invalid symbol anchors, invalid junctions, unpaired/wrong continuation, orphan devices/terminals required for the scope, stale references, schedule mismatch and required unreadable/clipped output. Reference-only views must be explicitly classified. Return structured issue IDs, offending object IDs, expected/actual values and locations; report coverage denominator and scope.

### 6.2 Corruption fixtures

Every corruption must be injected into a copy of a previously valid fixture/output. Assert that the corresponding validator rejects it and records the correct reason. Include positive controls. Do not just assert that any unrelated error exists.

| Test | Intentional corruption |
|---|---|
| G21-D01 | Delete `WIR-F3A-IN` metadata and corresponding geometry |
| G21-D02 | Delete a different non-whitelisted physical wire; then independently delete actual SVG geometry while retaining correct metadata |
| G21-D03 | Duplicate a wire owner or insert an unknown wire |
| G21-D04 | Swap one endpoint or mutate a terminal ID / cable-core destination |
| G21-D05 | Move actual path off transformed symbol anchor; create zero-length segment |
| G21-D06 | Add a junction at an unrelated net crossing; verify ordinary crossing without junction remains valid |
| G21-D07 | Remove or misdirect one cross-sheet continuation |
| G21-D08 | Remove a required device/terminal or use unregistered symbol/anchor |
| G21-D09 | Export stale snapshot/hash or mix sheets from two snapshots |
| G21-D10 | Remove a required schedule record, clip a label, or corrupt PDF/page manifest |

Use separate test results for metadata, geometry, schedule, PDF and visual checks. Remove literal PASS badges in the corrected pilot and QA export workflow. Any outstanding static claims outside pilot scope must be listed and marked unverified; do not silently claim the whole application has passed.

## 7. G2.1-E — NCR-004: ENGINEERING CONTENT HASH AND REVISION CONTROL

Replace the current partial FNV1A field projection with a complete, explicitly versioned canonical engineering payload. Prefer SHA-256 using a compatible implementation for browser and Node; produce identical digest for the same content in both environments. An algorithm/schema migration legitimately changes the hash: retain the old snapshot reference in migration evidence.

Include all authoritative content that affects output: project IDs/baseline and schema, equipment and device models, complete terminal attributes, physical wires and marker fields, nets, conductive elements and defaults, source/functional dependencies, cables/cores, I/O, control/cause-effect, project loads, refrigeration ports/segments and model parameters, spatial objects/assembly geometry, drawing register and engineering layout data, BOM/QTO/cost basis, authority/assumption/decision records that influence released status, and actual library content or immutable content digests (symbols, device assets, authoritative configurations). If engineering data still lives outside `EngineeringSnapshot`, migrate it or bind its content digest; a library version string alone is insufficient to detect silent content changes.

Exclude self-referential snapshot ID/hash, volatile creation/runtime timestamps, viewport/UI selections, test logs and derived findings that would cause a hash cycle. For findings with authoritative release disposition, include the relevant approved decision record in the content rather than the computed report. Document every inclusion/exclusion and dependency. Bind generator/solver version and export settings through a separate artifact/run provenance digest if not part of the authoritative engineering content.

Canonical serialization must use stable object key order, explicit null/optional handling, normalized finite numbers and a documented collection policy. Sort unordered entity lists by unique stable ID, but preserve order where it has engineering meaning (e.g. terminal sequence, route vertices). Reject ambiguous/invalid values. Do not include ambient time or random IDs. Produce the canonical JSON and digest manifest for independent verification.

On relevant content mutation, regenerate or invalidate dependent drawings, schedules, simulator state/results, QA evidence and model exports. Do not relabel old files with the new hash. Bind each artifact/run to the exact content and engine revision used; block release for mismatched dependencies. Retain historical files under their original identities.

### 7.1 Required mutation tests

- Conductive-element default state (the reproduced NCR), element dependency, device pin mapping, terminal attributes, wire markers and endpoints, cable/core, net, I/O, control rule, source configuration, equipment model, refrigeration port/parameter, geometry/route, drawing register, QTO/cost, project load and symbol/model asset changes each cause an appropriate hash/dependency change.
- Reordering object keys or unordered entity arrays does not change digest; changing an ordered route or terminal sequence does. Runtime timestamp and UI-only state do not change engineering digest.
- Same canonical content in repeated sessions and supported browser/Node implementations gives identical digest. Old artifacts and FAT evidence become stale after relevant mutation; successful re-generation restores matching provenance.
- Snapshot validation detects a stored digest not matching recomputed content. Add a schema coverage check so new authoritative fields cannot silently bypass the hash policy.

## 8. REGRESSION AND INDEPENDENT QA GATE

Preserve the current test harness and original G1-01..02 and FA-01..08 expectations. Add G2.1 tests in dedicated files with independent fixtures. Update the aggregate commands to actually execute all relevant suites; a new file that is never executed is not evidence. Test fixtures must not derive their expected outcomes from the implementation under test. Do not weaken existing assertions, loosen engineering tolerances to hide regressions, suppress failures, or replace tests with static JSON.

Run these commands in the current project environment, or document equivalent commands and why they are required:

```bash
npm run lint
npm run build
npm run test
npm run test:fat
npm run qa:release
```

Add a focused command such as `npm run test:g2.1` for rapid corrective regression. The release QA command must include the new corrective suite, fail with a nonzero exit code on any mandatory failure and distinguish execution errors from assertion failures. Capture the actual command, exit code, duration, test names/counts, failures, tool/dependency versions, source revision and engineering digest. If a command times out or dependencies are unavailable, record TIMEOUT/BLOCKED/NOT RUN with the relevant error; never claim PASS.

### 8.1 FAT regression scope

Re-run the ten original virtual FAT scenarios after the graph solver integration:

| ID | Regression scope |
|---|---|
| RF-01 | Refrigeration flow/staging and modeled mass balance |
| RF-02 | Solenoid stuck closed and branch response |
| EL-01 | Open control wire, command versus actual coil/load/feedback |
| EL-02 | Hardwired trip, trapped-person behavior and reset conditions |
| PLC-01 | Defrost sequence, exclusion, timeout, drip and fan restart |
| PLC-02 | Invalid core probe, delayed feedback, first-out/timeout |
| SYS-01 | Nominal 10 t batch, core temperatures, completion/overrun, kWh |
| SYS-02 | Thicker product and fan fault, changed thermal response |
| SYS-03 | Blackout, recovery and staged restart |
| SYS-04 | Deterministic repeatability with different display-time acceleration |

For EL-01 and EL-02, prove the corrected graph actually supplies the result; legacy scripted fallback is not acceptable. Compare event order, key state transitions, quality flags and numeric results within declared tolerances. Record separate actual and expected values, not only summary status. For RF/thermal outputs, preserve the reduced-order model scope and explicitly identify balances that close by construction rather than by independent physical validation. Do not imply OEM/plant validation from virtual FAT. Broader RF/thermal model validation remains in G5 under the parent brief.

### 8.2 Artifact and integration checks

- Generate the pilot sheets from the same snapshot that is used by the tests and simulator. Reopen actual SVG/PDF files, inspect page sizes, orientation, legibility, scale/datum where applicable, cross-references and monochrome output. Record which checks were measured and which require a reviewer.
- Read exported CSV back and compare canonical wire IDs, terminal IDs, cable/core, markers, references and row counts. Check encoding and headers. Do not double-count duplicated reference views.
- Open application preview when possible: verify navigation, sheet selection, fault injection, virtual multimeter, 3D component picking, shared selection and current/stale status. Test restart and reset. Record screenshots or traces of actual behavior. A successful typecheck/build alone does not prove the browser workflow.
- Preserve existing 13 parent sheet access, BIM viewer, QA, RAB and other simulator features. Run smoke tests; note any pre-existing limitations. Do not use an unrelated later-gate placeholder as proof of implementation.

## 9. REQUIRED FILES AND EVIDENCE PACKAGE

Use existing repository conventions. The following paths are required or may be mapped to equivalent paths with an explicit artifact index. All files must be part of the next source export or bundled output, not just mentioned in a chat response.

```text
engineering/
  implementation-status.md             # reopen G2, G3 HOLD, exact next task
  decision-register.md                  # engineering assumptions and scope changes
  data-dictionary.md                    # revised graph, identity and hash contracts
  g2.1-pilot-scope.md                    # boundary, scope, approved connection manifest
  g2.1-ncr-register.md                   # per-NCR disposition and evidence references
qa/
  g2.1-reproduction-report.json          # actual pre-fix reproductions
  g2.1-corrective-action-report.json     # actual corrected results
  g2.1-connection-coverage.json          # expected vs actual, per-wire differences
  g2.1-fault-matrix.json                  # fault inputs, impact, actual states and trace IDs
  g2.1-hash-mutation-report.json          # serialization + mutation/stale tests
  g2.1-artifact-audit.json                # actual SVG/PDF/CSV/3D validation results
  g2.1-release-manifest.json             # artifact paths, digests, snapshot and generator versions
  g2.1-fat-regression.json                # actual 10-scenario virtual FAT evidence
  logs/                                  # actual command output and event traces
exports/g2.1/                           # or documented equivalent directory
  ... canonical snapshot and content manifest
  ... IEC A3 pilot book (SVG/PDF; color and mono)
  ... physical terminal plan and panel assembly pilot
  ... wire list, cable/core, terminal list, BOM, I/O CSV
  ... 3D pilot export where supported
```

Do not export fabricated artifacts, empty files or fake logs to satisfy this list. For unavailable deliverables, record NOT RUN/HOLD and blocker in the manifest.

Suggested machine-readable finding/report contract (illustrative schema, not sample PASS evidence):

```json
{
  "gate": "G2.1",
  "engineeringBaseline": "Rev01.1 SIM-FROZEN",
  "snapshotId": null,
  "snapshotHash": null,
  "sourceRevision": null,
  "status": "NOT_RUN",
  "findings": [
    {
      "id": "NCR-001",
      "severity": "CRITICAL",
      "status": "OPEN",
      "testIds": ["G21-E01", "G21-E02", "G21-E03", "G21-E04"],
      "evidencePaths": [],
      "reviewDisposition": "PENDING"
    }
  ],
  "testRuns": [],
  "artifactChecks": [],
  "openHolds": [],
  "nextGate": "G3",
  "nextGateStatus": "HOLD",
  "marking": "SIMULATION ONLY — NOT FOR CONSTRUCTION"
}
```

Each test run record shall include fixture/scenario ID, expected, actual, result, inputs, snapshot and implementation provenance, evidence path and error reason if applicable. Each artifact record shall include filename, bytes/digest, scope, snapshot ID/hash, generator version, check result and explicit review status. Preserve old reports as historical evidence rather than overwriting their source identity.

## 10. G2.1 ACCEPTANCE MATRIX — NO AUTOMATIC PROGRESSION

| Acceptance ID | Mandatory condition | Evidence |
|---|---|---|
| A01 | Pilot scope and engineering dependency mapping resolved; SIM/OEM/hold statuses explicit | Scope manifest, decision register, validator report |
| A02 | All four NCR-001 reproduced faults corrected and generic fault tests pass | Executed regression traces, fault matrix |
| A03 | Safety/coil/contact/supply/feedback/invalid-state behavior derived from graph; integrated simulator uses it | Independent fixtures, runtime trace, UI checks |
| A04 | Full approved wire-set coverage, no unaccounted baseline wire, no invalid topology or physical endpoint mismatch | Coverage report and baseline-to-current mapping |
| A05 | IEC multi-sheet pilot, physical terminal/assembly views and schedules actually generated and traceable | Real SVG/PDF/CSV outputs and measured/reviewed artifact audit |
| A06 | Interactive pilot 3D inspection with canonical device/terminal/wire identity | Runtime inspection evidence, export validation if supported |
| A07 | All corruption fixtures rejected for the correct reason | Negative-test logs and output validator report |
| A08 | Complete canonical hash and stale-artifact behavior verified | Mutation report, digest manifest, browser/Node parity |
| A09 | Original tests, new tests, full typecheck/build, virtual FAT and applicable QA checks executed successfully | Real logs and exit codes |
| A10 | Existing functionality preserved; unverified legacy scope and physical construction holds remain visible | Smoke checks and status/hold register |
| A11 | Corrected deliverables carry consistent revision/provenance and SIM marking; no unsupported PASS claims | Release manifest and review evidence |

Use these status distinctions:

- `PASS`: executed and satisfied the explicit test criterion.
- `FAIL`: executed and criterion not satisfied.
- `NOT_RUN` / `BLOCKED` / `ERROR` / `TIMEOUT`: no valid successful evidence.
- `ACCEPTED_DEVIATION`: only with recorded authorized disposition for specific scope; ELQA-01 retains its existing disposition.
- `READY_FOR_INDEPENDENT_REVIEW`: all mandatory G2.1 implementation acceptance tests pass and artifacts are present; not equivalent to independent closure or physical approval.

If any mandatory condition is missing, G2.1 remains OPEN and G3 stays HOLD. When all evidence is ready, present G2.1 as READY_FOR_INDEPENDENT_REVIEW, with all four NCRs proposed for closure. Only after the owner/reviewer confirms closure may the next session proceed to G3. Do not grant automatic independent approval to your own generated evidence. Physical OEM and construction holds remain in force regardless of simulated gate results.

## 11. IMPLEMENTATION ORDER AND CONTINUATION PROTOCOL

Execute in controlled checkpoints:

| Checkpoint | Scope | Exit artifact |
|---|---|---|
| CP0 | Reproduce four NCRs, inspect data, recheck G0/G1, set HOLD | Reproduction report and updated status |
| CP1 | Reconcile pilot physical data, scope manifest, complete canonical hash and integrity checks | Snapshot, hash tests, reviewed assumptions |
| CP2 | Correct graph solver and direct regression tests, then integrate runtime | Fault matrix, graph traces, integrated state evidence |
| CP3 | IEC schematic and physical terminal package, assembly and pilot 3D inspection | Generated pilot outputs and coverage report |
| CP4 | Independent output validation and corrupt-artifact tests, real exports | Negative tests, PDF/SVG/CSV audit |
| CP5 | Full regression/build/FAT/QA and final evidence bundle | Corrective action report and release manifest |

The parent roadmap remains G3 Complete MCC-01 and PLC → G4 Shop Drawing/Assembly/BIM → G5 Four Interactive 3D Simulators → G6 QTO/RAB/Project Execution → G7 Document Control/As-Built → G8 Independent QA/Release. Do not begin broad later-gate implementation while G2.1 is open. The objective is one complete golden reference slice, not another collection of partial circuits. After independent acceptance, replicate the proven data/solver/render/validation pattern, not hardcoded Fan A-specific logic.

At the end of each Build session, update `engineering/implementation-status.md` with:

```text
ACTIVE GATE / CHECKPOINT:
SOURCE REVISION / SNAPSHOT HASH:
FILES CHANGED (actual paths):
ENGINEERING DECISIONS / ASSUMPTIONS:
NCR STATUS (001 / 002 / 003 / 004):
COMMANDS EXECUTED AND EXIT CODES:
TEST RESULTS / EXPECTED VS ACTUAL:
ARTIFACTS GENERATED AND VALIDATED:
REMAINING HOLDS / NOT RUN / LIMITATIONS:
FIRST INCOMPLETE TASK (exact next action):
G3 STATUS: HOLD
```

If a Build session is constrained by quota or execution time, complete a coherent checkpoint, retain working code, report incomplete tasks and stop. Never declare unfinished work complete or restart the project from scratch. A continuation instruction must resume the first incomplete G2.1 checkpoint from persisted status. Do not interpret the earlier G2 PASS as permission to skip corrective actions.

## 12. FINAL EXECUTION COMMAND

Start implementation now with CP0. Reopen the current source, reproduce the reported failures, preserve the frozen engineering basis and execute the corrective sequence. Use actual evidence, not a narrative of what you intend to do. Do not move to G3 until G2.1 is independently accepted. The next deliverable for the owner is the updated full source ZIP plus the actual G2.1 evidence package.

**SIMULATION ONLY — NOT FOR CONSTRUCTION**
