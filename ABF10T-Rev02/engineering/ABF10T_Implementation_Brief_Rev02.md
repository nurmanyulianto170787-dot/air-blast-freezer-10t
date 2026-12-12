# ABF-10T ENGINEERING STUDIO — MASTER IMPLEMENTATION BRIEF

**Document ID:** ABF10T-DEV-BRF-002 | **Brief revision:** 00 | **Date:** 12 December 2026  
**Target:** Google AI Studio Build — upgrade existing application in place  
**Engineering baseline:** Rev01.1 SIM-FROZEN. Target software development milestone Rev02 (not authorization to change the engineering baseline).  
**Release marking:** SIMULATION ONLY — NOT FOR CONSTRUCTION

## 0. DIRECTIVE TO GOOGLE AI STUDIO

Act as a multidisciplinary engineering software development team: systems architect, electrical/controls engineer, refrigeration engineer, mechanical/BIM engineer, drafting automation developer and QA engineer. Implement changes in the existing application, not a new mockup. The owner acts as drafter/project coordinator; engineering decisions in this fictional case study may be proposed and completed on a defensible SIM basis, with documented assumptions. Do not silently present synthetic selections as verified OEM information or physical construction approval.

The objective is to turn the existing ABF-10T Engineering Studio into an integrated MEP-HVAC engineering and project execution platform that produces usable technical drawings, assembly drawings, installation BIM, interactive 3D system simulations, measurable QTO/RAB and controlled simulated as-built deliverables. The site engineer/workshop user should be able to trace how a system is assembled, connected, operated and diagnosed using the same engineering dataset, without inventing missing connections or dimensions.

**Mandatory principles: SOP First → Data First → Engine First → Evidence First.** Drawing is a representation of engineering data, not the source of engineering truth. A simulator must consume actual modeled connections and equipment states, not merely replay UI animations. A PASS must originate from a real test of the stated scope and revision. A beautiful UI is not a substitute for engineering completeness.

Do not redesign the entire UI, remove working features, reset the project, or substitute a new static demonstration. Preserve the React/TypeScript/Vite and Three.js stack, existing navigation, engineering tag convention, drawing numbers, reference libraries, export functions, accepted QA dispositions and useful code. Refactor incrementally through adapters and migration tests. Use deterministic computation for drawing/model generation and simulation; do not call an LLM at render/export/run time to invent technical information.

Implement actual source changes, not only a response describing intended changes. Work phase by phase as defined below. Start with G0 and G1, then G2 Fan A pilot. Do not declare later phases done merely because menus, types or placeholders exist. If a single Build session cannot finish, stop at a coherent checkpoint, preserve working code and update the continuation record. Each next session resumes from the first incomplete gate, not from a rebuild.

## 1. SOURCE OF AUTHORITY AND BASELINE CONTROL

Use the current source export `abf-10t-engineering-studio (1).zip` as implementation baseline. Engineering document repository: https://github.com/nurmanyulianto170787-dot/air-blast-freezer-10t (main; documentation snapshot reviewed at commit `9577c5c81b6ab8603e1575f239fcf0ba22a5e86f`). Read actual source documents when accessible or use matching uploaded copies; report missing references rather than assuming the URL has been read.

Required references:
- SOP-ENG-DRF-001 Master Industrial Engineering Drafting Standard Rev00 (FOR REVIEW in repo; apply as project review criteria, not falsely approved).
- SOP-ENG-DRF-002 Alur Drafting MEP-HVAC dengan Google AI Studio Rev00 (internal baseline; included in `public/assets/aistudio/`).
- ABF10T_Rev01_Design_Freeze.md; Rev00 Planning Brief; Drawing Standard Addendum; GA002 and EL003 Panel Assembly Briefs.
- ABF10T_Shop_Drawing_BIM_Gap_Map.md; ABF10T_Shop_Drawing_BIM_Fitness_Review.md; Final Package BIM Review; GA/ME/ELQA review and recheck records.
- ABF10T_Simulator_Requirements_FAT.md; approved visual reference examples and ATS-AMF 500 kVA conceptual example if available; OEM documents for the exact selected models.

Keep these project constants unless a documented engineering change is approved within the case study: 10,000 kg whole fish/batch; 20 trolleys; initial product +5 °C; target ABF air −35 °C, anteroom +5 °C; R448A separate circuits A/B (50 kW each nominal) and C (8 kW nominal); all valid core probes ≤−18 °C for completion, target 12 h; defrost termination +8 °C, timeout 30 min, drip 5 min, fan restart coil ≤−5 °C. Independent high-limit is distinct from normal termination. Preserve ELQA-01 CLOSED WITH ACCEPTED DEVIATION, including lighting 553 W and its accepted-deviation context. Never transform an accepted deviation into a general PASS or a claim of physical compliance.

Use source priority: approved project change/decision → design freeze and scope-specific addendum → governing SOP/reference within its approval scope → implementation. In conflicts, log RFI/change, list affected entities and outputs, resolve at the engineering data level, regenerate. Do not change a label just to hide a mismatch. Record factual OEM source versus SIM assumption. For incomplete vendor data, create a complete internally consistent SIM model if feasible, mark device/pin/geometry as SIM; block physical release. Unknown safety requirements remain unresolved rather than guessed into an executable real-world procedure. No automatic approval by software.

## 2. VERIFIED SOURCE-CODE STARTING POINT AND ACTION MAP

The following issues are directly visible in the supplied ZIP; prior review records supply additional issues that must be rechecked, not presumed still open.

