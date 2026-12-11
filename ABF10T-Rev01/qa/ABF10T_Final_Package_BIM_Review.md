# Review paket koordinasi ABF-10T • Rev01.1
11 Desember 2026. Keputusan planning: terima sebagai FOR REVIEW untuk simulasi. Persetujuan akhir menunggu konflik aktif, sinkronisasi data dan verifikasi keluaran terbit.

## Bukti yang diperiksa
- Semua 13 nomor register dibuka dari Kanvas 13 Lembar. GA-001/002 dan ME-002 memiliki SVG viewBox 594 × 420; AR-001/002, ME-001, RF-001/002, EL-001/002/003, AU-001 dan QA-001 memiliki viewBox 420 × 297. Seluruhnya berisi teks dan geometri lembar. Ini pemeriksaan runtime, bukan pengukuran cetak final.
- Paket menampilkan 65 entri object schedule termasuk assembly, envelope clearance dan lintasan. Satu sampel EV-ABF-01A dipilih melalui pemilih objek viewer: koordinat, BOM B02 dan referensi GA-001/002, ME-002, RF-001/002 tersedia. Preset Cabut Fan Barat dan Isometrik dapat diakses. Seluruh 65 pemetaan belum diuji satu per satu.
- ELQA-01 tetap CLOSED WITH ACCEPTED DEVIATION untuk simulasi, hasil lux dan beban 553 W tetap tercatat.
- Tersedia kontrol ekspor SVG/PDF, GLB dan schedule. File final belum dibuka kembali dan dicocokkan independen dalam review ini.

## Register tindakan
|ID|Temuan|Bukti yang diperlukan|
|---|---|---|
|P01|CLASH-3D-03 ACTION-REQUIRED: DW-01 masuk akses servis barat; LT-11…14 hanya 24 mm di atas puncak troli bila envelope beririsan.|Terapkan rute DW-01 X=180 mm, pelindung SS304 dan bracket flush di model serta AR-002/ME-002/EL-002. Ukur jalur cabut fan, envelope manuver troli dan dimensi minimum setelah mitigasi.|
|P02|EL-001 memuat lighting 553 W tetapi masih menulis 167,236 kW connected dan 118,236 kW freeze dari basis 316 W. MCC-01 schedule mengulang angka lama.|Rekonsiliasi dari baris beban: jika lainnya tetap dan lampu aktif, target 167,473 kW connected dan 118,473 kW freeze. Sinkronkan angka atau label baseline di semua tampilan dan ekspor.|
|P03|Register paket GA-002 menamai catwalk +4,150 m. Teks gambar menyatakan dek +4,250 m dan glazing +4,150 m.|Gunakan nama dan elevasi terpisah, tarik dari data yang sama. Samakan pula status lembar FOR REVIEW di register dan DRAFT yang masih tampak di panel GA-002/ME-002, atau jelaskan perbedaan status.|
|P04|CLASH-3D-01 dan 02 tercatat RESOLVED-IN-MODEL. B-S1 di-offset melalui celah 300 mm; A-S2/B-S2 lewat selatan skid.|Pada RF-002 perlihatkan envelope pipa berinsulasi beserta hanger dan dimensi sisa. Rekonsiliasi panjang terpasang & fitting dengan basis 112 m/34 trapeze setelah offset.|
|P05|Belum ada bukti lintas aplikasi untuk hasil ekspor final dalam pemeriksaan ini.|Buka ulang PDF 13 halaman (3 A2 + 10 A3), GLB pada viewer terpisah, dan CSV. Cocokkan orientasi, skala/unit, objek sampel EV-ABF-01A → B02, tag troli/lampu dan total RAB. Cantumkan cakupan clash GA/3D secara terpisah pada indikator 0.|
 
## Rekonsiliasi biaya
Basis usulan enam lokal Rp4.035.039.500. CLASH-01 Rp2.850.000 langsung, CLASH-02 Rp0, CLASH-03 Rp1.950.000 langsung. Subtotal Rp4.800.000 + kontingensi Rp720.000 = Rp5.520.000. Total proyeksi sebelum pajak Rp4.040.559.500 termasuk mitigasi yang masih memerlukan penutupan teknis.
