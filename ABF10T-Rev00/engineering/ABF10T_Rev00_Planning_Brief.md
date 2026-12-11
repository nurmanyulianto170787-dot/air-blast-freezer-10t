# ABF-10T | Paket perencanaan Rev00
11 Desember 2026 • Untuk koordinasi dan simulasi • Basis estimasi dalam rupiah

## Tanggung jawab
Planning engineer menerbitkan basis desain, spesifikasi, kuantitas, estimasi, register dan perubahan. Drafter membuat seluruh gambar di Google AI Studio, melaporkan konflik dengan ID gambar dan tag, lalu mengirim lembar untuk review. Status awal tiap lembar DRAFT.

## Basis perhitungan
10.000 kg produk per batch. Ikan utuh multispesies dari +5 °C ke −18 °C inti. Target 12 jam, udara ruang −35 °C, kecepatan di produk 4 m/s. Dua zona × 10 troli × 20 tray × 25 kg. Satu lapis ikan. Untuk ikan tebal, tingkat tray boleh dikurangi; hitung ulang kapasitas aktual batch dan catat deviasi. Uji inti pada ikan paling tebal di titik dengan pembekuan terlambat. Target 12 jam memerlukan uji muatan.
Beban produk rata-rata 10.000 × 300 kJ/kg ÷ 43.200 s = 69,4 kW. Alokasi awal ABF 100 kW pendinginan pada Te −42 °C / Tc +45 °C, R448A, ambient +35 °C. Dua sirkuit aktif × 50 kW. Anteroom +5 °C memakai sirkuit 8 kW, Te −3 °C / Tc +45 °C. Kapasitas adalah target seleksi. Daya listrik dan kapasitas kondensor mengikuti output seleksi Copeland dan Güntner. Defrost listrik bergantian. Pasokan asumsi 400/230 V, 3 fasa, 50 Hz.
Rujukan metode: [FAO, freezing time of fish](https://www.fao.org/4/x5936e/x5936e01.htm) dan [katalog Copeland](https://www.copeland.com/documents/copeland-general-product-catalogue-2024-en-gb-5288442.pdf).

## Geometri awal dan aturan pengukuran
Dimensi bersih koordinasi ABF 10.000 × 8.000 × 4.000 mm. Anteroom 4.000 × 8.000 × 4.000 mm, berbagi satu dinding sepanjang 8.000 mm. FFL kedua ruang ±0,000. Pada plan, X mengikuti panjang gabungan, Y mengikuti lebar. Tunjukkan ketebalan partisi di antara dua dimensi bersih. Plenum, area servis, kolom, radius putar dan posisi pintu harus diuji di GA sebelum dimensi dibekukan.
Panel ABF bruto = 2 × (10+8) × 4 + 10 × 8 = 224 m². Panel anteroom = (4+8+4) × 4 + 4 × 8 = 96 m². Bukaan belum dikurangkan; waste dan cutting list dihitung ulang pada shop drawing. Luas lantai 80 dan 32 m². Troli envelope awal 1.200 × 900 × 2.100 mm; tray nominal 1.100 × 800 mm. Pitch rata-rata 95 mm, adjustable. Uji clear opening pintu 1.800 × 2.400 mm, lorong kerja awal 1.800 mm, lintasan troli dan airflow dari potongan bermuatan. Ukuran ini merupakan masukan koordinasi.

## Standar gambar proyek
A3 landscape, model 1:1 dalam mm. Plot GA 1:50, potongan 1:25, detail 1:10 atau 1:5. Skema NTS. Dimensi bersih, C/L dan O/S diberi label eksplisit. Elevasi dalam m terhadap FFL. Beri panah arah aliran, datum dan referensi potongan di plan. Format nomor ABF10T-[disiplin]-[nomor], lembar S01, revisi R00. Title block memuat judul, nomor, skala, tanggal, drafter, checker, status dan riwayat revisi.
Gunakan konvensi ISO 128 untuk garis, ISO 129-1 untuk dimensi, IEC 60617 untuk simbol listrik, IEC 61082-1 untuk penyajian dokumen listrik. Layer per disiplin dan fungsi, misalnya RF-PIPE, EL-CABLE, GA-DIMS. Plot outline potong 0,50 mm, benda terlihat 0,35, garis dimensi dan arsiran 0,18. Tinggi teks cetak minimum 2,5 mm. Centerline chain, hidden dashed. Tag terbaca dalam monokrom. Beri legend untuk simbol dan singkatan pada setiap kelompok gambar.
Gambar refrigerasi memuat ID sirkuit, arah aliran, tag valve, titik ukur dan nomor line. Gambar listrik memuat sumber, tag beban, terminal asal/tujuan dan cross-reference. Nomor model, DN, charge, kabel, rating proteksi, hanger dan anchor diberi HOLD sampai selection sheet, perhitungan atau vendor drawing tersedia. Ekspor SVG dan PDF vektor beserta register. BIM menggunakan origin dan tag yang sama dengan GA.

## Register gambar dan urutan penerbitan
|ID singkat|Judul / hasil yang diperiksa|Prasyarat|
|---|---|---|
|GA-001|Denah, dua ruang, 20 posisi troli, service yard, pintu, akses|Basis desain|
|GA-002|Potongan A-A/B-B, datum, plenum dan ruang servis|GA-001|
|AR-001|Panel layout, joint, bukaan, schedule pintu dan cutting list|GA-001|
|AR-002|Lantai, vapor barrier, proteksi frost, detail plafon dan penetrasi|GA-002|
|ME-001|Troli dan tray, ukuran produk, pitch dan load schedule|GA-001|
|ME-002|Distribusi udara, baffle, evaporator dan drain|GA-002 / ME-001|
|RF-001|P&ID tiga sirkuit dan daftar equipment/valve|Basis desain|
|RF-002|Routing pipa, spool, support dan line schedule|RF-001 / GA-002|
|EL-001|SLD, load list dan MCC|Equipment schedule|
|EL-002|Power, lighting, cable routing dan pembumian|EL-001 / GA-001|
|AU-001|Daftar I/O, loop, interlock, defrost dan cause-effect|RF-001 / EL-001|
|EL-003|Diagram kontrol, terminal dan wire schedule|AU-001|
|QA-001|Lokasi probe, mapping udara dan test point FAT/SAT|ME-002 / AU-001|

## Instruksi awal Google AI Studio
“Kerjakan ABF10T-GA-001-S01 R00 saja. Gunakan basis dimensi bersih Rev00. Gambar dua ruang bersebelahan dan beri dimensi ketebalan partisi. Nomori troli T01–T20 dalam dua zona, tunjukkan lintasan keluar masuk, pintu serta plenum. Bedakan dimensi basis dan usulan. Jika susunan bertabrakan, catat clash, ukuran dan lokasi. Keluarkan SVG vektor A3, daftar asumsi dan tabel tag. Pertahankan semua ID untuk lembar berikutnya.”

## Review dan biaya
Cek rantai dimensi, clearance bongkar fan, manuver troli, akses emergency release, kesesuaian tag antardisiplin, qty terhadap BOM serta hasil cetak A3. Drafter mencatat perubahan QTO; planning engineer menilai dampak biaya dan menerbitkan revisi.
Harga satuan berupa allowance simulasi internal tanggal 11 Desember 2026; ganti dengan quotation lokal saat RFQ. Tarif pemasangan dipisah dari pengadaan. Kontingensi 15% dari biaya langsung. Batas paket mulai panel MCC hingga peralatan ruang dan lantai berinsulasi. Tanah, struktur bangunan induk, incoming PLN/trafo/genset, pajak dan cold storage pascapembekuan di luar estimasi. Verifikasi struktur penyangga, beban lantai, photometry, duty defrost, beban infiltrasi, electrical demand dan seleksi OEM sebelum rilis konstruksi.

## Lampiran BOM, BOQ dan RAB Rev00
Seluruh harga dalam rupiah. Kode gambar menggunakan prefiks ABF10T-.

|ID|Tag|Spesifikasi pekerjaan|Volume|Unit|Material/unit|Jasa/unit|Jumlah|Gambar|
|---|---|---|---:|---|---:|---:|---:|---|
|B01|CU-ABF-01A/B|Unit kondensasi LT Copeland, lengkap kondensor udara, receiver dan oil management|2|set|320000000|28000000|696000000|RF-001|
|B02|EV-ABF-01A/B|Güntner blast cooler 50 kW per sirkuit, fan dan heater defrost|2|set|190000000|16000000|412000000|RF-001|
|B03|CU-ANT-01|Unit kondensasi MT Copeland 8 kW|1|set|68000000|6000000|74000000|RF-001|
|B04|EV-ANT-01|Güntner unit cooler 8 kW|1|set|32000000|3000000|35000000|RF-001|
|B05|VAL-01|Kit Danfoss per sirkuit, EEV + driver, solenoid, drier, sight glass, isolasi dan sensor tekanan|3|set|24000000|3000000|81000000|RF-001|
|B06|PIPE-01|Allowance pipa refrigeran, insulasi, fitting dan support per sirkuit|3|lot|38000000|18000000|168000000|RF-002|
|B07|REF-01|R448A, alokasi pengisian untuk tiga sirkuit|1|lot|45000000|0|45000000|RF-002|
|B08|PN-ABF|PIR joint 150 mm, dinding ABF termasuk partisi bersama, plafon; luas bruto|224|m²|810000|160000|217280000|AR-001|
|B09|PN-ANT|PIR joint 100 mm, tiga dinding anteroom dan plafon; luas bruto|96|m²|630000|140000|73920000|AR-001|
|B10|FL-ABF|Lantai freezer berinsulasi, vapor barrier, frost protection dan topping|80|m²|1350000|480000|146400000|AR-002|
|B11|FL-ANT|Lantai anteroom, insulasi dan finishing antiselip|32|m²|750000|320000|34240000|AR-002|
|B12|DR-01|Pintu sliding insulated ABF, frame heater dan internal release|1|set|48000000|6000000|54000000|AR-001|
|B13|DR-02|Pintu insulated anteroom dengan internal release|1|set|27000000|4000000|31000000|AR-001|
|B14|PN-ACC|Seal, flashing, penggantung plafon, relief port dan hardware|1|lot|47000000|12000000|59000000|AR-002|
|B15|TR-01|Troli SS304, beban produk 500 kg, 20 tingkat adjustable|20|unit|11000000|0|220000000|ME-001|
|B16|TY-01|Tray terbuka SS304, muatan rata-rata 25 kg|400|unit|530000|0|212000000|ME-001|
|B17|PL-01|Plenum, baffle dan seal bypass, dua zona|2|set|19000000|6000000|50000000|ME-002|
|B18|DW-01|Drain evaporator, insulasi, heat tracing zona dingin|3|jalur|4000000|2000000|18000000|ME-002|
|B19|MCC-01|Panel daya dan kontrol, PLC/HMI, starter, proteksi dan isolator|1|set|125000000|15000000|140000000|EL-001|
|B20|CBL-01|Kabel daya/kontrol, tray kabel, gland, bonding|1|lot|75000000|27000000|102000000|EL-002|
|B21|LT-ABF|Philips LED IP66 dengan cold start −40 °C, model perlu konfirmasi|6|unit|4000000|600000|27600000|EL-002|
|B22|LT-ANT|Philips LED IP66 anteroom|2|unit|2000000|400000|4800000|EL-002|
|B23|INS-01|Probe inti 4, udara 6, door switch 2, alarm orang terjebak dan E-stop|1|lot|32000000|7000000|39000000|AU-001|
|B24|TEST-01|Uji kebocoran, commissioning, mapping suhu/aliran dan dokumentasi|1|lot|0|52000000|52000000|QA-001|
|B25|MOB-01|Mobilisasi, logistik dan lifting|1|lot|0|48000000|48000000|GA-001|

Biaya langsung Rp3.040.240.000. Kontingensi 15% Rp456.036.000. Total sebelum pajak Rp3.496.276.000.