| Existing source | Required action |
|---|---|
| `src/data/abfSpec.ts` | Normalize PROJECT_META, MASTER_TAGS, DRAWING_REGISTER, BOM_ITEMS, lighting decision and conflict records into one versioned dataset. PROJECT_META still contains 167.236/118.236 kW baseline values; GA-002 title still calls catwalk +4.150 m. Reconcile instead of overwriting history. |
| `src/data/masterEngineering.ts` | Preserve INSTRUMENT_INDEX, PLC_IO_MAP, DEFROST_CAUSE_EFFECT_MATRIX, REFRIGERATION_LINE_LIST, SPOOL_BS1_CUT_LIST, TROLLEY_CUT_LIST_T01, FLOOR_STRATA_SPEC. Expand grouped rows into individual entities. MASTER_WIRE_SCHEDULE has endpoint strings such as `X4:6–7` and `A1/A2`, not individual physical wires. |
| `src/data/elecRefAndSymbols.ts` | Preserve ELEC_REFERENCE_REGISTER and SYMBOL_LIBRARY_VERSION 1.0.0; verify per-variant anchors, function mapping and source approval. Extend physical OEM/SIM device library separately. |
| `src/engine/elecSchematicEngine.ts` | Extend EL-001 netlist pilot, rendering and validation to canonical physical connection graph and all relevant EL-003 sheets. Reuse negative tests; add output-level comparison. |
| `src/utils/a3SheetsElecIec.ts` | Replace S05 `relayRows` and fixed SVG routes with data-driven placements/routing; use exact full device labels (no `slice(0,7)` truncation). S10 currently contains literal PASS text: replace with actual run evidence or NOT RUN. |
| `src/engine/simEngine.ts` | Replace `evaluatePanelNodes` and limited node potentials with graph solver. `measureTerminalVoltage` currently subtracts scalar values and returns zero for unknown terminal; introduce explicit measurement quality and AC phase representation. Preserve useful PLC/plant behavior through tests. Receiver mass and condenser heat are calculated by balance identities; report as closure by construction, not independent validation. |
| `src/engine/geometryEngine.ts`, `bimModel.ts`, `bimThreeScene.ts` | Normalize coordinates and object identity; expand assembly children, ports, routes and supports. Reuse existing BIM state application but drive it from solver state, not visual-only state. |
| `src/utils/a3SheetsArchMechRef.ts`, `a3SheetsElecCtrlQa.ts`, `generateA3SheetSvg.ts`, A2/GA/ME canvases | Generate shared dimensions and schedules from master data; eliminate technical data duplicated in graphics templates. |
| `src/utils/a2PdfAndAudit.ts` | Retain real SVG/PDF audit functions; strengthen checks to handle PDF transformations/compression, multiple pages, scale and clipping. Distinguish measured checks from static checklist claims. |
| `src/components/SimulatorStudioView.tsx`, `Bim3DViewer.tsx`, `DeliverablePackageView.tsx`, `ClashAndChecksView.tsx`, `App.tsx` | Keep workflows; add traceability, interactive 3D controls, contextual inspection, evidence status, stale revision detection and controlled export. |
| `package.json` | Existing scripts include build and lint but no test script. Add reproducible unit/integration/regression/FAT/QA commands using compatible dependencies. |

## 3. TARGET ARCHITECTURE AND DATA CONTRACT

Use typed TypeScript modules plus serializable versioned JSON/CSV snapshots. Do not copy all existing data into parallel editable files; migrate with adapters and one authoritative writer per entity. Suggested folder names below are implementation guidance, not a reason to rewrite working code.

```text
src/
  data/engineering/       # canonical project snapshot + schemas + migration
  data/libraries/         # symbol assets; OEM/SIM device & assembly models
  engine/electrical/      # physical graph, solver, diagnostics, measurement
  engine/controls/        # scan, logic, cause-effect, trace
  engine/refrigeration/   # port topology, flow, thermal model
  engine/geometry/        # coordinates, assembly, routing, quantities
  engine/drawing/         # placement, routing, sheet composition, rendering
  engine/qa/              # validators and evidence store
  engine/cost/            # QTO / RAB / change impact
  engine/document/        # revision, redline, release manifest
  components/             # views; no independent engineering truth
  tests/                  # independent fixtures and regression tests
engineering/              # references, design decisions, exported snapshots
qa/                       # test reports and release manifest
```

Architecture: versioned EngineeringSnapshot → validated domain graphs/geometry → drawing, BIM and simulation engines → output validators → QTO/RAB and document control. Common entity IDs bind all consumers. UI may have view-specific state only. Every generated artifact carries snapshot ID/hash, engine version, library version, drawing revision and release status.

Minimum entity contracts (implement referential integrity, units, uniqueness, schema validation and version migration):

