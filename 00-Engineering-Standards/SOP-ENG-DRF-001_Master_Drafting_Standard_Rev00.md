# STANDARD OPERATING PROCEDURE (SOP)
# MASTER INDUSTRIAL ENGINEERING DRAFTING STANDARD
## Standar Pembuatan, Pemeriksaan dan Output Shop Drawing 2D & Model 3D/BIM

| Document control | Keterangan |
|---|---|
| Nomor dokumen | SOP-ENG-DRF-001 |
| Revisi | 00 |
| Tanggal penyusunan | 11 Desember 2026 |
| Status | FOR REVIEW — usulan standar internal, berlaku setelah pengesahan |
| Pemilik dokumen | Engineering / Document Control |
| Berlaku untuk | Drafter, BIM Modeler, Engineering Coordinator, Reviewer, pelaksana berbasis AI |
| Lingkup | Industrial refrigeration, coldroom, cold storage, ABF, tube/flake ice machine, machinery, mechanical fabrication, piping, electrical panel, PLC dan automation |
| Bahasa | Label gambar teknis Inggris; catatan Indonesia; bahasa kontrak dapat mengatur lain |
| Dibuat / diperiksa / disetujui | Diisi personel berwenang; tidak boleh menggunakan persetujuan fiktif |

**Prinsip utama:** satu basis engineering, satu identitas objek, satu konvensi drafting, output yang dapat diperiksa, dan tidak ada klaim kelulusan tanpa bukti.

**Batas SOP:** ini standar produksi dan pemeriksaan dokumen, bukan pengganti perhitungan engineering, desain keselamatan, persetujuan OEM, atau ketentuan hukum. Berlaku untuk proyek nyata dan case study dengan status release yang berbeda. Case study harus bertanda `SIMULATION ONLY — NOT FOR CONSTRUCTION` pada setiap gambar dan paket ekspor.

## 1. Tujuan

1. Menjamin konsistensi grafis, informasi, simbol, skala, penomoran dan mutu hasil gambar lintas proyek dan aplikasi.
2. Menghasilkan gambar yang cukup rinci untuk menjelaskan fabrikasi, perakitan, instalasi, inspeksi dan pemeliharaan sesuai tingkat kematangan yang disetujui.
3. Menjaga sinkronisasi antar GA, detail, P&ID, wiring, PLC, model 3D, schedule dan quantity takeoff (QTO).
4. Mencegah clash, kesalahan dimensi, koneksi terputus, thermal bridge, kondensasi, risiko drain membeku serta akses servis yang tidak tersedia.
5. Memastikan keluaran dapat diperiksa ulang tanpa bergantung pada UI, perangkat lunak tertentu atau pembuat awal.

## 2. Referensi dan hierarki persyaratan

### 2.1 Register acuan

Edisi berikut adalah acuan awal yang diidentifikasi dari katalog penerbit; status adopsi SNI, amandemen, lisensi, klausul dan edisi kontraktual harus diverifikasi dalam register standar tiap proyek. Daftar ini tidak menyatakan bahwa seluruh ISO otomatis telah diadopsi sebagai SNI.

| Acuan | Lingkup penggunaan |
|---|---|
| ISO 5457:1999 + Amd 1:2010 | Format dan tata letak lembar |
| ISO 7200:2004 | Field identifikasi dokumen dan title block |
| ISO 128-1:2020; ISO 128-2:2022 | Prinsip representasi dan konvensi garis |
| ISO 3098-1:2015 | Lettering |
| ISO 5455:1979 | Skala gambar |
| ISO 129-1:2018 + Amd 1:2020 | Penyajian dimensi dan toleransi |
| ISO 5456-2:1996; seri ISO 5456 terkait | Proyeksi orthographic dan axonometric |
| ISO 14617-1/-2:2025; ISO 15519-1:2010 | Simbol dan diagram proses |
| IEC 60617 database | Simbol diagram elektroteknik |
| IEC 61082-1:2014 | Penyusunan dokumen elektroteknik |
| IEC 81346-1:2022 dan bagian terkait | Struktur sistem dan reference designation |
| IEC 60445:2021 + Amd 1:2026 | Identifikasi terminal dan konduktor |
| IEC 60204-1:2016 + Amd 1:2021 | Kelistrikan mesin dalam lingkupnya |
| IEC 61131-3:2025 | Bahasa program PLC; gunakan subset yang didukung perangkat |
| SNI 0225 (PUIL 2020, bagian relevan beserta revisinya) | Persyaratan instalasi listrik Indonesia, verifikasi applicability |
| IEC 61439 seri terkait; IEC 60529 | Assembly LV dan IP enclosure, sesuai lingkup |
| ISO 2553; ISO 1101; ISO 2768 bagian yang berlaku | Simbol las, toleransi geometrik dan toleransi umum jika ditetapkan engineer |
| ASHRAE Handbook—Refrigeration 2026; OEM installation/application manuals | Refrigeration piping, insulation, cold facility, service and installation requirements |
| BIMForum LOD Specification 2025 | Definisi kebutuhan geometri per elemen, LOD 350 untuk koordinasi |
| ISO 19650 seri terkait; IFC (ISO 16739 seri terkait) | Manajemen informasi BIM dan pertukaran model jika dipersyaratkan |

### 2.2 Urutan pengendalian

1. Peraturan wajib dan keselamatan yang berlaku; persyaratan kontrak yang tidak bertentangan dengannya.
2. Design basis, perhitungan dan data teknis yang telah disetujui, termasuk OEM sesuai lingkup.
3. Standar teknis yang ditetapkan dalam project standards register.
4. SOP ini sebagai konvensi internal; project annex untuk kebutuhan khusus; execution brief sebagai instruksi deliverable dan pengujian.

Konflik tidak diselesaikan dengan asumsi drafter. Terbitkan RFI (Request for Information), catat pihak yang harus memutuskan, hentikan bagian terdampak hingga ada disposisi. Tidak boleh mengubah proteksi, kapasitas, refrigeran, ukuran, material atau PLC hardware tanpa change control.

### 2.3 Arti kata dan penetapan internal

`WAJIB` = acceptance requirement; `SESUAI PROYEK` = ditentukan basis/annex; `N/A` = hanya dengan alasan dan persetujuan reviewer; `REKOMENDASI` = bukan syarat release kecuali diadopsi. Margin, layer, warna, kode gambar, tata letak dan ambang QA di bawah merupakan konvensi internal terpilih, bukan klaim bahwa semua angka tersebut diwajibkan ISO/IEC.

