# Air Blast Freezer 10T

## Latest development checkpoint — Rev02 / G2.1 (12 December 2026)

**CP3 ACTIVE · NCR-002/003 OPEN · G3 HOLD.** Start with the [continuation checkpoint](ABF10T-Rev02/engineering/ABF10T_G2.1_Continuation_Checkpoint.md), [Master Implementation Brief Rev02](ABF10T-Rev02/engineering/ABF10T_Implementation_Brief_Rev02.md) and [G2.1 Corrective Brief Rev00](ABF10T-Rev02/engineering/ABF10T_G2.1_Independent_Audit_Corrective_Brief_Rev00.md). Preserve Rev01.1 SIM-FROZEN. This checkpoint documents the latest owner export ZIP (3). If `package.json` and `src/` are absent, import the source overlay at repository root before implementation. If they are present, resume the existing application in place. Do not regenerate from scratch. The older drafting instructions below are retained as historical engineering context.

## Master engineering drafting standard

[SOP-ENG-DRF-001 — Master Industrial Engineering Drafting Standard Rev.00](00-Engineering-Standards/SOP-ENG-DRF-001_Master_Drafting_Standard_Rev00.md) — standar induk lintas proyek untuk shop drawing 2D, BIM 3D, electrical/PLC, document control dan QA/QC. Status **FOR REVIEW**; berlaku setelah pengesahan. Untuk ABF, gunakan bersama Annex B, Design Freeze Rev01.1 dan execution brief/addendum proyek. Baseline engineering dan status review yang sudah ada tidak berubah; konflik ditangani melalui RFI/change control. Seluruh keluaran case study wajib bertanda `SIMULATION ONLY — NOT FOR CONSTRUCTION`.

## Paket drafting aktif • Rev01.1

Simulasi ABF untuk 10.000 kg ikan utuh per batch. Mulai dari **ABF10T-GA-001-S01**, A2 landscape 594 × 420 mm, skala 1:50.

1. Gunakan [Design Freeze Rev01.1](ABF10T-Rev01/engineering/ABF10T_Rev01_Design_Freeze.md) untuk geometri, equipment dan tag master.
2. Salin prompt dari bagian terakhir [Addendum Standar Gambar Rev01.1](ABF10T-Rev01/drawings/ABF10T_Drawing_Standard_Addendum.md) ke Google AI Studio.
3. Gunakan [register 13 gambar dan dependensi Rev00](ABF10T-Rev00/engineering/ABF10T_Rev00_Planning_Brief.md) untuk urutan lembar berikutnya.

Keluaran GA-001 meliputi SVG vektor A2, daftar asumsi dan tabel tag master. Catat lokasi dan ukuran setiap clash untuk review.

## Simulator dan virtual FAT

Empat workspace wajib: uji aliran refrigeran, uji panel electrical berbasis wiring IEC, uji PLC dan All Running ABF. [Lingkup implementasi dan 10 skenario penerimaan](ABF10T-Rev01/engineering/ABF10T_Simulator_Requirements_FAT.md).
