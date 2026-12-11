# ABF-10T • Rev01.1 • Basis terkunci untuk simulasi dan drafting
11 Desember 2026 (Rev01.1) | Dokumen pengendali RF, ME, AR, EL, AU dan QA. Rev01.1 mengonsolidasikan Rev01 dan hasil review teknis lintas disiplin. Status seluruh baris di bawah **SIM-FROZEN**. Nomor tipe komersial mengidentifikasi referensi produk. Kode yang diawali `SIM` mengidentifikasi konfigurasi proyek. Nilai duty, arus, envelope BIM, berat, tarif dan panjang rute merupakan masukan model. Penggunaan fisik membutuhkan seleksi OEM, data situs dan verifikasi engineer lapangan tersendiri.

## 0 • Pemetaan sirkuit dan standar tag master
Seluruh gambar (`GA`, `AR`, `ME`, `RF`, `EL`, `AU`, `QA`) dan BOM wajib memakai tag tunggal di bawah ini:

|Sirkuit / Area|Zona / Fungsi|Unit Kondensasi|Evaporator|Kit Valve & Kontrol|Troli / Beban|Lampu|
|---|---|---|---|---|---|---|
|Sirkuit A|ABF Zona A (Utara)|`CU-ABF-01A` (`SIM-LT50`)|`EV-ABF-01A` (`SIM-GFN50`)|`V-A` (`VAL-A`)|`T01–T10` (5.000 kg)|`LT-01..03` (shared ABF)|
|Sirkuit B|ABF Zona B (Selatan)|`CU-ABF-01B` (`SIM-LT50`)|`EV-ABF-01B` (`SIM-GFN50`)|`V-B` (`VAL-B`)|`T11–T20` (5.000 kg)|`LT-04..06` (shared ABF)|
|Sirkuit C|Anteroom (+5 °C)|`CU-ANT-01` (`SIM-MT08`)|`EV-ANT-01` (`SIM-GGHN08`)|`V-C` (`VAL-C`)|—|`LT-07..08`|
|Panel & Pintu|Utilitas Ruang|—|—|`MCC-01` (`M241/TM3 + HMI`)|`DR-01` (ABF), `DR-02` (ANT)|—|