## 3. Peran, input dan workflow

| Peran | Tanggung jawab |
|---|---|
| Project owner / PM | Mengunci scope, menerima perubahan, menyetujui release sesuai kewenangan |
| Discipline engineer | Menetapkan dan memverifikasi perhitungan, material, proteksi, interface, spesifikasi dan batas desain |
| Drafter / modeler | Menerjemahkan input menjadi drawing/model; QC mandiri; RFI bila ada gap |
| BIM coordinator | Shared coordinates, interface, clash, clearance, issue register |
| Checker / reviewer | Pemeriksaan independen, verifikasi evidence, closure |
| Document control | Register, revisi, transmittal, file final, arsip dan superseded copy |
| AI execution tool | Membuat dan menguji output berdasarkan input; tidak memiliki otoritas approval engineering |

### 3.1 Input minimum sebelum drafting

- Project design basis (scope, capacity, operating conditions, units, design codes, exclusions).
- Approved architecture/site survey atau synthetic scene basis untuk simulasi; datum, origin, level, grid dan tie-in.
- Equipment register (tag, service, manufacturer/model, dimensions, nozzles, terminals, weight, mounting, clearance, source/revision).
- Mechanical details dan material; P&ID basis, line list, piping class, valve/instrument schedule, drain/water basis.
- Electrical load schedule, supply/earthing, protection, cable sizing, enclosure/layout, terminal details, I/O mapping, cause & effect, approved control narrative.
- Drawing register, model element register, interface matrix, output format, toleransi dan release criteria.

Input nyata yang belum tersedia diberi `OPEN / HOLD`, tidak dianggap final. Untuk case study, engineer/owner boleh menetapkan angka simulasi dengan logika yang terdokumentasi, `SIMULATED` atau `ASSUMED-APPROVED`, sumber, batas penggunaan dan revisi. Tidak boleh membuat model order code OEM, sertifikat atau tanda tangan fiktif.

### 3.2 Single source of truth (SSOT)

Tetapkan satu dataset/master model terkendali. Setiap objek menggunakan ID stabil; tag operasional boleh mengikuti project convention. Minimal tabel: equipment, ports/nozzles, line, route, fittings, supports, electrical devices, terminals, nets/wires, cables/cores, PLC tags, drawing views, BOM, change register. Setiap tabel memiliki ID unik, relasi valid, satuan, sumber, revisi, status dan penanggung jawab.

Alur wajib: `Approved inputs → normalized master data → coordinated model/schematic connectivity → drawings & schedules → QTO/BOM → QC → release`. Diagram logis boleh dibuat sebelum model fisik. Gambar plan/elevation/section/isometric harus berasal dari geometri yang sama dengan model koordinasi, atau ada reconciliation yang terukur; simbol skematik tidak perlu berasal dari mesh 3D. Perubahan dimensi/route/tag memicu regenerasi atau pemeriksaan ulang seluruh output yang terdampak. Dilarang menyimpan geometri berbeda hanya untuk membuat gambar tampak benar.

### 3.3 Urutan kerja

Input freeze → preliminary GA/P&ID/SLD → interface review → coordinated 3D & detailed connectivity → detail drawings → QTO → checker → interdisciplinary review → export/print QC → transmittal. Iterasi diperbolehkan, tetapi rilis wajib menutup ketidaksesuaian. Gambar existing, proposed dan demolition harus dibedakan jika relevan.

## 4. Standar grafis 2D universal

### 4.1 Sheet, layout dan title block

| Ukuran | Lebar × tinggi landscape (mm) | Penggunaan |
|---|---:|---|
| A3 | 420 × 297 | Default lapangan dan detail |
| A2 | 594 × 420 | GA mesin, panel, layout padat |
| A1 | 841 × 594 | Denah plant atau koordinasi besar |
| A0 | 1189 × 841 | Hanya dengan kebutuhan/approval proyek |

Margin internal kiri 20 mm, atas/kanan/bawah 10 mm. Frame continuous 0.70 mm. A3 area di dalam frame 390 × 277 mm. Origin sheet untuk generator SVG: pojok kiri atas, x kanan/y bawah; frame A3 x=20, y=10, width=390, height=277. Title block kanan bawah, lebar 180 mm tinggi 55 mm untuk A3 (x=230, y=232), boleh diperbesar untuk proyek dengan field tambahan. Gunakan grid/zones bila perlu, revision table di atas title block atau tempat terkontrol. Seluruh view, notes, schedule dan legend berada dalam area yang dialokasikan, tidak menabrak title block. Minimum jarak antarkelompok 5 mm pada kertas; pengecualian junction/annotation yang memang disengaja.

Title block: identitas organisasi/logo yang sah; nama proyek/lokasi atau virtual site; judul; disiplin; drawing ID; revision; sheet n/N; skala utama atau AS SHOWN; satuan; ukuran kertas; simbol proyeksi jika orthographic; status; tanggal ISO YYYY-MM-DD; drawn/checked/approved; referensi baseline/revisi. Revision history mencatat revisi, uraian, tanggal dan pihak. Jangan isi nama atau paraf fiktif. Case study wajib stamp simulasi, juga pada continuation sheets.

### 4.2 Drawing numbering dan file name

Format internal: `<PROJECT>-<DISC>-<NNN>`; continuation `<DRAWING-ID>-S02`, `-S03`, dst., dengan `S01` dipakai konsisten apabila ada beberapa lembar. Revisi di metadata dan nama file, bukan ID dasar. Contoh `TIM1000-EL-003-S02_R04.svg`. Project lama boleh mempertahankan ID yang telah terkunci dengan mapping; jangan renumber tanpa persetujuan.

| Kode | Disiplin |
|---|---|
| GEN | General, cover, drawing list, symbols |
| ARC | Architecture, insulated envelope |
| STR | Structure and supports |
| GA | General arrangement / overall views |
| ME | Mechanical and fabrication |
| RF | Refrigeration |
| PL | Water, plumbing, drainage |
| EL | Electrical power, panel, wiring |
| AU | Automation, PLC, instrumentation |
| BIM | Model coordination and visualization |
| DO | Schedules, BOM/QTO and records |

