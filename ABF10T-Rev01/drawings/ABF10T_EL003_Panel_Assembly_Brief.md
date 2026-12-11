# MCC-01 • Brief gambar perakitan panel ABF-10T
Target: paket panel yang dapat dirakit dan diuji dari gambar terbit. Status dokumen ini: instruksi drafting. Referensi visual pemilik: ATS-AMF-500kVA-wiring.pdf, terutama keterkaitan simbol perangkat, nomor kawat pada jalur, daftar komponen dan tabel dari–ke. Untuk ABF tambahkan detail mekanis dan elektris sampai ke terminal.

## Instruksi Google AI Studio
Pada aplikasi ABF-10T, kembangkan EL-003 menjadi buku gambar panel MCC-01 multi-sheet A3 landscape. Gunakan IEC 60617 untuk simbol dan IEC 61082-1 untuk penyajian. Tampilkan garis penghantar nyata dari pin ke pin, titik percabangan, jembatan terminal, label potensial, nomor kawat di kedua ujung, identitas perangkat dan lokasi kontak/coil pada halaman-grid. Sediakan referensi dua arah ke EL-001, EL-002 dan AU-001. Pastikan cetakan monokrom tetap terbaca. Pakai susunan halaman berikut sebagai lanjutan gap map.

|Sheet|Yang harus dapat dilakukan teknisi|
|---|---|
|S01 indeks dan legenda|Menemukan rangkaian, revisi, lokasi panel/skid/field dan kondisi referensi NO/NC.|
|S02 daya multi-line|Menelusuri L1/L2/L3/N/PE dari incoming ke setiap feeder, proteksi, pemutus lokal, terminal dan beban. Batas MCC terhadap starter di skid Copeland ditandai pada terminal antarmuka.|
|S03 distribusi kontrol|Menelusuri catu dan return 230 VAC dan 24 VDC, proteksi cabang, PE, shield, dan distribusi ke daun pintu.|
|S04 stop, trip, alarm dan reset|Membedakan jalur hardwired, kontak umpan balik dan input monitoring PLC; melacak tombol trapped-person hingga sirene serta sumber catunya.|
|S05 kontrol peralatan|Merakit rangkaian fan, defrost A/B, valve, heater lantai, drain dan frame. Gambar command, interlock, high-limit dan feedback secara terpisah. Pecah halaman bila padat.|
|S06 digital I/O|Menemukan slot, channel, common, relay perantara dan pasangan terminal setiap sinyal.|
|S07 analog dan jaringan|Menelusuri tiap probe/transmitter ke pembaca yang benar serta bus RS-485 ke station dan ujung terminasi.|
|S08 terminal dan kabel lapangan|Memasang terminal strip sesuai urutan fisik, sisi dalam/luar, bridge, end stop, PE, spare, gland, core, ferrule dan terminal tujuan.|
|S09 panel assembly|Memasang enclosure, backplate, pintu, DIN rail, duct, bar PE/N dan gland plate dari tampak berdimensi. Beri datum X/Y, ukuran dan lokasi cutout, clearances, swing pintu serta jalur harness pintu. Sediakan mounting/drilling schedule dan panjang potong rail/duct.|
|S10 daftar rakit dan FAT|Mengambil komponen dari BOM per tag/order code/qty, menyiapkan kawat dari wire list, mencocokkan label, lalu mencatat uji continuity dan uji fungsi per loop.|

## Kontrak wire list dan keluaran
Satu baris per konduktor fisik dengan kolom: wire ID, lokasi/perangkat/pin asal, lokasi/perangkat/pin tujuan, potensial atau sinyal, warna, luas penampang, kabel/core (untuk multicore), ferrule/marker kedua ujung, lembar-grid, dan test ID. Beri jumper dan shield entry tersendiri. Pisahkan identitas net listrik dari identitas potongan kawat. ID feeder LP-ABF-A, LP-ABF-B dan LP-ANT-C masing-masing harus menunjuk kabel dan core sendiri. Ekspor PDF/SVG multi-sheet serta BOM, terminal plan, wire list dan I/O map CSV dari data yang sama dengan simulator.

## Urutan eksekusi dan bukti lulus
Kerjakan loop defrost A lebih dahulu, lengkap dari probe ke pengendali, lalu dari output ke interface, switching, heater dan auxiliary feedback. Sertakan cabang daya heater, suplai coil, permissive dan pengaman sesuai cause-effect yang disetujui. Putuskan satu kawat kontrol virtual: lacak wire ID dan dua terminal, amati perintah tetap aktif, hilangnya tegangan coil dan perubahan feedback. Lanjutkan pola yang lolos ke semua sirkuit.
 
Sebelum memberi status siap rakit fisik: cocokkan pinout dan dimensi komponen dengan SKU/datasheet terpilih; cocokkan drilling plan, proteksi dan penampang dengan perhitungan serta review panel; pastikan seluruh konduktor punya endpoint sah, referensi silang terbaca dan semua baris BOM memiliki kuantitas. Perangkat atau pin virtual diberi SIM pada tampilan dan ekspor. Status awal terbit FOR REVIEW; dokumentasikan hasil pemeriksaan serta revisi yang diperiksa sebelum pelepasan untuk rakit.