| Entity | Required data |
|---|---|
| EngineeringSnapshot | projectId, baselineRev, snapshotId, schemaVersion, sourceRefs, decisionIds, createdAt, assumptions, changeIds |
| EquipmentInstance | objectId, tag, modelId, role, parentId, discipline, location, BOM link, source status, drawingRefs |
| DeviceModel / Symbol | modelId, manufacturer/model or SIM code, variants, ratings, terminal/port IDs, internal behavior, dimensions, orientation, assets, source/manual revision and page, library version |
| Terminal | terminalId, deviceId, marking, connector, order, terminal side, local coordinate, polarity/phase/domain, function, source |
| PhysicalWire | wireId, fromTerminalId, toTerminalId, netId, cableId/coreId if relevant, length or status, material, section, color, marker at both ends, installation location, sheet-grid, testId, source |
| Net / ConductiveElement | netId, domain, nominal supply, terminal membership (derived/validated); internal contact, switch, fuse, bridge, coil and load are distinct elements with behavior |
| Cable / Core | cableId, coreId, cable construction, core count, core purpose, endpoints, shield/drain, routeId, spare treatment |
| I/O Channel | ioId, controller, module/slot/channel, IEC address, physical terminal, signal type, common, tag, scaling, quality, spare flag |
| Control Rule | ruleId, input conditions, priority, action, timers, reset, fail state, hardwired vs PLC ownership, references |
| Refrigeration Port / Segment | portId, equipmentId, direction, circuitId, fluid, OD/interface, position, segmentId, route, fitting, support, insulation, slope, process state |
| Spatial / Assembly Object | objectId, parentId, geometry parameters, coordinate/rotation/datum, connection points, piece mark, material, assembly joints, clearance, QTO rule |
| Drawing / Sheet | parent docId, sheetId, revision, format, scales, views, entity refs, template version, cross refs, status |
| QTO / Cost / Change | qtoId, object/segment IDs, measurement rule/unit/qty, costId, WBS, source/rate/date, changeId, status, baseline and current quantity |
| Test / Finding / Field Record | IDs, snapshot, scope, expected, actual, evidence path, result, owner, disposition, drawing/object references, redline and as-installed evidence |

NetID ≠ WireID ≠ CableID ≠ CoreID. One wire record = one physical conductor between two termination points. Do not store range/group strings as endpoint identifiers; group only in display summaries. Use explicit jumpers, terminal internal bridges and multi-drop segments. Spare cores and spare terminals get status without false connection. Distinguish a physical terminal, a symbol anchor, and an off-page continuation; they are related but not interchangeable. Use stable IDs rather than array indexes or mutable display tags for cross-links. Keep mm internally for engineering geometry, with explicit conversion to Three.js/glTF units. Use unit-safe names or types for electrical, thermal and cost fields.

Validation blocks affected deliverables for duplicate/orphan IDs, invalid ports, invalid voltage-domain connection, overallocated I/O, missing supply/return, unsupported symbol/terminal mapping, mismatched geometry, stale snapshot or unresolved critical decisions. Provide machine-readable findings and navigable links, not only a console warning.

## 4. G0 — BASELINE, TEST HARNESS AND ENGINEERING RECONCILIATION

1. Save a recoverable source snapshot/commit and existing build/run instructions. Capture actual current build/lint/test output, drawing inventory, existing FAT reports and example exports. If execution unavailable, record NOT RUN. No generated success logs.
2. Create `engineering/implementation-status.md`, `engineering/decision-register.md`, `engineering/data-dictionary.md`, `qa/baseline-report.json` (or equivalent). Record each gap, affected file/entity, existing evidence, target, status and tests.
3. Build automated tests that preserve current working behavior before refactoring. Existing 10 FAT and schematic pilot tests are regression candidates; do not rely solely on their original expectations to prove engineering accuracy.
4. Recheck D01–D06 and P01–P05 against current code, actual render and canonical data. Distinguish historical baseline from current calculated state. Do not reopen already closed items without evidence.

| Reconciliation target | Required decision / proof |
|---|---|
| D01 Instrumentation | Source declares 12 used PLC AI + 4 spare; pressure transmitters owned by EKE via bus. Verify every instrument and channel separately, including actual/synthetic module capacity, commons and address syntax; expand grouped DI/DO/spare rows. |
| D02 Defrost | Use +8 °C, 30 min timeout, 5 min drip, ≤−5 °C fan restart; independent high-limit per cause-effect, not an alternative normal threshold. Resolve any residual 16 °C labels. |
| D03 Refrigerant C | Suction 1-1/8 in and liquid 1/2 in per locked basis; verify port adapters and all schedules/model. |
| D04 Panel | Individual physical connections, distinct lighting cables W-05A/B/C, core and terminal assignment, vendor interface boundary, physical I/O mapping. |
| D05 Geometry | GA-002 deck +4.250 m vs glazing +4.150 m, floor vapor barrier layer/datum, trolley pitch/tray/product/gap and RF-002 route/profile reconciliation. Verify against source decisions; no independent drawing constants. |
| D06/P02 Load & cost | 553 W lighting (237/237/79 W); if all other baseline loads unchanged, 167.473 kW connected / 118.473 kW freeze. Recompute row-level totals, currents and assumptions; preserve baseline vs current. Do not assume current rating validated solely by this arithmetic. |
| P01 DW-01 / trolley | Check proposed DW-01 X=180 mm, flush bracket and SS304 guard; measure true insulated/service envelopes, fan removal and trolley clearance; report residual conflicts. |
| P03 drawing status | Separate deck/glazing labels, design data status and review/release status. |
| P04 RF offsets | Check B-S1 and A-S2/B-S2 route, fittings, insulation, support and installed lengths after offsets; reconcile 112 m/34 trapeze baseline rather than forcing totals. |
| P05 exports | Open and inspect actual PDF, GLB and CSV, compare tags, dimensions, units, pages, totals. Expand expected page count as EL-003 sub-sheets/assemblies are added. |

**G0 exit:** recoverable source, inventory and actual baseline reports, gap register with evidence, no untracked technical edits. G1 may proceed on unaffected data while specific RFI remain HOLD.

## 5. G1 — CANONICAL MASTER DATA AND SHARED LIBRARIES

Migrate existing data via typed adapters; establish one authoritative registry per entity. Keep source references and status field for every SIM assumption or vendor selection. Validate all 13 parent drawing numbers, equipment tags, assembly roots, instruments, circuits and cost references. Generate existing schedule views from canonical records. Remove duplicated technical constants from UI after parity checks; retain drawing layout constants as view metadata only.