### 4.3 Layer, lineweight, CTB/STB

Geometry model space 1:1 dalam mm. Plot style internal berikut adalah baseline; detail dapat memakai pasangan tebal/tipis yang konsisten dan disetujui. CAD color ACI bukan warna konduktor fisik. Output cetak default monochrome dengan existing halftone; output koordinasi boleh berwarna dengan legend. Jangan hanya mengandalkan warna untuk membedakan service.

| Layer contoh | ACI | Plot mm | Ltype / peran |
|---|---:|---:|---|
| GEN-BORDER | 7 | 0.70 | continuous, frame |
| ARC-EXST | 8/9 | 0.13/0.18 | continuous halftone |
| ARC-PANEL-CUT | 7 | 0.70 | continuous, cut boundary |
| ARC-PANEL-VIS | 7 | 0.50 | continuous |
| STR-MEMBER / ME-OUTLINE | 7 | 0.50 | continuous |
| ME-DETAIL | 7 | 0.25 | continuous |
| RF-SUCTION | 5 | 0.50 | continuous + line tag |
| RF-LIQUID | 3 | 0.35 | continuous + line tag |
| RF-DISCHARGE / RF-HOTGAS | 30/6 | 0.35 | continuous + distinct tag |
| PL-DRAIN / PL-WATER | 4 | 0.35 | continuous + service tag |
| EL-TRAY / EL-CONDUIT | 1 | 0.35 | continuous |
| EL-POWER | 7 | 0.35 | continuous |
| EL-CONTROL / AU-SIGNAL | 7 | 0.25 | continuous or specified signal linetype |
| GEN-HIDDEN | by discipline | 0.25 | dashed |
| GEN-CENTER | 6 | 0.18 | chain thin |
| GEN-SECTION | 6 | 0.50 at ends / 0.25 intermediate | cutting-plane indicator + arrows |
| GEN-DIM / GEN-HATCH / GEN-LEADER | 2/8 | 0.18 | continuous thin |
| GEN-TEXT | 7 | 0.18/0.25 | legible |
| BIM-CLEARANCE | 2 | 0.18 | dashed/transparent, nonphysical |
| GEN-REV | 1 | 0.35 | revision cloud |

Lineweight adalah tebal cetak, bukan tebal dunia model. Ltype scale, dash spacing, hatch spacing, dimension style dan text height harus konsisten di kertas. Untuk SVG/PDF gunakan transform atau non-scaling-stroke yang menghasilkan tebal fisik terverifikasi; jangan menganggap stroke model otomatis benar saat viewport diskalakan. Layer 0 hanya untuk definisi block sesuai convention; hindari override manual kecuali terdokumentasi.

### 4.4 Lettering, dimension, scale

- Font teknis konsisten (ISO-style CAD font/Arial atau ekuivalen yang tersedia dan terbaca); uppercase untuk title, labels dan notes, kecuali case-sensitive tag/model/unit. Jangan ubah simbol satuan atau part number.
- Tinggi nominal di kertas: 2.5 mm minimum untuk notes/dimensions/terminal label, 3.5 mm subjudul, 5.0 mm judul. Ukur glyph aktual/hasil cetak, jangan menyamakan CSS font-size dengan cap height. Jika tidak muat, continuation sheet, bukan memperkecil di bawah minimum.
- Gunakan scale ratio 1:1, 1:2, 1:5, 1:10, 1:20, 1:25 (konvensi tambahan internal), 1:50, 1:100; 2:1, 5:1, 1:200 atau skala lain jika perlu dan disetujui. `NTS` untuk diagram simbolik tanpa makna ukuran fisik. Jika campuran skala: AS SHOWN dan label setiap view.
- Catatan wajib: `ALL DIMENSIONS IN MILLIMETRES UNLESS OTHERWISE SPECIFIED. DO NOT SCALE DRAWING.` / ekuivalen Indonesia. Dimensi geometri mm, elevasi dapat m jika diberi unit/datum; pressure, voltage, flow, temperature dan pipe nominal size mengikuti schedule serta satuan yang jelas.
- Dimensi dari model/approved data; tidak override text untuk menyembunyikan ketidakcocokan. Tampilkan overall, datum-to-feature, center-to-center, clear opening, mounting, interface, diameter/radius dan elevasi. Hindari dimensi redundan atau chain yang menghasilkan akumulasi toleransi tidak terkendali. Dimensi referensi diberi REF jika diperlukan.
- Toleransi ukuran, geometric tolerance, fits, finish dan weld berasal dari engineer/designer; tidak otomatis berlaku satu nilai pada semua objek. Gambar pressure part wajib melalui engineer spesialis.
- Default first-angle projection untuk detail mekanikal: top di bawah front, right-side di kiri front, left-side di kanan; simbol proyeksi wajib. Denah arsitektur/plant memakai orientasi grid/north yang disepakati. Jangan mencampur first/third angle. Isometric/axonometric diberi orientasi dan metode scale/projection yang benar; jangan menyatakan true length dari foreshortened view tanpa definisi.
- Section marker, arrow, detail callout, break line, datum, centerline, hatch dan revision cloud wajib sesuai fungsi. Setiap marker mengarah ke view/sheet yang benar.

### 4.5 Drawing readability & vector contract

White paper, black text/line sebagai default; dashboard dark mode tidak boleh membuat plot gelap. Background UI tidak ikut ekspor. Gambar wajib dapat dibaca pada actual size 100%; zoom vektor tidak pecah. Dilarang screenshot canvas sebagai pengganti shop drawing vektor. Elemen harus berada dalam frame; label tidak menimpa garis, kecuali menggunakan leader atau mask yang disengaja. Simbol dibentuk dari library yang konsisten; custom symbol wajib masuk legend dan tidak boleh mengklaim sebagai simbol standar bila bukan. Skala viewport diperiksa menggunakan panjang referensi: 1000 mm pada 1:10 = 100 mm pada kertas. Dimensi sheet PDF/SVG benar secara fisik, bukan sekadar aspect ratio.

## 5. Paket gambar per disiplin

Register ini adalah minimum untuk scope terkait. Proyek mesin tidak wajib menghasilkan gambar insulated room jika tidak ada. Setiap item wajib dibuat atau dicatat N/A dengan alasan; beberapa jenis boleh digabung jika tetap terbaca dan seluruh informasi tersedia. Gambar layout tidak boleh diganti tabel; schedule adalah deliverable tersendiri.

