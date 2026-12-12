# ABF-10T Engineering Studio — continuation checkpoint G2.1
Date: 12 December 2026 | Software milestone Rev02 | Engineering baseline Rev01.1 SIM-FROZEN
**SIMULATION ONLY — NOT FOR CONSTRUCTION**

## Source baseline and migration
The owner-provided latest application export is `abf-10t-engineering-studio (3).zip` (119 ZIP entries including directories and AI Studio artifacts). Archive SHA-256: `0ca600b3d77db7c59dae38a22f58e18b54c04989547743c5c1af4d5d0b9ec043`.
This documentation commit does not contain the application source. Import the original export or its prepared repository overlay before attempting implementation. Do not reconstruct an application from Markdown. Place the application files (src/, public/, package.json, bun.lock, Vite config, engineering/, qa/) at repository root, preserving the existing engineering document folders and root README. Never commit real .env files, keys, node_modules, build output or AI Studio private session logs. Confirm rights to publish reference images before pushing to this public repository.

## Governing documents and precedence
- [Master drafting SOP](../../00-Engineering-Standards/SOP-ENG-DRF-001_Master_Drafting_Standard_Rev00.md): FOR REVIEW; apply as case-study standard, not formal construction approval.
- [Design Freeze](../../ABF10T-Rev01/engineering/ABF10T_Rev01_Design_Freeze.md): existing engineering baseline; retain RFI/change control, D01–D06, P01–P05 and ELQA-01 dispositions.
- [Master Implementation Brief Rev02](ABF10T_Implementation_Brief_Rev02.md): governing development specification.
- [G2.1 Corrective Brief Rev00](ABF10T_G2.1_Independent_Audit_Corrective_Brief_Rev00.md): mandatory corrective addendum; this checkpoint supplements it, not a replacement.
- Source export's engineering/implementation-status.md is stale (CP0 and historical FNV1A). Reconcile with actual source before continuing.

## Latest independent review disposition (carried forward from ZIP 3 review)
| Checkpoint | Status |
|---|---|
| CP0 | Core reproduction completed; referenced reproduction log/report absent from exported ZIP |
| CP1 | Core hash tests passed; stale-output rejection still to be demonstrated |
| CP2 | Core solver tests passed within pilot model |
| CP3 | ACTIVE — drawing implementation and integration incomplete |
| CP4 | OPEN — output validation incomplete |
| CP5 | NOT VERIFIED — full regression/FAT/export checks outstanding |
| G3 | HOLD |
| G4–G8 | PENDING |

Prior independent review reported 10 original + 7 hash + 10 solver tests passing (27 total), with fault sweep over 57 physical wires and 41 conductive elements. Original E-stop and three coil-open regressions passed. Preserve this functionality. Full SHA-256 snapshot reported: `23ac6b996310d85fbedb783d7c049cfcddd0e3a9887f26785cb10b1882f3a6e4`. Recompute on actual imported source. These are prior audit findings, not tests executed by this documentation update.

## Open findings and exact next actions
1. CP3 / NCR-002: in src/engine/drawing/fanAPilotA3Sheets.ts, buildS02Plan through buildS06Plan use palette c without passing it; fix signature and callers. Correct c.warn undefined property in S08. Generate all eight sheets and inspect actual SVG/PDF. The new module must be connected to the UI, drawing router and export routes; do not leave it unused.
2. Verify 57 physical wires accounted for, one owning render per wire; continuation references may repeat only as non-owning references. Check endpoints, actual geometry, IEC symbols/anchors, routing, junctions, cross-sheet references, wire IDs and print legibility. The legacy generator rendered only 42 wires. Complete terminal plan, dimensioned MCC assembly, wire/cable/core schedules and interactive 3D panel inspection. Use SIM_PROVISIONAL and HOLD_VENDOR_OEM where appropriate.
3. CP4 / NCR-003: verifyFanASchematicEndpoints falsely passes when WIR-F3A-IN is deleted. Compare expected independent connection set with actual rendered SVG/output, reject missing, duplicate, unexpected and mismatched connections, invalid references and stale snapshot. Add mutation and export corruption tests. Remove hardcoded PASS on legacy EL-003 S10.
4. Include runAllTests.ts, g21HashTests.ts, g21SolverTests.ts and new drawing tests in npm test and qa:release. Run type check/build and actual export checks; record exit codes, artifacts, failures and limitations. Full Virtual FAT not independently confirmed; rerun original 10 scenarios with evidence. Do not substitute static labels for executed tests.
5. Update engineering/implementation-status.md with actual checkpoint, full active SHA-256, changed files, NCR evidence and next action. Generate qa/g2.1-corrective-action-report.json and required brief evidence. Do not fabricate missing CP0 reports; regenerate from appropriate historical source or mark unavailable.
6. Submit READY_FOR_INDEPENDENT_REVIEW only after CP3–CP5 evidence satisfies the corrective brief. NCR-001 and NCR-004 core corrections verified in prior review, but formal closure pending. NCR-002 and NCR-003 remain OPEN. G3 HOLD until independent acceptance. No scope expansion or unnecessary rewrites of working solver/hash.

## AI Studio continuation command
After importing actual source, execute this instruction:

Read the repository README, the governing documents and this continuation checkpoint. Upgrade the existing source in place; do not rebuild from scratch. Reconcile the stale source status against the actual imported files. Start at CP3, fix the drawing generator runtime errors and integrate the new eight-sheet pilot generator into UI and SVG/PDF export. Complete CP3, CP4 and CP5 sequentially according to the G2.1 brief. Preserve the verified graph solver and canonical SHA-256 implementation, frozen engineering baseline and existing features. Use actual execution evidence and honest status; do not self-approve G2.1. Maintain G3 HOLD pending independent acceptance.

All outputs: SIMULATION ONLY — NOT FOR CONSTRUCTION.
