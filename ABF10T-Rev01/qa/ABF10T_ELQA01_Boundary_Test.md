# ELQA-01 • Verifikasi batas pembulatan
11 Desember 2026. Tindak lanjut [review tampilan](ABF10T_ELQA01_Display_Regression.md).

Pada preview ME-002 → Heatmap ELQA-01, reviewer mengubah input numerik panel regresi ke 162 lalu kembali ke 161 lux. Faktor lokal panel 0,93. Hasil dibaca dari keluaran interaktif “Keputusan Aktual”.

|Nominal|Hasil mentah|Tampilan bulat|Keputusan teramati|
|---:|---:|---:|---|
|162 lux|150,66 lux|151 lux|LOLOS|
|161 lux|149,73 lux|150 lux|GAGAL|

Kedua kasus lulus uji perilaku. Temuan pembulatan ditutup untuk panel yang diuji. Sakelar fluks simulasi utama tidak diubah. Bukti berupa pengujian UI, tanpa inspeksi kode atau pengukuran fisik.

ELQA-01 tetap terbuka untuk LT-09…14: identitas dan rating luminer sesuai suhu serta cold-start, lalu fotometri IES/LDT dan evaluasi minimum area kerja di kedua bidang dengan toleransi tipe terpilih. Pilihan enam titik tetap DRAFT.

## Keputusan planning • disposisi akhir 11 Desember 2026
**ELQA-01: CLOSED WITH ACCEPTED DEVIATION — SIMULATION ONLY.** Keputusan ini menggantikan status terbuka pada kronologi di atas dan review terdahulu. Berlaku untuk baseline koordinasi ABF-10T Rev01.1.

- Bekukan enam posisi lokal LT-09…14 dan empat insert BFI-01…04 untuk seluruh gambar lanjutan. Gunakan model generik Philips, 39,5 W per titik sebagai asumsi daya. Beri keterangan pada schedule: “SIM — tipe pengadaan belum dipilih”. Kode 910925867713 tetap referensi luminer sisi hangat; jangan tetapkan kode tersebut sebagai tipe lokal terpasang di ABF −35 °C.
- Terima deviasi simulasi terhadap sasaran minimum 150 lux saat fluks −7%: minimum bidang kerja 145 lux dan lantai 142 lux. Pertahankan angka, indikator gagal dan hasil nominal 156/153 lux di aplikasi sebagai rekam desain. Penutupan administratif dan hasil fotometri memakai kolom status tersendiri.
- GA-002 dan ME-002 boleh dipakai sebagai acuan koordinasi. Temuan ini tidak menghambat pengerjaan lembar berikut. RAB simulasi sebelum pajak Rp4.035.039.500.
- Bila proyek memasuki pengadaan atau konstruksi, buka verifikasi tersendiri untuk order code, suhu operasi/cold-start dan IES/LDT aktual pada dua bidang. Disposisi simulasi ini tidak memberikan persetujuan pembelian atau pemasangan.