| Jenis | Output minimum |
|---|---|
| GEN | Cover, drawing list, general notes, symbols/legend, abbreviations, basis/status, revision register |
| GA | Overall plan/front/side, isometric, grid/datum, overall & interface dimensions, operating and service envelope |
| ARC | Panel layout/module numbering, sections, floor/ceiling, door and penetrations, joinery & finishes |
| STR | Frame/support layout, member schedule, foundation/anchor/mounting, sections, load interface |
| ME | Assembly, exploded/balloon, part details, sectional/cutaway, fabrication and installation details |
| RF | P&ID, equipment/piping plan and elevations, isometric/spool where required, line list, fittings, supports, penetration, insulation |
| PL | Water flow diagram, water/drain routing plan & elevations, slopes, heat trace where required, details and schedule |
| EL | SLD, load schedule, power/control/safety circuits, panel GA and internal/door layout, terminal & point-to-point, field connection, cable/wire, earthing, BOM |
| AU | Control narrative, cause & effect, I/O list, PLC hardware & wiring, ladder/function logic, HMI/instrument schedule, network topology if applicable |
| BIM | Integrated isometric, object register, discipline views, clearance and clash report, export/model data |
| DO | BOM/QTO, document register, revision/change register, QC evidence and handover manifest |

### 5.1 Mechanical & fabrication drawings

- GA: true equipment outlines (not just boxes) at required detail, base/skid, mounting hole pattern, nozzle orientation and elevations, footprint, weights/CG/lifting interface if approved, assembly/access clearances.
- Part drawing: part number, material grade/section/thickness, stock/finished dimensions, hole/slot patterns, bend allowance where applicable, finish, tolerance, weld/joint reference and quantity. Show hidden geometry or section for internal parts. Hollow sections and hollow vessels shall not be modeled/drawn solid when internal geometry is required.
- Assembly drawing: datum, orientation, fasteners, gasket/seal, exploded view + balloons linked to BOM, assembly interface, inspection dimensions; sections through actual assembly rather than repeating generic template.
- Fabrication details: cut list, weld type/symbol/size/length per approved design, bolt grade and torque only from approved data, corrosion protection and food-contact finish where applicable. No invented weld/pressure design.
- Support and anchors: member IDs, baseplate/holes, attachment and structural load path, elevation and installation access. Engineer approves capacity, load combinations, weld/anchor sizing. Coordinate removal path and door swing.

### 5.2 Refrigeration & piping

- P&ID: equipment tags; service/line IDs; size and material reference; flow arrows; isolation, check, solenoid and control valves; instruments, sensing/signal connections; relief/vent/drain and destinations; off-sheet references; legend. Logical/signal connection visibly differs from physical line. Crossing without junction versus actual tee must be unambiguous. P&ID is NTS and not routing proof.
- Layout: plan/elevation/sections from coordinated route, line tags, dimensions from datum, nozzle centerlines, centerline elevations, slope direction/value where required, insulation OD, fittings and support locations. Nozzle-to-pipe connection must be continuous; elbow/tee/reducer represented physically where needed, not merely polyline corner.
- Isometric: origin/tie-in, line number, directional orientation, cut/center-to-center dimensions, elevations, fitting takeout and weld/joint IDs when spool is required, material list and support tags. Avoid duplicate length accounting; distinguish centerline length, cut length and purchase allowance.
- Line list: service, from/to ports, DN/OD/schedule or wall thickness, material/class, insulation/cladding, design/operating limits, slope and support basis, drawing and revision. Design pressures, test pressure, oil traps, riser configuration, relief sizing and line sizes require approved engineering/OEM data.
- Insulation: model actual pipe OD + insulation + cladding; show vapor retarder continuity, joints, insulated supports, expansion/penetration and thermal break. Reserve service access for valve, filter, sight glass, oil service and compressor removal. Do not rely on centerline only for clash clearance.
- Water/drain: indicate source, destination, flow, isolation/backflow provisions if required, tank level/sensor, overflow, purge, drain cleanout, slopes, frost protection and interfaces; depict waste/food-contact separation per approved design.

### 5.3 Electrical drawings — panel-ready documentation

Use IEC 60617 symbols and IEC 61082 conventions. This package must support point-to-point assembly in the declared scope; a schematic box with a list of parts is insufficient. For real fabrication, engineer must approve protective coordination, short-circuit ratings, earthing, cable sizing, safety and assembly requirements first.

| Drawing family | Mandatory content |
|---|---|
| EL-SLD | Source(s), voltage/frequency, earthing system, incoming/outgoing, protection ratings, feeder IDs, load reference, PE/N separation or approved architecture |
| EL-POWER | L1/L2/L3/N/PE where applicable, poles, fuses/CB, contactor main poles, overload, motor/drive, power terminal numbers and wire/cable IDs |
| EL-CONTROL | Control source/returns, protection, actual relay/contact symbols, coils, interlocks, start/stop/reset, timers, terminal/coil voltage, cross-reference |
| EL-SAFETY | Safety function boundaries, E-stop/safety relay/feedback/reset, independent safety channels, interlock and external interfaces as approved; ordinary PLC logic not assumed safety-rated |
| EL-PANEL-GA | Overall enclosure, door swing, clearance, mounting/cable entry, enclosure rating, weight/mounting where required |
| EL-PANEL-INTERNAL | Mounting plate, true-size device footprints, DIN rail, duct, terminal strips, PE/N bars, spacing, dimensions, segregation, heat dissipation and service access |
| EL-DOOR | HMI, buttons, lamps, selector cutouts, nameplates and door bonding/flexible wiring as applicable |
| EL-TERMINAL | Terminal strip order, actual terminals, jumpers, fuses/disconnects, PE, shield, internal/external sides, spares and destination |
| EL-P2P | Every conductor end-to-end: source device:terminal, destination device:terminal, wire ID, net, cross-section, color/function, ferrule, reference |
| EL-FIELD | Panel-to-field/JB connections, cable/core IDs, gland, shield treatment, motor/valve/sensor terminals, remote panel interface |
| EL-PLC-WIRING | Per module DI/DO/AI/AO, supply/common, physical terminal, channel/address, signal type, source/sink, fusing/isolation, shield, loop supply and field devices |
| EL-EARTHING | PE/bonding layout, enclosure/door/motor/frame, terminal/bar, connection method and conductor size from design |
| EL-SCHEDULE | Load, breaker, terminal, wire, cable/core, device and electrical BOM schedules reconciled to drawing |

