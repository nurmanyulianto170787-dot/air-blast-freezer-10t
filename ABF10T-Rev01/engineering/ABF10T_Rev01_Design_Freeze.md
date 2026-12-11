# ABF-10T • Rev01 • Basis terkunci untuk simulasi dan drafting
11 Desember 2026 | Dokumen pengendali RF, ME, AR, EL, AU dan QA. Rev01 menggantikan keputusan terbuka Rev00. Status seluruh baris di bawah **SIM-FROZEN**. Nomor tipe komersial mengidentifikasi referensi produk. Kode yang diawali SIM mengidentifikasi konfigurasi proyek. Nilai duty, arus, envelope BIM, berat, tarif dan panjang rute merupakan masukan model. Penggunaan fisik membutuhkan seleksi OEM, data situs dan verifikasi engineer lapangan tersendiri.

## 1 • Peralatan, tata letak dan kontrol
|Tag|Pilihan dan jumlah|Parameter gambar/simulasi|
|---|---|---|
|CU-ABF-01A/B|2 skid rakitan SIM-LT50, masing-masing 4 Copeland ZF49K5E-TFD dengan vapor injection, ekonomiser dan oil management untuk rack paralel|4 tahap per skid, masing-masing 12,5 kW dingin / 12 kW input asumsi; 50 kW/skid pada Te/Tc −42/+45 °C, R448A. Rotasi lead menurut jam kerja. Kondensor udara per skid 105 kW buang panas, fan total 3 kW. Skid 3.600 × 1.500 × 2.000 mm, akses servis 1.000 mm.|
|CU-ANT-01|1 Copeland ZB38KCE-TFD, paket SIM-MT08|8 kW dingin pada −3/+45 °C, input kompresor 4 kW, kondensor 14 kW, fan 0,55 kW; envelope 1.600 × 800 × 1.200 mm.|
|EV-ABF-01A/B|2 Güntner GFN konfigurasi proyek SIM-GFN50|Per unit 50 kW bruto, fan total 4 kW, 36.000 m³/h pada 180 Pa eksternal, fin pitch 10 mm, heater 24 kW. Envelope 3.200 × 1.200 × 2.100 mm, 650 kg basah asumsi; floor-mounted di plenum. Sediakan 900 mm untuk cabut fan.|
|EV-ANT-01|1 Güntner GGHN konfigurasi SIM-GGHN08|8 kW, 4.000 m³/h, fan 0,55 kW, off-cycle defrost, 1.600 × 650 × 650 mm, massa basah 100 kg.|
|V-A/B/C|Danfoss per sirkuit|A/B masing-masing ETS 100 + EKE 1C, EVR 32, DCR, SGP dan GBC. C memakai ETS 12.5 + EKE 1C, EVR 10, DML, SGP dan GBC. Gambar dua pressure transmitter AKS 32R, HP/LP KP dan service isolator per sirkuit. Spool adaptor mengikuti OD line schedule.|
|LT-01…08|8 Philips Pacific LED Gen5 WT490C, 910925867713, 39,5 W / 6.400 lm / IP66|6 ABF di ruang servis sisi hangat melalui glazing insulasi tiga lapis dengan thermal break dan frame heater; 2 langsung di anteroom. Revisi ini memindahkan luminer/driver ABF keluar ruang −35 °C. Envelope glazing 1.400 × 350 mm, seal kontinu dan akses penggantian dari sisi hangat.|
|MCC/PLC|Schneider Electric Compact NSX, Acti9, TeSys, Modicon M241 + TM3, HMI Harmony 7 inci|32 DI/24 DO/16 AI dengan modul input probe sesuai jenis sensor. Empat probe inti, enam probe udara, dua sensor coil, dua door switch; kontrol valve lokal. Safety chain hardwired, PLC membaca auxiliary feedback.|
|AR/ME|Panel PIR joint cam-lock 150/100 mm, kulit prepainted steel 0,5 mm per sisi; floor insulation XPS ABF 150 mm, ANT 100 mm|Lantai ABF heater 2 × 1 kW duty/standby. Troli/tray SS304. Dua pintu clear 1.800 × 2.400 mm, internal release; pintu ABF heated frame. Dua relief vent heated pada ABF, satu per zona.|