Device model library must include the exact selected M241/TM3 PLC/module variants, interface relays and sockets, contactors and overloads, safety relay, MCB/MCCB/RCBO, PSU, terminal blocks, bars, switches, sensors, alarm and field devices. Capture both logical pin function and actual connector/pin orientation. Separate dimensions used for panel layout from physical terminal positions. Define power supply, common, coil and contact relationships, allowed wire domains and mounting information. Record OEM model/revision/page if actually available. Where unavailable, define a complete explicit SIM terminal map with virtual marking, orientation, dimensions and behavior; never fabricate a vendor datasheet or imply it is verified. A provisional SIM can satisfy virtual gate only.

Electrical symbol library: version lock, approved visual sample, source refs, symbol variant, terminal-anchor mapping, scale/rotation/mirror transform; reject unsupported variants. Use IEC 60617/61082-1, reference designation/labeling rules and applicable SNI/PUIL per SOP and project reference register; do not invent standard symbol numbers, claim compliance without verification, or silently substitute a graphical approximation for an approved asset. Use engineering primitives and approved assets, never emoji/icons as schematic devices.

**G1 exit:** canonical snapshot validates; baseline vs migrated outputs compared; no duplicate authoritative values; sample entity from drawing → model → schedule → simulator inspectable by ID; actual QA report.

## 6. G2 — FAN A VERTICAL SLICE (HIGHEST PRIORITY)

Before rewriting every MCC-01 sheet, deliver one complete physical Fan A loop. Preserve project tag `%QX0.3` / `CMD-FAN-A`, `KA-FA`, `X4:6`, marker `FA-1`, `KM-FAN-A`, and `FB-FAN-A` (%IX0.10 in the current data) as migration references. Verify actual mapping, address notation and domain with controller module model. Resolve all inconsistencies (including `PERM:FANA` if present in development state), the safety permissive, overload/contact chain and 24 VDC-to-230 VAC interface through an explicit engineering decision; never connect PLC 24 V outputs directly to a 230 VAC net. Do not invent a final safety wiring topology from a diagram template alone.

### 6.1 Complete physical loop

- Represent PSU and 24 V distribution/common, PLC output and return, interface relay coil and socket pins, controlled contact, separate 230 VAC branch protection and return, hardwired permissive path, overload and relevant interlocks, terminal strip/jumpers, contactor coil and auxiliary contact, power feeder, fan motors/PE and input feedback. Model every required source and return. Use project cause-effect for ownership and safe state. Include actual boundary terminals for skid/field interface; model internals only where supported.
- Assign one wire ID for each segment, both endpoints/marker, net membership and cross-reference. Identify each physical terminal side and route through terminal block bridges. No grouped wire IDs spanning multiple components or L1/L2/L3/PE. Generate point-to-point schedule and physical cable/core schedule from this data.
- For inspection create a physical view of selected devices/sockets with terminal order and orientation, and a separate logical IEC schematic view. Keep electrical topology identical in both. Do not confuse schematic contact placement with real terminal positions.

### 6.2 Graph solver and renderer from same data

Build electrical graph from terminals, fixed wires, terminal bridges and state-dependent device edges. Supplies have explicit domain/reference/phase; NO/NC contacts switch with coil/mechanism state; fuses/MCB/OL, interlocks, safety chain and disconnects control connectivity. Determine coil energization from valid potential difference and modeled return path; distinguish energized conductor, closed circuit, current, coil, contact, powered load and feedback. Calculate modeled load current/power using documented load assumptions; do not claim SPICE, arc-flash or protection coordination accuracy. Resolve discrete state transitions deterministically, detect oscillation/invalid topology/non-convergence with bounded iteration, and log events. Hardwired safety must be evaluated independently of PLC scan and applied within the solver step; document time resolution.

Renderer consumes same graph and symbol anchors, not a separate `relayRows` definition. Implement schematic view layout as metadata + orthogonal routing; validate crossing vs junction, exact endpoints, no short circuits caused by layout, label placement, terminal visibility and continuation references. Retain full tags, show wire IDs on each physical segment, give continuation IDs and both sheet-grid destinations. Show junction only where data connects. Provide monochrome printing with line styles/labels independent of color. Support highlight route on selection and select any wire/terminal to inspect associated graph and schedule.

Virtual multimeter: return `value: number|null`, quantity/unit, validity/quality, reference, terminal IDs and explanation. Unknown, floating, incompatible AC/DC and unsupported measurements must not read as valid 0 V. Model AC phase using explicit phasor or equivalent discrete phase representation (400/230 nominal basis); distinguish phase-to-neutral and phase-to-phase. Open wire splits endpoints; upstream can remain energized while downstream may float or have a return, depending on graph. Do not force both ends to zero. Continuity mode only on modeled de-energized network, including residual/unknown flags where relevant. This is simulation only, not instructions to measure a live panel.

### 6.3 Pilot deliverables and objective tests

Produce Fan A IEC sheets or sub-sheets, physical terminal drawing, point-to-point list, cable/core and I/O map, 3D MCC component inspection view and graph diagnostics. Independent expected connection list from engineering decision, not generated by same renderer. Compare rendered endpoints/metadata to expected connectivity and inspect exported sheet.