Drawing reading convention: power flow top-to-bottom, control rails and logic left-to-right where appropriate, reference grid/column/rung numbering consistent. Show contacts in documented normal/de-energized condition (process switches state defined explicitly); distinguish coil/contact/pole, NO/NC and mechanically linked contacts. Label device tag beside symbol, physical pin numbers at connection points, wire ID at termination and branch, voltage/domain at potential rail and continuation. Cross-reference every auxiliary contact to device coil and vice versa; off-page potential arrows must resolve uniquely. Junction dots only where electrically connected. Physical terminals must come from OEM or approved virtual terminal model, never infer an exact vendor pinout from a generic symbol.

Wire/net policy: net ID identifies equipotential connectivity; wire ID identifies actual conductor segment. Multi-terminal nets can contain multiple wire IDs. Cable ID is separate from core ID. Example internal data (illustrative, not a wiring instruction): `W-0101 | N-24V-A | DEVICE-A:T1 | X1:03 | 0.75 mm² | source EL-003/B4`. Actual conductor size/color and terminal limits are engineer inputs. Keep PE, N, AC, DC and signal domains distinguishable; conductor marking per applicable IEC/PUIL, not CAD plot color. Avoid unapproved mixing of voltage domains, unconnected required pins, duplicate device IDs or two incompatible outputs on one net.

Panel readiness gate: a reviewer can trace every wire from supply to load/return and each field terminal to physical destination using only drawings and schedules; compare netlist to graphical connections and run continuity/short checks; verify terminal capacities, protection, panel space, separation and service access against approved inputs. A list of wires without graphical connection diagram does not pass. Drawings need not depict every wire in 3D unless specified, but physical routes, fill/duct and interfaces must be accounted for.

### 5.4 PLC, automation and instrumentation

- Hardware architecture: CPU/module slots, power, communication links, network addresses if relevant, I/O count used/spare, physical terminal maps and hardware revision.
- I/O register: tag, description, physical address, module/channel/terminal, signal range/type, normal/fault state, device tag, source drawing, cable/core, units/scaling, alarm and safe state. Logical DI-01 is not an actual PLC address unless explicitly mapped.
- Control narrative: mode, state/sequence, transition conditions, timers, permissives, trips, priorities, power-loss behavior, reset and return to service. Cause & effect: initiating condition, affected outputs, latch, reset prerequisites, indication/feedback and safe-state definition. Do not assume all safety is software-based.
- Ladder (LD) or other approved IEC 61131-3 language: actual contact/coil/timer/function block instructions, unique rung IDs, variable declarations, set/reset and interlock logic, scan/timing, comments/cross-reference. Do not use decorative rung images or pseudo blocks as executable program. If only illustrative, explicitly label `FUNCTIONAL REPRESENTATION — NOT EXECUTABLE` and mark executable delivery open when required.
- HMI: screen layout, navigation, alarm priorities, commands, feedback, setpoints and access level; operator command ≠ PLC demand ≠ actuator state ≠ sensor feedback. Link HMI tags to PLC/process objects. Simulation or virtual FAT is separate from physical commissioning.
- Instrument schedule: service, tag, type, range, units, accuracy/source, location, signal/power, connection and environmental suitability. Control panel and field instrument wiring must match I/O and P&ID.

## 6. 3D/BIM modelling standard

### 6.1 Model basis and geometry

- Use millimetre model coordinates; project coordinate system, local origin, axis orientation, units, datum and transforms documented. For glTF/GLB export, convert to metres and required axis conventions; validate using reference points and dimensions. No implicit coordinate swap.
- Model true dimensions per approved OEM, site measurement or explicitly approved synthetic geometry. Object schedule marks `OEM`, `SURVEY`, `DESIGN`, `SIMULATED`, `PLACEHOLDER` and source/revision. Placeholder cannot be presented as verified fabrication detail. No fake vendor model IDs.
- LOD 350 is coordination target per applicable element, including interfaces; not blanket geometric fidelity or an ISO certification. LOD 400/part fabrication geometry is separately defined and approved. Model content table specifies each object category, intended use, responsible party, tolerances and mandatory attributes.

| Model category | Minimum coordination content |
|---|---|
| Architecture/panels | Actual thickness, module boundaries, openings, door swing, floor/ceiling layers, interfaces |
| Structure/skid | Correct section/profile, member extents, joints/interface plates, support and anchor locations |
| Mechanical equipment | True-size envelope + connection ports, service components/removal space and mounting; sectioned internal geometry where required |
| Refrigerant/water piping | OD/wall if relevant, insulation/cladding, fittings, connections, slopes and supports |
| Electrical panel | Enclosure, door, mounting plate, main internal devices/rail/duct/terminals and entry zones |
| Cable tray/conduit | Actual profile and dimensions, bends/tees, support, entry and route; tray not a pipe proxy |
| Instrumentation | Mounting, process/electrical ports and service space |
| Clearance zones | Nonphysical volumes with purpose, reference, source, dimensions, linked equipment |

Each object minimum: stable ID, tag, discipline, class, parent/assembly, geometry reference, material, model source, coordinates/orientation, dimensions, ports, revision, status, related drawing and BOM link where applicable. Clearance/nonphysical objects excluded from material takeoff. Assembly hierarchy must avoid counting parent and children twice.

### 6.2 Coordination and clash

Shared model or federated model with consistent transforms. Check actual geometry used in drawings and export; renderer, clash engine and QTO must consume the same centerline/fitting/solid definitions. Broad-phase AABB allowed, but narrow-phase must resolve suspected overlaps to declared accuracy. Check pipe/insulation-to-pipe, pipe-to-tray, pipe-to-frame/wall/equipment, tray-to-structure, support-to-structure and routes, equipment-to-equipment, penetration and service/removal/swing zones. Distinguish intended mates, joints and nested layers from clashes. Do not exclude entire equipment or pipe categories merely because a valid connection exists; exclusion local to interface and justified.