## 2 • Line, charge, hanger dan anchor
Tubing ACR tembaga EN 12735-1. Dimensi pipa refrigeran adalah **OD**. Unit kondensasi mencakup discharge header, receiver, relief assembly dan economiser internal. Panjang di bawah one-way per line, termasuk offset pada model. Sistem split per sirkuit; A dan B independen.
|Sirkuit|Suction OD / panjang / insulasi|Liquid OD / panjang / insulasi|Discharge internal skid|Charge inventori simulator|
|---|---|---|---|---|
|A|3⅛ inci / 20 m / 40 mm|1⅛ inci / 20 m / 19 mm|2⅛ inci / 4 m|65 kg|
|B|3⅛ inci / 24 m / 40 mm|1⅛ inci / 24 m / 19 mm|2⅛ inci / 4 m|70 kg|
|C|1⅛ inci / 12 m / 25 mm|½ inci / 12 m / 13 mm|⅞ inci / 2 m|12 kg|

Total jalur lapangan 112 m dan inventori virtual 147 kg. Charge sebagai massa awal simulasi. Insulasi elastomer closed-cell sambungan vapor-sealed. Drain A/B DN40 masing-masing 8 m heat-traced 20 W/m; C DN32 sepanjang 5 m. Pitch drain 1:100. Modelkan jalur suction horizontal turun menuju rack, riser terpisah untuk kajian oil return saat staging.
Support pipa: 12+14+8 trapeze A/B/C, kanal galvanis 41×41×2,5 mm, 2 rod M10 per titik (68 rod), clamp dengan thermal insert. Pitch maks 2 m; tambah titik dekat valve. Asumsi support pada balok beton C30, 2 anchor M10 per trapeze, embedment model 70 mm. Dua GFN bertumpu pada slab dengan 4 kaki/unit dan 4 anchor M12/unit, embedment model 90 mm. EV anteroom digantung dari baja primer dengan 4 rod M12, beam clamp dan locknut. Panel kulit dan inti PIR bebas beban evaporator. Ceiling panel: rail tiap 2 m dengan 24 titik suspensi M10 ABF dan 12 ANT; vendor-style spreader dan vapor seal. Dimensi embedment adalah geometri BIM, kapasitas tarik beton/tepi slab tidak disertifikasi.

## 3 • Load list dan feeder untuk EL-001/002
400/230 V, 50 Hz, TN-S. Basis routing tray terbuka Cu XLPE 90 °C, ambient 35 °C; pemodelan gangguan prospektif 10 kA di MCC. MCCB utama 4P 400AF/320AT, Icu 36 kA. Incomer 4×185 mm² + PE95, 20 m. Pemutus cabang minimum 10 kA di model. PE terpisah; nomor terminal per feeder.
|Feeder|Qty|Input per feeder|Proteksi model|Cu per feeder; panjang|
|---|---:|---:|---|---|
|Rak LT A/B|2|51 kW|MCCB 125 A 3P|3×50 + PE25; 22/26 m|
|Kompresor internal skid|8|12 kW|MCCB motor 40 A + overload asumsi 26 A, start berurutan|3×6 + PE6; 4 m|
|Fan kondensor LT internal|2 grup|3 kW|MCB 10 A + proteksi motor|4G2,5; 5 m|
|CU anteroom lengkap|1|4,55 kW|MCB 20 A 3P + proteksi motor|4G4; 18 m|
|Fan EV A/B|2 grup|4 kW|MCB 16 A 3P + proteksi motor individual|4G4; 28/32 m|
|Fan EV C|1|0,55 kW|MCB 6 A 3P + proteksi motor|4G1,5; 20 m|
|Defrost A/B|2|24 kW|MCB 40 A 3P + high-limit manual reset|4G10; 28/32 m|
|Lighting ABF/ANT|2|0,237 / 0,079 kW|RCBO 10 A 1P+N 30 mA per grup|3G2,5; 35/20 m|
|Heater lantai|2|1 kW|RCBO 10 A per cabang|3G2,5; 25 m|
|Drain, frame/vent, glazing|3 grup|0,32 / 0,60 / 0,60 kW|RCBO 10 A per grup|3G2,5; 30 m|
|PLC/PSU 24 VDC dan alarm|1|0,30 kW|MCB 6 A 1P+N|3G1,5; 5 m|