| Test | Expected evidence |
|---|---|
| FA-01 normal start/stop | command → interface coil/contact → permissive → KM coil → power contact → fan → feedback; reverse transition on stop |
| FA-02 fault on FA-1 / X4:6 segment | correct upstream/downstream state, command remains independently visible, loss of coil/feedback where applicable, trace exact wire and endpoints |
| FA-03 open another wire, return or terminal bridge | same generic solver responds without adding a hardcoded case; unrelated circuit remains unaffected |
| FA-04 overload/trip/safety | independent interruption despite PLC command, reset rejected while cause active; first-out and state transition match approved cause-effect |
| FA-05 relay/contact/feedback mismatch | distinguish command, relay, contact and field feedback; identify fault class rather than generic false status |
| FA-06 measurement | same net 0 V; nominal valid AC/DC reference tests; L-L vs L-N; invalid terminal/floating/domain mismatch reported appropriately |
| FA-07 rendering and validation | exact anchors after transform, crossing not junction, valid branch junction, conflicting net junction fails, no orphan wire, full readable wire numbers |
| FA-08 revision propagation | change a SIM wire/terminal mapping in one snapshot; graph, render, schedules and test dependencies update together; old evidence marked stale |

**G2 exit:** zero unresolved required endpoints in pilot, actual PASS reports for applicable positive/negative cases, schematic/physical/3D inspection traceable, evidence exported. If OEM data remains SIM, label pilot virtual-only. Do not replicate broken pilot.

## 7. G3 — COMPLETE MCC-01, IEC DRAWING BOOK AND PLC ENGINE

After G2 passes, extend to Defrost A full loop as required by EL003 Panel Assembly Brief, then Fan B, Defrost B, skid permit A/B/C, valves, floor/drain/frame heaters, lighting, alarm, emergency/trapped-person circuits, remaining instrumentation and interfaces. Reuse graph/device library, not copy-paste templates. Keep vendor starter internals as documented boundary. Verify contact allocation, commons, terminal capacity, protections and ratings on SIM/verified basis; unsupported actual devices HOLD physical approval.

Keep 13 parent drawing numbers. Expand EL-003 into actual registered pages (split dense pages further): S01 index/legend; S02 multi-line power; S03 control distribution 230 VAC/24 VDC; S04 stop/trip/trapped person/reset; S05 equipment controls; S06 DI/DO; S07 AI and RS-485; S08 external connections/terminal plans; S09 panel assembly; S10 wire/cable lists and FAT evidence. Cross-reference EL-001, EL-002, AU-001 and RF-001. Generate real SLD and power/control wiring, not functional descriptions masquerading as drawings. Do not enforce the old 13-page total after adding sub-sheets.

MCC-01 physical assembly package: enclosure front/side/section, door cutout, backplate coordinates, DIN rail and duct cut lengths, PE/N bars, gland plate, terminal strip sequence (inside/outside, bridges, end stops, spare), mounting/drilling schedule, separation, harness routing, accessibility, clearances, component BOM/order code and quantities, wire/ferrule schedule. Include exploded 3D assembly and numbered installation steps tied to actual part IDs. All physical dimensions from registry or explicit SIM assumptions. Check no overlapping components; terminal access and cable entry fit. Do not claim ready for real assembly or electrical compliance.

PLC engine: maintain input image → logic → output image scan semantics; distinguish module pin/address, raw input and scaled engineering value, signal quality, timers, latches, alarm and reset. Use canonical I/O and cause-effect. Provide Ladder/logic visualization corresponding to executed rules (not decorative rungs), cross-reference I/O, online watch table, timer progress, step one scan, first-out, event history, controlled SIM stimulus/forcing, safe reset of injections. Document supported instructions and unsupported logic; do not claim vendor PLC executable program unless actually generated and validated. Hardwired trip is separate from scan. Verify automatic/manual modes, conflicting defrost requests, high-limit, timeout, restart inhibit, invalid probe, feedback mismatch and power recovery. RS-485 topology, station IDs, shield, termination and comms loss represented; transducer ownership via EKE per master index. Any control change updates AU-001 and FAT expectations via revision.

**G3 exit:** all in-scope circuits enumerated with valid individual connections and schedule; every active I/O maps to exactly one documented channel; no hidden unknown endpoints; test one E-stop and one defrost loop independently; every EL-003 sheet can be opened/exported and checked; 3D panel placement and wiring IDs match BOM/schedules. Remaining unsupported portions show HOLD, not fabricated PASS.

## 8. G4 — SHOP DRAWING, ASSEMBLY DRAWING AND INSTALLATION BIM

Generate plans/elevations/sections from common geometry and tag IDs. Preserve formats in register (GA-001, GA-002, ME-002 A2; other existing parent sheets A3 unless approved exception), scale/NTS, border, title block, revision, section markers, grid, line weights, dimensions, units, annotation styles and minimum printable text per SOP. No overlapping/cut-off texts, equipment labels, dimension strings or obscured details. Avoid tiny compressed tables; split sheets. All dimensions in real units from geometry, never estimated from pixels. Use vector SVG and vector PDF, verify actual printed page size and scale bars at 100%. Provide source editable/reproducible exports; do not rename an image as DWG/IFC.

Minimum per discipline:

| Sheet group | Required fabrication/installation evidence in simulated scope |
|---|---|
| GA-001/002 | dimensioned setting-out grid and datum; equipment/panel/door centerlines, clear face-to-face dimensions; elevation/sections, catwalk and glazing distinct; skid, maintenance access and clearances |
| AR-001/002 | panel-by-panel ID and cutting schedule, opening/door handing, joint, trim/flashing, section through floor strata and vapor barrier, threshold, penetrations and seal, anchor and glazing/catwalk supports |
| ME-001 | trolley assembly exploded view, individual frame/rail/tray/caster parts, piece marks and cut lengths, bolt/hole/weld details and SIM tolerances, 20 levels and verified pitch chain; quantity per unit and 20-unit total, 400 trays if 20 per trolley |
| ME-002 | BFI inserts, baffle/gasket/retainer/bracket hardware and removal envelope, drain DW-01 slope and invert, trap/insulation/guard/support, clearance to troli and fan removal |
| RF-001/002 | tagged P&ID ports, valve/instrument index, complete A/B/C line list; routing plan/profile/isometric/spool with pipe OD, centerline dimensions, fitting orientation, weld/braze joint ID, cut length/takeout, slope, support and insulation; demonstrate B-S1 spool |
| EL/AU | coordinated cable tray/conduit routes, supports, sleeves, gland/entry interfaces; panel installation; device/terminal/PLC sheets from G3 |
| QA-001 | probe positions, inspection points, airflow/light verification with actual method and retained ELQA accepted deviation |