Connectivity: every physical pipe port joins intended mate within project tolerance, correct direction/size and service; logical-only link excluded from physical routing with reason. Supports align with real route and approved attachment. Penetration has matching opening/sleeve, clearance and sealing detail. Report clash ID, object pair, type, position, measured overlap/clearance, tolerance, screenshot/view, owner, status, correction and recheck evidence. `ZERO CLASH` only with explicit scope and executed checks; untested classes = NOT RUN.

### 6.3 Model deliverables

Native editable CAD/BIM or parametric model data with reproducible build/export where available; 2D outputs; neutral IFC/STEP if contract requires and implementation supports valid format; glTF/GLB for visualization; object schedule CSV; clash/clearance report; model manifest and view presets. A GLB is not IFC or native solids. Unsupported export explicitly marked with reason and impact, approved alternative or HOLD if contract mandatory. Model mutation must propagate to derived views, clash checks and QTO or trigger controlled update.

## 7. Project-specific annexes (apply only to relevant scope)

### Annex A — Coldroom / cold storage

Preserve original coldroom SOP coverage. Required drawings: panel module plan (outer/inner dimensions, thickness, opening IDs, doors/curtains), longitudinal/transverse sections, floor build-up (insulation, vapor barrier, structure, finish, level/ramp, frost protection if designed), wall-ceiling and floor-wall joinery, door frame and heater if specified, penetration & hanger, refrigeration and water/drain routing, electrical/lighting/alarm, integrated 3D. Original 12-sheet minimum (`CR-GEN-01` through `CR-3D-01`) may remain as project numbering; detailed electrical sheets expand it under Section 5.3.

- Evaporator/service clearance and panel front working space must follow OEM, electrical code and approved service envelope. Original candidate allowances 500–800 mm near evaporator and 800 mm in front of panel are preliminary coordination placeholders only, not universal minimums; verify access, airflow, electrical working space and door swing.
- Model insulation OD, vapor barrier continuity and structural hanger attachment. Hanger does not rely on sandwich panel ceiling unless specifically engineered; approved roof/structure load path, sleeve, vapor seal and thermal bridge treatment shown. Sleeve material, foam/sealant and firestop per approved assembly, not automatically PVC/PU in every penetration.
- Original suction slope 0.5–1%, riser oil trap at 3–4 m and drain slope 2–3% are candidate design notes, not drafting rules for every system. Engineer confirms oil return, partial-load velocity, piping arrangement, trap/riser design, slope and condensate disposal. For freezer drain, show frost protection/heater coverage to safe zone, insulation and approved drain termination; locate water-seal trap outside freezing zone where applicable, avoid freeze-prone trap inside freezer. Verify sanitation/backflow/air gap requirements per project.
- Electrical panels located in suitable dry/service environment per design. For conduit penetration, show approved vapor seal and firestop as applicable. IP65 is ingress rating, not proof of vapor-tight or freezer suitability; confirm temperature, moisture, material and hazardous-area requirements. Draw man-trapped alarm/internal release, door frame heater and other safety equipment where required by risk/operating conditions; include circuit and location. Show thermal breaks, underfloor heating, pressure relief ports and defrost drain if approved.

### Annex B — Air blast freezer (ABF)

Add product trolley/rack layout and loading path, chamber airflow and evaporator service clearance, baffles/air return and fan arrangements, insulated enclosure and floor/frost details, defrost/drain routing, door and safety interfaces, equipment sequence and fan/compressor interlocks. Show batch/load assumptions as approved inputs. Refrigeration, electrical and PLC drawings per Sections 5.2–5.4. Airflow arrows are schematic unless backed by calculated/verified airflow data; no CFD claim from animation.

### Annex C — Tube ice machine

Add machine/skid GA, evaporator shell and tube sheet section, tube count/pitch/length, water distribution and tank, harvest/hot gas route, cutter/drive assembly, ice chute/bin interfaces, frame, mounting, guards, service access, piping and electrical/PLC sequence. Pressure boundary fabrication, food contact, cutter guarding and material requirements must be approved. Draw sections from true geometry; no solid cylinder substitute for hollow shell/tube sheet when details are required.

### Annex D — Flake ice machine

Add drum/evaporator assembly and sections, scraper/drive, bearings/seals, water distribution and drain, ice discharge/chute, guarding, maintenance removal path, storage and conveyor interfaces. Preserve food-contact and material specs; do not reuse tube ice component geometry as flake ice equivalent.

### Annex E — Industrial plant / machinery / custom projects

Add overall grid, tie-ins, battery limits, equipment foundations, process modules, routing/elevations, lifting/transport envelopes, maintenance and emergency access, fire/gas interfaces where applicable, electrical distribution and instrument networks. Define applicable code and risk assessment (including refrigerant class/pressure/hazardous locations if relevant). Annex F or project-specific annex may expand, but cannot weaken core QC without controlled deviation.

## 8. Quantity, cost and interdisciplinary reconciliation

BOM/QTO rows link stable part/equipment/line/cable IDs to model/drawings; include description, material/spec, unit, net quantity, allowance/waste, purchase quantity, source, revision and status. Distinguish centerline vs cut length; bend/fitting takeout, insulation area/length, support count, cable installed length plus allowance, steel cut list and stock length. Do not count clearance envelope, symbolic line, duplicate subassembly or logical connection as material. Retain baseline cost until approved variation. BOQ/RAB arithmetic recomputed from data; rounding and exclusions disclosed. Missing prices remain open or explicitly modeled estimate, never fabricated quote. All deviations identify impact on drawing/model/schedule/cost and approved change ID.

## 9. Output and file management

| Output | Acceptance requirement |
|---|---|
| PDF | Vector geometry/text where feasible, correct page boxes in physical units, fonts embedded or verified outlines, no clipping; print 100% verified |
| SVG | width/height explicitly mm, viewBox & transforms correct, standalone with no missing external resources; text/render validated |
| DWG/DXF | Native format only if valid exporter exists; model 1:1, paper layout/scale, layer/linetype/font references included |
| Native model / source | Editable authoring file or reproducible parametric source, revision & units documented |
| IFC/STEP | Real format, valid schema/geometry, coordinate/units and import checks; no renamed JSON/mesh |
| GLB/glTF | Real glTF asset, valid structure/buffers, units/orientation, no missing mesh refs, export scene corresponds to coordinated source |
| CSV/XLSX | Headers/types, units, stable IDs, row counts, full records; no screenshots in lieu of schedules |
| QA report | Actual results, evidence, scope, environment, version, unresolved issues |