## 1 • Peralatan, tata letak dan kontrol
|Tag|Pilihan dan jumlah|Parameter gambar/simulasi|
|---|---|---|
|`CU-ABF-01A/B`|2 skid rakitan `SIM-LT50`, masing-masing 4 Copeland ZF49K5E-TFD dengan vapor injection, ekonomiser dan oil management untuk rack paralel|4 tahap per skid, masing-masing 12,5 kW dingin / 12 kW input asumsi; 50 kW/skid pada Te/Tc −42/+45 °C, R448A. Rotasi lead menurut jam kerja. Kondensor udara per skid 105 kW buang panas (margin ~7% terhadap beban buang desain 98 kW; wajib cek *fouling factor* dan derating ambient >35 °C saat RFQ), fan total 3 kW. Skid 3.600 × 1.500 × 2.000 mm, akses servis 1.000 mm. Starter internal dan 4 × MCCB motor 40 A termasuk dalam paket skid.|
|`CU-ANT-01`|1 Copeland ZB38KCE-TFD, paket `SIM-MT08`|8 kW dingin pada −3/+45 °C, input kompresor 4 kW, kondensor 14 kW, fan 0,55 kW; envelope 1.600 × 800 × 1.200 mm.|
|`EV-ABF-01A/B`|2 Güntner GFN konfigurasi proyek `SIM-GFN50`|Per unit 50 kW bruto, fan total 4 kW, 36.000 m³/h pada 180 Pa eksternal, fin pitch 10 mm, heater 24 kW. Envelope 3.200 × 1.200 × 2.100 mm, 650 kg basah asumsi; dipasang pada kaki/pedestal +300 mm di atas FFL (top unit +2.400 mm) di dalam plenum agar drain slope 1:100 + P-trap muat di atas FFL ±0,000 tanpa menembus insulasi lantai. Sediakan 900 mm di belakang unit untuk cabut fan.|
|`EV-ANT-01`|1 Güntner GGHN konfigurasi `SIM-GGHN08`|8 kW, 4.000 m³/h, fan 0,55 kW, off-cycle defrost, 1.600 × 650 × 650 mm, massa basah 100 kg.|
|`V-A/B/C`|Danfoss per sirkuit|A/B masing-masing ETS 100 + EKE 1C, EVR 32, DCR, SGP dan GBC. C memakai ETS 12.5 + EKE 1C, EVR 10, DML, SGP dan GBC. Aktifkan fungsi **MOP (Maximum Operating Pressure)** pada EKE 1C saat pull-down awal (+5 °C) agar arus kompresor tidak melampaui overload 26 A. Gambar dua pressure transmitter AKS 32R, HP/LP KP dan service isolator per sirkuit. Spool adaptor mengikuti OD line schedule.|
|`LT-01..08`|8 Philips Pacific LED Gen5 WT490C, 910925867713, 39,5 W / 6.400 lm / IP66|`LT-01..06` (ABF) dipasang **di atas plafon PIR ABF (sisi hangat, elevasi catwalk servis ≥ +4.150 m)** memancar ke bawah melalui 6 unit glazing insulasi tiga lapis dengan thermal break dan frame heater (envelope glazing 1.400 × 350 mm, seal kontinu, bukaan plafon dicatat di `AR-001/002`); `LT-07..08` dipasang langsung (*direct mount*) di plafon anteroom.|
|`MCC-01`|Schneider Electric Compact NSX, Acti9, TeSys, Modicon M241 + TM3, HMI Harmony 7 inci|32 DI/24 DO/16 AI dengan modul input probe sesuai jenis sensor. Empat probe inti, enam probe udara, dua sensor coil, dua door switch; kontrol valve lokal. Safety chain hardwired, PLC membaca auxiliary feedback.|
|`AR/ME`|Panel PIR joint cam-lock 150/100 mm, kulit prepainted steel 0,5 mm per sisi; floor insulation XPS ABF 150 mm, ANT 100 mm|Lapisan lantai ABF: slab struktur + vapor barrier + XPS 150 mm + **reinforced concrete topping min. 125 mm** (atau pedestal thermal-break bersealing vapor-tight). Heater lantai ABF 2 × 1 kW duty/standby. Troli/tray SS304. Dua pintu clear 1.800 × 2.400 mm dengan internal release: `DR-01` ABF tipe *sliding* ber-frame heater; `DR-02` Anteroom tipe **sliding atau double-leaf swing (2 × 900 mm)** (dilarang *single-leaf* 1.800 mm). Dua relief vent heated pada ABF, satu per zona. Pertemuan panel luar ABF (lebar luar 8.300 mm) dan Anteroom (lebar luar 8.200 mm) memakai detail flashing step 50 mm/sisi (atau rata satu sisi + step 100 mm).|

## 2 • Line, charge, hanger dan anchor
Tubing ACR tembaga EN 12735-1. Dimensi pipa refrigeran adalah **OD**. Unit kondensasi mencakup discharge header, receiver, relief assembly dan economiser internal. Panjang di bawah one-way per line, termasuk offset pada model. Sistem split per sirkuit; A dan B independen.

|Sirkuit|Suction OD / panjang / insulasi|Liquid OD / panjang / insulasi|Discharge internal skid|Charge inventori simulator|
|---|---|---|---|---|
|A|3⅛ inci / 20 m / 40 mm|1⅛ inci / 20 m / 19 mm|2⅛ inci / 4 m|65 kg|
|B|3⅛ inci / 24 m / 40 mm|1⅛ inci / 24 m / 19 mm|2⅛ inci / 4 m|70 kg|
|C|1⅛ inci / 12 m / 25 mm|½ inci / 12 m / 13 mm|⅞ inci / 2 m|12 kg|

Total jalur lapangan 112 m dan inventori virtual 147 kg. Charge sebagai massa awal simulasi. Insulasi elastomer closed-cell sambungan vapor-sealed. Drain A/B DN40 masing-masing 8 m heat-traced 20 W/m; C DN32 sepanjang 5 m. Pitch drain 1:100.

**Aturan rute suction & oil return:** Pada beban minimum staging 1 kompresor (25% / 12,5 kW), kecepatan gas pada suction 3⅛ inci turun menjadi ~3,3 m/s. Jalur suction dari header evaporator **wajib turun miring kontinu (`≥ 1:100`) keluar dinding langsung menuju rack** tanpa *upward riser*; apabila elevasi rute memaksa naik ke atas plafon, wajib menggunakan **double suction riser** pada `RF-001/002`.