Assembly drawings are mandatory for assemblies in scope, not just a 3D screenshot: provide assembled GA, exploded isometric, component details, joining/fastening details, item balloons, dimensions, part IDs, material/finish, quantities, sequence, inspection points and linked cutting/assembly schedule. Use project-specific SIM engineering decisions for missing details and document the basis. At least demonstrate complete T01 trolley, B-S1 spool, BFI insert and MCC-01 assembly. Include additional assemblies for coldroom panel joints, drain support, evaporator support and catwalk where applicable. Do not imply simulated weld/anchor design has been structurally approved.

BIM 3D: hierarchy Project → zone → system → assembly → component → port. Replace envelope-only boxes where assembly/installation requires actual shape; keep envelope as separately toggleable non-QTO object. Build identifiable pipe segments, fittings, flanges, valves, supports, insulation, panels, trolley members, fan assemblies, trays, electrical devices, cable paths and terminal positions from parameters. Preserve model mm coordinates/datum and convert consistently for GLB. Distinguish modeled geometry from OEM mesh, clearance and simplified placeholders; no fake LOD certification. Add sectional clipping, isolate, explode/reassemble, select part, measure distance/elevation, show ports, change view presets, route trace and access envelopes. Object selection shows tag, drawing/grid, BOM, material, dimensions, source status and simulation state; clickable cross-navigation. Provide controls usable on desktop and responsive viewports, with inspection panels collapsible.

Clash checks: use envelope/broad-phase then meaningful geometry/clearance checks where modeled; distinguish hard clash, soft clearance, intentional contact and unresolved geometry. Report pair IDs, coordinates, severity, overlap/min clearance and mitigation evidence. Scope and tolerance explicit. No blanket '0 clash' on untested geometry. Recheck DW-01, fan removal, trolley path and RF routing after changes. Export GLB with stable IDs/metadata and object/assembly schedule; test external import and dimensions. IFC only if genuine structured IFC export and validation implemented; otherwise label GLB visualization and IFC NOT IMPLEMENTED.

**G4 exit:** three prior QA acceptance demonstrations (trolley fabrication from data, B-S1 spool from cut list, panel loop termination) plus BFI/MCC assembly trace; no assumptions required from simulated installer beyond declared SIM data. Every required modeled object navigable and traceable; PDF/SVG/model schedules agree; actual clash rechecks. Real fabrication authorization remains excluded.

## 9. G5 — FOUR INTERACTIVE 3D SYSTEM SIMULATORS AND DIGITAL TWIN

Retain four required workspaces RF, EL, PLC and SYS and virtual FAT. Each must operate on same snapshot and shared simulation clock. Preserve schematic/P&ID/ladder views; add meaningful 3D interaction, not merely a 3D thumbnail. Prefer reuse of Three.js scene hierarchy and selected object context. Simulation state is generated by engines; scene is a consumer, never a competing source. All views have start/pause/step/reset, speed control, time, mode (standalone SIM stimulus vs integrated), trend, event history and inspection; state remains coherent when switching views. In integrated mode inputs come from actual subsystem output, not manually fabricated replacement unless explicit injected fault.

| Workspace | Required 3D and analytical behavior |
|---|---|
| RF | Interactive 3D refrigerant route from compressor/discharge through condenser, receiver, liquid path, valve, evaporator and suction for A/B/C. Flow arrows/particles only where modeled mass flow exists; direction and speed qualitative or scaled with legend; valve position, pressure/temperature, mass flow, superheat/subcooling, compressor stages and inventory inspectable. Inject valve stuck, capacity loss, fan fault, documented sensor/comm failure. P&ID and 3D highlight same port/segment. |
| EL | Interactive MCC cabinet, open/close door, isolate component, terminal and wire trace, physical cable route, relay/contactor state, indicators, virtual voltage/continuity probes and generic wire/terminal faults. Color legend and potential domain; schematic and 3D use same wire graph. Show coil, contact, power, feedback separately. Simulation only; no energizing hardware. |
| PLC | 3D PLC rack/module/terminal and status LEDs linked to scan and actual I/O state; select channel to jump to ladder/watch table and corresponding sensor/actuator in model. Support scan step, timer, trace, invalid input and controlled virtual stimulus. 3D rack complements executable logic view. |
| SYS | All-running ABF digital twin with zones A/B/C, trolley/product loading, doors, evaporator fans, defrost heaters, valve/compressor stages, refrigeration paths, drain and panel states. Animated indicators follow engine state, include alarms and component inspection. Time chart for core probes, air/coil temperatures, pressure, flow, power/energy, phase and reason batch incomplete. Airflow paths qualitative unless separately validated quantitative airflow/CFD solver exists. |

Run sequence: sample sensors/feedback → PLC scan → electrical/hardwired state evaluation → actual actuator state → refrigeration and thermal plant → feedback next step. Immediate hardwired interruption within defined event resolution; avoid ordering that delays trip until PLC output changes. Define fixed solver timestep, event order, initialization, pause, single-step and accelerated UI clock; do not alter model physics with display speed. Record command, coil voltage, contact state, load, sensor, quality and time. Preserve run history across restart/reset through export/archive.

### RF and thermal model integrity