Recommended folder tree (project prefix and revision in package name):

```text
PROJECT_R00/
  00_Document_Control/    # register, transmittal, manifest, standards, changes
  01_Engineering_Input/  # approved basis, schedules, reference index
  02_Drawings/            # PDF, SVG, CAD by discipline
  03_Models/              # native, parametric, neutral, visualization
  04_Schedules/           # equipment, line, cable, terminal, I/O, BOM/QTO
  05_QA_QC/               # reports, tests, clash, marked-up sheets, evidence
  06_Handover/            # readme, limitations, release note
  07_Source/              # if generated by code: generator, dependencies, build/test instructions
```

File manifest: relative path, document/object ID, revision, format, size, checksum (SHA-256 recommended), source version and status. No broken links. Keep issued revisions immutable; work-in-progress separate. Transmittal includes revision, reason, files, recipients and acceptance status. `AS-BUILT` only with actual verified field record, never a simulated drawing status.

## 10. QC procedure and acceptance gates

Drafter self-check, independent checker, interdisciplinary coordinator, engineer release (where applicable) and document control. AI output must pass the same gates. No rubber-stamp signoff. Each gate records ID, target, method, actual measurement, pass/fail/not run/N/A, evidence path, reviewer, date and revision. A gate cannot pass solely because file count matches.

| Gate | Required evidence | Acceptance |
|---|---|---|
| G01 Input freeze | Approved basis, input register, RFI log | No unresolved input affecting release scope |
| G02 Drafting QC | Full drawing register, sheet geometry, labels, lineweights, scales, callouts | All required sheets present; zero unresolved critical graphic issues |
| G03 Mechanical/piping | Sections, routes, port & support check, material schedule | Correct interfaces, no unintended disconnected ports; details as approved |
| G04 Electrical/automation | Device/net/terminal/cable/I/O trace, cause & effect, safety review | All required connections traced; no unauthorized short, missing return or unresolved mapping; safety design independently checked |
| G05 BIM coordination | Clash/clearance reports, object map, coordinate check | Zero unresolved critical/high clashes; medium/low only with explicit disposition; no false global claim |
| G06 Constructability | Assembly sequence, maintenance access, penetration and interface review | Installable within approved design scope; virtual constructability distinguished from field approval |
| G07 QTO/cost | Reconciled model, drawing and schedules, variation register | No unapproved quantity/identity discrepancies |
| G08 Export & print | Open/import files, render all sheets, actual-size print check, manifest | All mandatory formats valid, no hidden clipping/missing fonts; unsupported recorded |
| G09 Change propagation | Controlled mutation/regression or documented manual recheck | All affected outputs revised or verified; no stale mixed baseline |
| G10 Final release | Closure register, status, transmittal, approval | All mandatory gates pass; all remaining approved limitations disclosed; release authority verified |

### 10.1 Minimum measurable QC (internal defaults)

These are digital consistency checks, not manufacturing tolerances or design safety criteria. Stricter project requirements take precedence. If physical clearance or measurement accuracy is not defined, engineer sets it; do not assume zero clearance is acceptable.

| ID | Check | Default acceptance |
|---|---|---|
| QC-01 | Sheet dimensions | PDF/SVG physical width/height within ±0.2 mm of nominal |
| QC-02 | Plot scale | Reference vector length within ±0.5% of intended paper length; print calibration measured and reported |
| QC-03 | Typography | Nominal cap height ≥2.5 mm notes/dimensions, 3.5 subheading, 5 title; verify rendered sample/all sheets by checker |
| QC-04 | Frame / title block | 0 unintended boundary intrusion, clipping or text overlap across all sheets |
| QC-05 | Symbol / references | 0 undefined symbols, broken detail/section/offsheet references, duplicate drawing IDs |
| QC-06 | Dimension vs model | Numerical mismatch ≤0.5 mm before approved display rounding, or tighter project tolerance; nominal dimensions exact to defined precision |
| QC-07 | Model port connectivity | ≤1 mm digital positional deviation for intended connection and correct mating orientation/size; actual joint fit from design |
| QC-08 | Clash / clearance | 0 open critical/high; declared service clearances verified; all intended overlaps classified; check scope reported |
| QC-09 | Terminal and wire trace | 100% required physical endpoints mapped; 0 unintended open/short/cross-domain connections; spares explicitly listed |
| QC-10 | Tags and data | 100% required IDs unique within namespace, all foreign keys resolve, invalid numeric/unit values rejected |
| QC-11 | QTO | Counts exact; computed lengths/areas agree within project tolerance (default digital comparison ≤0.5% with absolute 1 mm floor for lengths); allowances explicitly separated |
| QC-12 | Export | 100% mandatory files open/parse/render; no missing assets; physical units and revisions match |
| QC-13 | Traceability | 100% required drawing/model/BOM interfaces mapped; no stale revision |
| QC-14 | Approval | No fabricated names, stamps, test evidence or physical certification |

Visual review covers all sheets, not only sample hero views. Scale bar or known reference geometry in scaled views; no scale test on NTS diagrams. Automated SVG bounding box tests must account for transformed text, stroke extents, clipping and intended junctions; visual inspection remains required. For simulated print without printer, verify PDF physical dimensions and render, report physical print NOT RUN. Automated tests compare actual generated outputs, not hardcoded expected values against themselves. Include negative tests: invalid input, missing symbol, wrong scale, deliberately introduced clash, disconnected nozzle, wrong terminal/net, stale model and broken cross-reference. Demonstrate test detects defect before fix and passes after correction when feasible.

### 10.2 Review status

- `A — APPROVED`: all mandatory requirements closed within defined scope and by authorized reviewer.
- `B — APPROVED WITH COMMENTS`: only explicitly accepted noncritical comments; does not itself authorize fabrication or energization.
- `C — REVISE & RESUBMIT`: critical/high findings or required evidence missing; affected release blocked.
- `D — REJECTED`: fundamentally incorrect scope/basis or unacceptable submission.
- `NOT RUN / PARTIAL / UNSUPPORTED / N/A`: test/deliverable states, not PASS. N/A with rationale and reviewer acceptance. Unsupported mandatory output requires approved alternative or remains open.