Connected 167,236 kW (internal skid dihitung sekali). Asumsi pf agregat 0,85: 284 A tiga fase ekuivalen pada full connected. Normal freeze dengan kedua heater defrost off dan satu heater lantai standby: 118,236 kW, sekitar 201 A. Ukuran/setting untuk studi SLD; appraisal gangguan, derating dan koordinasi kurva fisik membutuhkan data instalasi. Budget kabel mencakup tray, kabel kontrol shielded 12 run × 25 m, gland dan bonding.

## 4 • Cek performa dan acceptance simulasi
- Beban rata-rata ABF: produk 69,44 + fan 8 + transmisi 4 + infiltrasi 6 + tray/troli 3 + misc 2 = 92,44 kW. Margin pada 100 kW bruto 7,56 kW. Defrost sesudah batch, satu zona sekali waktu. Kriteria batch seluruh probe inti ≤ −18 °C; laporkan overrun jika belum tercapai pada jam 12.
- Dua zona masing-masing 36.000 m³/h = 10 m³/s. Pada clear flow area efektif 2,5 m²/zona, kecepatan model 4 m/s. Tampilkan bypass dan hitung ulang bila tinggi ikan mengubah free area. Anteroom: envelope 1,3 + infiltrasi 4 + fan/manusia/lampu 1,2 + transien 1,5 = 8 kW.
- Lampu: ABF 6×6.400×0,75 transmisi kaca×0,60 utilization×0,80 maintenance /80 = 173 lux rata-rata; ANT 2×6.400×0,65×0,80/32 = 208 lux. Target model lantai 150 lux. Periksa titik gelap pada troli dan pintu di QA.
- Defrost: tutup suplai, hentikan pendinginan/fan zona, enable heater lewat interlock; terminasi coil +8 °C atau timeout 30 menit, drip 5 menit, restart fan setelah coil ≤ −5 °C. Interlock pintu, high-limit dan status trip dicatat. Simulasikan sensor putus, kipas gagal, batch terlalu tebal dan loss of power.
- Untuk Google AI Studio: gunakan angka Rev01, tampilkan SIM pada title block, pertahankan tag lintas GA/RF/EL. Angka model dipakai langsung; jangan membuat nomor part atau kurva OEM. Kirim gambar dengan daftar deviasi terukur. Standar gambar, daftar 13 lembar dan geometri ruang mengikuti dokumen Rev00.