Keep honest classification **Reduced-Order Engineering Simulator** until independently validated. Document R448A property source or SIM table, units, absolute/gauge pressure, dew vs bubble, valid interpolation range, compressor model and envelope, capacity/flow assumptions, pressure drop if modeled, ambient and thermal loads. Component graph has explicit ports and flow paths; closed valves affect connected branches and transient inventory. Separate circuit inventories; prevent negative mass and invalid states. Improve component balances using independent flux integration/checks; do not use `receiver = total − others` and `Qcond = Qevap + Pcomp` as independent verification. If conservation imposed by construction, label it structural closure. Add independently computed balance checks, analytic limiting-case fixtures, external reference data when available, perturbation and sensitivity tests. If no suitable OEM/experimental reference, mark quantitative accuracy UNVALIDATED; no CFD or calibrated plant claim.

Thermal model: product mass, thickness, initial condition, air and coil temperature, door/infiltration, airflow availability, heat capacity/phase change or documented approximation; realistic response to fan loss and load changes. Track cumulative energy from time-integrated actual modeled load; record approximation. No forcing product temperatures to target by 12 h to make FAT pass. Batch completion requires all valid probes threshold, invalid probes block false completion. Mixed load and fault tests preserve baseline comparison. Record expected ranges from explicit SIM design and independently justified checks, not from copying actual output.

### Mandatory FAT and extended scenarios

Retain existing IDs RF-01/02, EL-01/02, PLC-01/02, SYS-01..04 and expectations from Simulator Requirements FAT. Execute each separate subcase with its own trace, not one aggregate checkbox. Extend with FA-01..08, defrost +8/timeout/high-limit/drip/fan delay, stuck contact, generic wire opening, invalid multimeter, bus failure, 3D state match, measurement/geometry and revision-change tests. SYS-01 nominal starts +5 °C and target threshold per baseline; 12 h records completion or overrun based on computed state. SYS-02 thicker fish/fan fault; SYS-03 blackout and staged restart; SYS-04 repeat runs at 1×/accelerated display, compare complete relevant event ordering, states and numeric trajectories within declared tolerances. Independent fixtures must reject a deliberately wrong implementation. Include separate test for invalid probe/no false complete and time acceleration not changing energy.

**G5 exit:** real executable FAT reports (scenario/revision/seed if applicable/initial state/stimulus/expected/actual/tolerance/tick/trace/evidence/status); four views tied to same runtime and 3D object IDs; no static PASS; invalid or unsupported conditions visible. Passing virtual FAT is not physical commissioning or validation of OEM equipment performance.

## 10. G6 — QTO, RAB AND SIMULATED PROJECT EXECUTION

Do not use displayed per-object BOM aggregate total as a summable object price; several BIM objects currently reference the same BOM item. Derive QTO from unique physical objects and segments with unit and measurement rules: net/gross panel area, cut piece lengths, pipe centerline vs actual cut length, fittings, supports, cable route + explicit allowances, terminals, components, labor and WBS items. Avoid double counting parent assemblies and children. Nonphysical envelopes and clearance layers excluded. Separate net, waste/allowance and purchase qty. Reconcile to existing B01–B24 and changes with traceable differences; flag unmodeled lump-sum quantities rather than invent a geometry match.

RAB fields: CostItemID, WBS, QTOItemID/ScopeRef, quantity/unit/rate, source/date/currency, tax basis, status, baseline revision, change ID, contingency policy. Compute material/labor subtotals and project total from unique rows. Historical QA review records six local lights base Rp4.035.039.500 and mitigation Rp4.800.000 direct + Rp720.000 contingency = projected Rp4.040.559.500 before tax; reconcile from source and approved/pending changes, do not hardcode as a target total. Current estimate, approved baseline, approved variations, pending variations, commitments and actual costs separated; avoid counting same transaction twice. Unknown price OPEN, SIM estimate tagged with basis/date. Changes propagate through quantities and cost impact without overwriting original baseline.

Add project execution register by WBS/object: planned vs actual dates and quantities, procurement/installation status, inspection/test, NCR/RFI, evidence and responsible role; use fictional records labeled SIM if demonstrating. Progress derived by documented weighting/quantity rules, not a random percentage slider. Drawings/BIM highlight status and pending inspections; no false physical progress claim. Scope for this milestone is functional local project data, not multi-user production ERP or live procurement.

**G6 exit:** sample geometry modification updates QTO and pending cost impact from one change, approval workflow changes current budget only when recorded; reconcile totals and prove no duplicated assembly costs. Export traceable QTO/RAB/change register CSV.

## 11. G7 — DOCUMENT CONTROL AND SIMULATED AS-BUILT

Provide versioned immutable release snapshots, revision history, drawing register with parent/subsheet, design data status distinct from document approval and test result, change impact list, comparison and transmittal. Persist through local reload with schema migration and backup/restore; do not rely only on volatile React state. User-confirmed project decisions have role/actor/date and references. No invented signatures, no auto release to IFC/construction. If backend/storage is not in scope, use local versioned files/IndexedDB and export/import; document limitations.

As-built is a separate installed-condition layer, not a button that renames design drawings. Record RedlineID, ChangeID, drawing/zone/object, design vs installed dimension/route/terminal, evidence reference, date, checker, disposition. Demonstrate fictional changes (e.g., revised spool route or support position with synthetic measurement) visibly marked SIM; require review before reconciliation. Regenerate affected drawing/model/terminal/QTO, rerun tests, preserve original design snapshot and redline history. Never label unverified field records physical as-built. Export `SIMULATED AS-BUILT` package plus register, model, schedules, QA and handover index. Physical commissioning/O&M/PLC backup marked not supplied where unavailable.