**Support pipa & anchor:** 12+14+8 trapeze A/B/C (total 34 titik), kanal galvanis 41×41×2,5 mm, 2 rod M10 per titik (68 rod), clamp dengan thermal insert. Pitch maks 2 m; tambah titik dekat valve. Asumsi support pada balok beton C30, 2 anchor M10 per trapeze, embedment model 70 mm. Dua GFN bertumpu pada pedestal/kaki +300 mm dengan 4 kaki/unit dan 4 anchor M12/unit, embedment model 90 mm ke dalam *reinforced topping* ≥ 125 mm (bebas menembus XPS/vapor barrier). EV anteroom digantung dari baja primer dengan 4 rod M12, beam clamp dan locknut. Panel kulit dan inti PIR bebas beban evaporator. Ceiling panel: rail tiap 2 m dengan 24 titik suspensi M10 ABF dan 12 ANT; vendor-style spreader dan vapor seal. Dimensi embedment adalah geometri BIM, kapasitas tarik beton/tepi slab tidak disertifikasi.

## 3 • Load list dan feeder untuk EL-001/002
400/230 V, 50 Hz, TN-S. Basis routing tray terbuka Cu XLPE 90 °C, ambient 35 °C; pemodelan gangguan prospektif 10 kA di MCC. MCCB utama 4P 400AF/320AT, Icu 36 kA. Incomer 4×185 mm² + PE95, 20 m. Pemutus cabang minimum 10 kA di model. PE terpisah; nomor terminal dan alokasi fasa L1/L2/L3 (untuk beban 1-fasa) wajib dicantumkan per feeder pada `EL-001`.

|Feeder|Tag Beban|Qty|Input per feeder|Proteksi model|Cu per feeder; panjang|
|---|---|---:|---:|---|---|
|Rak LT A/B|`CU-ABF-01A/B`|2|51 kW|MCCB 125 A 3P|3×50 + PE25; 22/26 m|
|Kompresor internal skid|Internal `CU-ABF-01A/B`|8|12 kW|MCCB motor 40 A + overload asumsi 26 A, start berurutan|3×6 + PE6; 4 m|
|Fan kondensor LT internal|Internal `CU-ABF-01A/B`|2 grup|3 kW|MCB 10 A + proteksi motor|4G2,5; 5 m|
|CU anteroom lengkap|`CU-ANT-01`|1|4,55 kW|MCB 20 A 3P + proteksi motor|4G4; 18 m|
|Fan EV A/B|`EV-ABF-01A/B`|2 grup|4 kW|MCB 16 A 3P + proteksi motor individual|4G4; 28/32 m|
|Fan EV C|`EV-ANT-01`|1|0,55 kW|MCB 6 A 3P + proteksi motor|4G1,5; 20 m|
|Defrost A/B|`EV-ABF-01A/B` (Heater)|2|24 kW|MCB 40 A 3P* + high-limit manual reset|4G10; 28/32 m|
|Lighting ABF/ANT|`LT-01..06` / `LT-07..08`|2|0,237 / 0,079 kW|RCBO 10 A 1P+N 30 mA (bagi fasa L1/L2)|3G2,5; 35/20 m|
|Heater lantai|`FH-01/02`|2|1 kW|RCBO 10 A 1P+N per cabang (bagi fasa L2/L3)|3G2,5; 25 m|
|Drain, frame/vent, glazing|`HT-DRN`, `HT-FRM`, `HT-GLZ`|3 grup|0,32 / 0,60 / 0,60 kW|RCBO 10 A 1P+N per grup (bagi fasa L1/L2/L3)|3G2,5; 30 m|
|PLC/PSU 24 VDC dan alarm|`MCC-01` / `PLC`|1|0,30 kW|MCB 6 A 1P+N (L1)|3G1,5; 5 m|

*Catatan proteksi Defrost: Arus nominal heater resistif 24 kW @ 400 V 3P adalah 34,64 A (margin ~15% pada MCB 40 A); verifikasi derating termal panel pada suhu ambien 35–40 °C di studi koordinasi proteksi (naikkan ke MCB 50 A bila diperlukan; kabel 4G10 sudah memenuhi kapasitas hantar arus).*

Connected 167,236 kW (internal skid dihitung sekali). Asumsi pf agregat 0,85: 284 A tiga fase ekuivalen pada full connected. Normal freeze dengan kedua heater defrost off dan satu heater lantai standby: 118,236 kW, sekitar 201 A. Ukuran/setting untuk studi SLD; appraisal gangguan, derating dan koordinasi kurva fisik membutuhkan data instalasi. Budget kabel mencakup tray, kabel kontrol shielded 12 run × 25 m, gland dan bonding.