Drawing publication status separate: `WIP`, `FOR REVIEW`, `FOR APPROVAL`, `FOR CONSTRUCTION` (actual authorized project only), `AS-BUILT` (field verified only), `SUPERSEDED`; case study `SIMULATION ONLY — NOT FOR CONSTRUCTION` remains mandatory even when internal review accepted. Never label virtual FAT/SAT as physical FAT/SAT.

## 11. Reusable registers and templates (minimum field definitions)

```csv
# Drawing register
DrawingID,Title,Discipline,Sheet,TotalSheets,Paper,Scale,Revision,SourceBasis,Status,DrawnBy,CheckedBy,ApprovedBy,FilePath
# Object register
ObjectID,Tag,Class,Discipline,ParentID,SourceType,SourceRef,Unit,Origin,Orientation,Dimensions,PortIDs,DrawingIDs,BOMID,Revision,Status
# Line register
LineID,Service,FromPort,ToPort,OD,WallOrClass,Material,Insulation,Cladding,Slope,RouteID,DrawingID,Revision,Status
# Electrical wire register
WireID,NetID,FromDevice,FromTerminal,ToDevice,ToTerminal,VoltageDomain,CrossSection,Marking,CableID,CoreID,DrawingRef,Revision
# PLC register
Tag,DeviceID,Module,Channel,PhysicalTerminal,Address,SignalType,Range,Unit,NormalState,FaultState,DrawingRef,Revision
# Audit and closure register
FindingID,Discipline,Severity,Requirement,Observed,CorrectiveAction,AcceptanceCriteria,EvidencePath,Owner,Status,Reviewer,Revision
# Change register
ChangeID,Reason,OldValue,NewValue,Source,Impact,Decision,ApprovedBy,Revision
```

Header templates are illustrative field schemas; produce separate actual CSVs with proper encoding/escaping. Extend fields when necessary. Finding severity: critical (safety/basis/major integrity), high (constructability/essential functionality), medium (detail/documentation), low (minor presentation). Closure requires recheck evidence; implementer `READY FOR REVIEW` is not reviewer `CLOSED`.

## 12. AI-assisted drafting execution contract

When using Google AI Studio or other code-based drafting tools, provide three controlled inputs: (1) this SOP, (2) project engineering data pack, (3) project execution brief and acceptance criteria. Existing project annex and locked baseline are authoritative. Implement a reusable sheet template, symbol library, layer/style registry, shared geometry and connectivity schemas, drawing renderer, export and QC engine. Do not recreate incompatible styles per workspace. Do not redesign locked equipment or change hardware/quantity silently.

Minimum workflow: read inputs → publish applicability/drawing register and RFI → freeze data → generate geometry and connectivity → generate all discipline sheets → derive schedules → validate actual exported files → return issue/closure register and evidence. Preserve previous IDs and revision history. Use SVG/vector PDF rather than raster mockup for 2D. Engineering result must stand independently of UI. A table, screenshot or decorative schematic is not a substitute for a required plan, section, wiring or detailed assembly. Do not assert IFC, STEP, executable PLC or browser tests without actual outputs and verification. If capability is missing, mark unsupported, show alternative and keep mandatory gate open pending approval.

AI acceptance evidence includes reproducible source and command, dependencies/lock file, actual test results, sample input/output, full drawing register, rendered sheets, geometry/object register, export manifest, unresolved items and limitations. No generated test report from static PASS constants. Do not add features outside approved scope simply to mask unresolved drafting defects.

## 13. Implementation and maintenance

Before adoption: owner/engineering coordinator reviews and approves Rev.00; verify applicable SNI/IEC/ISO editions and project-specific technical requirements; create master CAD/SVG template, title block, CTB/STB and symbol library as separate controlled assets; run pilot against TIM-1000, ABF and coldroom; record deviations and revise SOP as needed. This Markdown specifies requirements; it does not contain native template files or a tested drawing generator. Existing engineering baselines remain unchanged until approved change. Annual review or review after recurring audit failure/standard update; issue revision with change log and migration rules.

## 14. Reference links and verification record

Public catalogue/technical pages checked for scope and edition on 2026-12-11. Full licensed clauses were not inspected; no formal compliance certification claimed. Confirm SNI adoption and enforceable PUIL parts through BSN official catalogue and applicable authorities before real release. Additional listed standards without direct verification are candidate references to be verified by discipline engineer.

- ISO 5457: https://www.iso.org/standard/29017.html ; amendment https://www.iso.org/standard/46218.html
- ISO 7200: https://www.iso.org/standard/35446.html
- ISO 128-1: https://www.iso.org/standard/65296.html ; ISO 128-2: https://www.iso.org/standard/83355.html
- ISO 3098-1: https://www.iso.org/standard/65679.html
- ISO 5455: https://www.iso.org/standard/11500.html ; ISO 129-1: https://www.iso.org/standard/64007.html
- ISO 5456-2: https://www.iso.org/standard/11502.html
- ISO 14617-1: https://www.iso.org/standard/85641.html ; ISO 14617-2: https://www.iso.org/standard/83364.html ; ISO 15519-1: https://www.iso.org/standard/37547.html
- IEC 60617: https://webstore.iec.ch/en/publication/2723 ; IEC 61082-1: https://webstore.iec.ch/en/publication/4469
- IEC 81346-1: https://webstore.iec.ch/en/publication/64021 ; IEC 60445: https://webstore.iec.ch/en/publication/111816
- IEC 60204-1: https://webstore.iec.ch/en/publication/71256 ; IEC 61131-3: https://webstore.iec.ch/en/publication/68533
- BSN official: https://bsn.go.id/ (confirm exact SNI catalogue entries and status)
- ASHRAE Refrigeration 2026: https://www.ashrae.org/technical-resources/publications-library/ashrae-handbook/table-of-contents-ashrae-handbook-refrigeration ; piping guidance https://handbook.ashrae.org/handbooks/R26/IP/r26_ch01/r26_ch01_ip.aspx ; insulation https://handbook.ashrae.org/Handbooks/R26/SI/r26_ch10/r26_ch10_si.aspx
- BIMForum 2025 LOD: https://bimforum.org/official-release-2025-lod-specification/

---
**END OF DOCUMENT — SOP-ENG-DRF-001 | REV.00 | FOR REVIEW**