**G7 exit:** reproducible change/redline workflow with before/after evidence and stale outputs invalidated; reload/backup restore tested; complete simulated handover manifest with explicit limits.

## 12. G8 — INDEPENDENT QA GATE AND RELEASE PACKAGE

Implement QA across all phases, then full release gate. Provide `npm run lint`, `npm run build`, `npm run test` and documented FAT/QA commands (e.g., `npm run test:fat`, `npm run qa:release`); choose runner compatible with existing toolchain. Test engines independently of UI, add component/browser smoke tests where feasible. Real command exit codes; no `PASS` fallback on exception. Distinguish PASS, FAIL, NOT RUN, N/A (with reason), HOLD and STALE; a design status such as FOR REVIEW is not a test result. All checks tie to snapshot and artifact hash or version. Existing S10 static PASS rows must be removed. If tests cannot run inside AI Studio, implement scripts and state NOT RUN with exact external execution instructions.

| Gate | Evidence required |
|---|---|
| Data/schema | uniqueness, references, units, coverage, assumptions, I/O and terminal consistency; negative tests |
| Wiring | independent expected graph vs actual rendered endpoints, crossing/junction, labels, power/return, wire/core count, test faults and measurement |
| Drawing | actual SVG/PDF page size, frame, transformed font/line scale, title block, page count/orientation, clipping, readable labels, cross references, actual visual check; independent viewer if accessible |
| BIM | GLB re-open/import in separate viewer/parser, units, coordinate sample, object ID mapping, geometric dimensions, assembly and clearance, clash scope |
| Simulation | 10 original FAT + extended subcases; trace, timing, physical limits, independent analytical checks and explicit unvalidated assumptions |
| QTO/cost | uniqueness and reconciliation, geometry-driven sample, changes, tax/contingency and missing rates |
| Document control | revision reproducibility, stale artifact invalidation, persistence/restore, simulated as-built evidence |
| UI/build | working navigation, no critical console/runtime errors, responsive 3D controls, export and replay; build/lint logs |

For PDF validation, improve existing auditA3/A2 functions instead of discarding real checks: parse actual final bytes across pages, account for transformations and compressed streams, compare against registered page sizes and scales; check vector content and readability at actual size. Require visual inspection separately from programmatic audit. For GLB validate hierarchy, asset units and sampled coordinates; if no independent viewer, mark that inspection NOT RUN. No claim of complete IFC or DWG support without genuine files. Recheck all registered sub-sheets, not only first preview page. Provide output-level corruption fixtures to ensure gate fails when an artifact is wrong. No status green simply because export returned a blob.

Release folder/package (generate actual artifacts where supported, document exact omissions):

```text
ABF10T_<release>/
  00-manifest/      # source commit/archive, snapshot, versions, status, file checksums
  01-engineering/   # canonical data, sources, SIM assumptions, decisions, RFI/change
  02-shop-drawings/ # vector PDF drawing book + individual SVG/PDF + register
  03-assemblies/    # assembly book, exploded views, cutting/BOM/installation schedules
  04-bim/           # GLB, object/port/assembly schedules, clash and unit reports
  05-electrical/    # wire/core/terminal list, device registry, IO, cause-effect
  06-simulation/    # FAT matrix, per-test trace, trends CSV, event logs, model limitations
  07-qto-rab/       # quantities, cost, revision impact, SIM execution records
  08-as-built/      # simulated redline and handover package
  09-qa/            # measured checks, actual logs, unresolved findings and NOT RUN
  10-source/        # code/lockfile/build and test instructions or exact recoverable commit
```

## 13. IMPLEMENTATION ORDER AND CHECKPOINT RESPONSE FORMAT

G0 baseline → G1 data → G2 Fan A vertical slice → G3 full panel/PLC → G4 drawings/BIM assembly → G5 integrated 3D simulations → G6 cost/execution → G7 simulated as-built → G8 release. QA runs continuously. Dependencies must pass for affected scopes; parallel independent work is allowed. If a gate is blocked by missing source, implement unaffected functions, show impacted HOLD, state exactly what reference is needed. Do not stall the entire fictional case study for every absent OEM detail: documented SIM alternatives are permitted for virtual verification, never real physical approval.

After every implementation turn, update a persistent continuation report (`engineering/implementation-status.md` or equivalent) and return this concise status:

```text
ACTIVE GATE / SNAPSHOT:
IMPLEMENTED (actual files changed):
ENGINEERING DECISIONS / SIM ASSUMPTIONS:
TESTS EXECUTED (commands, exit codes, results, evidence paths):
NOT RUN / FAIL / HOLD / STALE:
REGRESSION CHECK:
ARTIFACTS GENERATED (actual paths):
NEXT GATE AND EXACT NEXT TASK:
```

Do not report percentages without measured denominators. Do not merely describe the planned architecture and stop. Do not spend the first session on dashboard styling. First action: inspect current code and references, establish G0 checkpoint, implement G1 canonical-data foundation, then build the complete G2 Fan A physical vertical slice and prove it. Preserve current usable outputs until replacement passes relevant checks. Continue sequentially to the target release. Every phase is part of this brief, but no gate may be claimed complete before its objective evidence exists.

**Final acceptance definition:** a reviewer can select a tag on a drawing or 3D object, trace actual modeled physical connections/ports and parts, inspect the assembly dimensions and schedules, run a meaningful fault or operating sequence, identify the effect on system/QA/QTO/RAB, and reproduce the result from the frozen snapshot. The project is a controlled engineering simulation case study. All outputs carry the simulation-only marking; no claim of field installation approval, certified IEC/SNI compliance, independent OEM validation or physical as-built unless separately supported by evidence and authorization.