## 4 • Cek performa, airflow dan acceptance simulasi
- **Kapasitas & Beban:** Beban rata-rata ABF: produk 69,44 + fan 8 + transmisi 4 + infiltrasi 6 + tray/troli 3 + misc 2 = 92,44 kW. Margin pada 100 kW bruto 7,56 kW. Defrost sesudah batch, satu zona sekali waktu. Kriteria batch seluruh probe inti ≤ −18 °C; laporkan overrun jika belum tercapai pada jam 12.
- **Airflow & Baffle Bypass (`B17`):** Dua zona masing-masing 36.000 m³/h = 10 m³/s. Pada clear flow area efektif 2,5 m²/zona, kecepatan model 4 m/s. Karena tinggi plafon 4.000 mm dan tinggi troli 2.100 mm menyisakan ruang bebas atas 1.900 mm, `ME-002` wajib memodelkan **drop baffle / false ceiling pada elevasi +2.200 mm** dan **seal samping** agar udara tidak *bypass* di atas atau samping troli, serta menyiapkan *curtain/divider* antar-zona saat defrost bergantian. Tampilkan bypass dan hitung ulang bila tinggi ikan mengubah free area.
- **Anteroom:** Envelope 1,3 + infiltrasi 4 + fan/manusia/lampu 1,2 + transien 1,5 = 8 kW.
- **Photometry:** ABF `6 × 6.400 × 0,75 (transmisi kaca) × 0,60 (utilization) × 0,80 (maintenance) / 80 = 173 lux` rata-rata; ANT `2 × 6.400 × 0,65 × 0,80 / 32 = 208 lux`. Target model lantai 150 lux. Periksa titik gelap di lorong antar-troli dan area pintu pada `QA-001`.
- **Urutan Defrost & Fail-safe:** Tutup suplai, hentikan pendinginan/fan zona, enable heater lewat interlock; terminasi coil +8 °C atau timeout 30 menit, drip 5 menit, lalu pendinginan ulang koil (fan tetap OFF hingga coil ≤ −5 °C; modulasi EEV menjaga tekanan hisap tidak jatuh ekstrem saat fan OFF), baru restart fan. Interlock pintu, high-limit dan status trip dicatat. Simulasikan sensor putus, kipas gagal, batch terlalu tebal dan loss of power.
- **Instruksi Google AI Studio:** Gunakan angka **Rev01.1**, tampilkan `SIM` pada title block, pakai ukuran lembar **A2 landscape (594 × 420 mm, skala 1:50)** untuk `GA-001/002` sesuai Addendum, tetapkan origin BIM `(0,0,0)` pada sudut kiri-bawah interior ABF (`FFL ±0,000`), pertahankan tag master lintas `GA/RF/EL`. Angka model dipakai langsung; jangan membuat nomor part atau kurva OEM. Kirim gambar dengan daftar deviasi terukur. Daftar 13 lembar dan basis geometri mengikuti dokumen Rev00 dan Addendum.