## Referensi pilihan
[Güntner GFN](https://guntner.com/products/air-coolers/blast) • [Manual keluarga Güntner](https://myguntner.com/documents/manual) • [Copeland catalogue](https://media.copeland.com/f938d376-1228-4365-80b2-b16b0107b0a6/copeland-general-product-catalogue-2024.pdf) • [Copeland ZB38KCE-TFD](https://www.hosbv.com/data/specifications/15324_Copeland%20ZB38KCE-TFD-551%20Specifications.pdf) • [Philips 910925867713](https://www.lighting.philips.com/content/signify-multibrand/aa/en/product/product-detail-page.910925867713_EU.html).
Katalog mengidentifikasi seri/tipe; duty pada titik proyek, dimensi konfigurasi custom dan harga merupakan asumsi Rev01. Standardisasi dua skid identik, satu tipe lampu dan kit kontrol seragam mengurangi variasi suku cadang. Tidak tersedia quotation pembanding untuk klaim harga terendah.

## Rekonsiliasi biaya Rev01 (IDR, sebelum pajak)
Harga simulasi internal, 11 Desember 2026. Kontingensi 15%; batas paket mengikuti Rev00.

|ID|Item|Qty|Unit|Material/unit|Jasa/unit|Jumlah|
|---|---|---:|---|---:|---:|---:|
|B01|Skid SIM-LT50, 4 Copeland ZF49K5E-TFD + condenser 105 kW, economiser dan oil management|2|set|475000000|35000000|1020000000|
|B02|Güntner GFN SIM-GFN50, 50 kW, 36.000 m³/h, heater 24 kW|2|set|190000000|16000000|412000000|
|B03|Copeland ZB38KCE-TFD SIM-MT08 + condenser 14 kW|1|set|68000000|6000000|74000000|
|B04|Güntner GGHN SIM-GGHN08, 8 kW, off-cycle|1|set|32000000|3000000|35000000|
|B05|Danfoss ETS/EKE, EVR, filter, isolasi, transmitter dan KP per sirkuit; harga rata-rata|3|set|32000000|3000000|105000000|
|B06|Pipa ACR lapangan 112 m, 34 trapeze dan insulasi; tarif rata-rata per m|112|m|1050000|410000|163520000|
|B07|R448A untuk simulasi A65/B70/C12 kg|147|kg|310000|0|45570000|
|B08|PIR joint 150 mm, dinding ABF termasuk partisi bersama, plafon; luas bruto|224|m²|810000|160000|217280000|
|B09|PIR joint 100 mm, tiga dinding anteroom dan plafon; luas bruto|96|m²|630000|140000|73920000|
|B10|Lantai freezer berinsulasi, vapor barrier, frost protection dan topping|80|m²|1350000|480000|146400000|
|B11|Lantai anteroom, insulasi dan finishing antiselip|32|m²|750000|320000|34240000|
|B12|Pintu sliding insulated ABF, frame heater dan internal release|1|set|48000000|6000000|54000000|
|B13|Pintu insulated anteroom dengan internal release|1|set|27000000|4000000|31000000|
|B14|Seal, flashing, penggantung plafon, relief port dan hardware|1|lot|47000000|12000000|59000000|
|B15|Troli SS304, beban produk 500 kg, 20 tingkat adjustable|20|unit|11000000|0|220000000|
|B16|Tray terbuka SS304, muatan rata-rata 25 kg|400|unit|530000|0|212000000|
|B17|Plenum, baffle dan seal bypass, dua zona|2|set|19000000|6000000|50000000|
|B18|Drain evaporator, insulasi, heat tracing zona dingin|3|jalur|4000000|2000000|18000000|
|B19|Schneider MCC 320 A, M241/TM3 dan HMI; starter internal sudah termasuk skid|1|set|152000000|16000000|168000000|
|B20|Feeder, tray, kontrol, gland dan bonding sesuai EL Rev01|1|lot|94000000|31000000|125000000|
|B21|Philips WT490C sisi hangat, termasuk glazing thermal-break dan heater|6|unit|6800000|1100000|47400000|
|B22|Philips WT490C 910925867713 direct mount|2|unit|3400000|400000|7600000|
|B23|Probe inti 4, udara 6, door switch 2, alarm orang terjebak dan E-stop|1|lot|32000000|7000000|39000000|
|B24|Uji kebocoran, commissioning, mapping suhu/aliran dan dokumentasi|1|lot|0|52000000|52000000|
|B25|Mobilisasi, logistik dan lifting|1|lot|0|48000000|48000000|

Biaya langsung Rp3.457.930.000, total dengan kontingensi Rp3.976.619.500. Selisih terhadap Rev00 Rp480.343.500.