## Referensi pilihan
[Güntner GFN](https://guntner.com/products/air-coolers/blast) • [Manual keluarga Güntner](https://myguntner.com/documents/manual) • [Copeland catalogue](https://media.copeland.com/f938d376-1228-4365-80b2-b16b0107b0a6/copeland-general-product-catalogue-2024.pdf) • [Copeland ZB38KCE-TFD](https://www.hosbv.com/data/specifications/15324_Copeland%20ZB38KCE-TFD-551%20Specifications.pdf) • [Philips 910925867713](https://www.lighting.philips.com/content/signify-multibrand/aa/en/product/product-detail-page.910925867713_EU.html).
Katalog mengidentifikasi seri/tipe; duty pada titik proyek, dimensi konfigurasi custom dan harga merupakan asumsi Rev01.1. Standardisasi dua skid identik, satu tipe lampu dan kit kontrol seragam mengurangi variasi suku cadang. Tidak tersedia quotation pembanding untuk klaim harga terendah.

## Rekonsiliasi biaya Rev01.1 (IDR, sebelum pajak)
Harga simulasi internal terkunci Rev01, 11 Desember 2026. Kontingensi 15%; batas paket mengikuti Rev00. *(Catatan: tambahan catwalk atap untuk servis `LT-01..06`, opsi MCB 50 A defrost, atau zone divider curtain bila diperlukan di luar allowance standar dicatat pada variasi RFQ).*

|ID|Tag|Item|Qty|Unit|Material/unit|Jasa/unit|Jumlah|Gambar|
|---|---|---|---:|---|---:|---:|---:|---|
|B01|`CU-ABF-01A/B`|Skid SIM-LT50, 4 Copeland ZF49K5E-TFD + condenser 105 kW, economiser, starter internal dan oil management|2|set|475000000|35000000|1020000000|RF-001|
|B02|`EV-ABF-01A/B`|Güntner GFN SIM-GFN50, 50 kW, 36.000 m³/h, heater 24 kW|2|set|190000000|16000000|412000000|RF-001|
|B03|`CU-ANT-01`|Copeland ZB38KCE-TFD SIM-MT08 + condenser 14 kW|1|set|68000000|6000000|74000000|RF-001|
|B04|`EV-ANT-01`|Güntner GGHN SIM-GGHN08, 8 kW, off-cycle|1|set|32000000|3000000|35000000|RF-001|
|B05|`V-A/B/C`|Danfoss ETS/EKE, EVR, filter, isolasi, transmitter dan KP per sirkuit; harga rata-rata|3|set|32000000|3000000|105000000|RF-001|
|B06|`PIPE-01`|Pipa ACR lapangan 112 m, 34 trapeze dan insulasi; tarif rata-rata per m|112|m|1050000|410000|163520000|RF-002|
|B07|`REF-01`|R448A untuk simulasi A65/B70/C12 kg|147|kg|310000|0|45570000|RF-002|
|B08|`PN-ABF`|PIR joint 150 mm, dinding ABF termasuk partisi bersama, plafon; luas bruto|224|m²|810000|160000|217280000|AR-001|
|B09|`PN-ANT`|PIR joint 100 mm, tiga dinding anteroom dan plafon; luas bruto|96|m²|630000|140000|73920000|AR-001|
|B10|`FL-ABF`|Lantai freezer berinsulasi, vapor barrier, frost protection dan topping (≥125 mm)|80|m²|1350000|480000|146400000|AR-002|
|B11|`FL-ANT`|Lantai anteroom, insulasi dan finishing antiselip|32|m²|750000|320000|34240000|AR-002|
|B12|`DR-01`|Pintu sliding insulated ABF, frame heater dan internal release|1|set|48000000|6000000|54000000|AR-001|
|B13|`DR-02`|Pintu insulated anteroom (sliding/double-leaf) dengan internal release|1|set|27000000|4000000|31000000|AR-001|
|B14|`PN-ACC`|Seal, flashing (termasuk step 150/100 mm), penggantung plafon, relief port dan hardware|1|lot|47000000|12000000|59000000|AR-002|
|B15|`TR-01`|Troli SS304 (`T01–T20`), beban produk 500 kg, 20 tingkat adjustable|20|unit|11000000|0|220000000|ME-001|
|B16|`TY-01`|Tray terbuka SS304, muatan rata-rata 25 kg|400|unit|530000|0|212000000|ME-001|
|B17|`PL-01`|Plenum, drop baffle (+2.200 mm) dan seal bypass, dua zona|2|set|19000000|6000000|50000000|ME-002|
|B18|`DW-01`|Drain evaporator, insulasi, heat tracing zona dingin|3|jalur|4000000|2000000|18000000|ME-002|
|B19|`MCC-01`|Schneider MCC 320 A, M241/TM3 dan HMI; starter internal sudah termasuk skid|1|set|152000000|16000000|168000000|EL-001|
|B20|`CBL-01`|Feeder, tray, kontrol, gland dan bonding sesuai EL Rev01.1|1|lot|94000000|31000000|125000000|EL-002|
|B21|`LT-01..06`|Philips WT490C sisi hangat di atas plafon, termasuk glazing thermal-break dan heater|6|unit|6800000|1100000|47400000|EL-002|
|B22|`LT-07..08`|Philips WT490C 910925867713 direct mount anteroom|2|unit|3400000|400000|7600000|EL-002|
|B23|`INS-01`|Probe inti 4, udara 6, coil 2, door switch 2, alarm orang terjebak dan E-stop|1|lot|32000000|7000000|39000000|AU-001|
|B24|`TEST-01`|Uji kebocoran, commissioning, mapping suhu/aliran dan dokumentasi|1|lot|0|52000000|52000000|QA-001|
|B25|`MOB-01`|Mobilisasi, logistik dan lifting|1|lot|0|48000000|48000000|GA-001|

Biaya langsung Rp3.457.930.000, total dengan kontingensi 15% Rp3.976.619.500. Selisih terhadap Rev00 Rp480.343.500.
