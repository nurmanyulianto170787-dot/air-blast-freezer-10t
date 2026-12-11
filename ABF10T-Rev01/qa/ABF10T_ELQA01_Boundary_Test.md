# ELQA-01 • Verifikasi batas pembulatan
11 Desember 2026. Tindak lanjut [review tampilan](ABF10T_ELQA01_Display_Regression.md).

Pada preview ME-002 → Heatmap ELQA-01, reviewer mengubah input numerik panel regresi ke 162 lalu kembali ke 161 lux. Faktor lokal panel 0,93. Hasil dibaca dari keluaran interaktif “Keputusan Aktual”.

|Nominal|Hasil mentah|Tampilan bulat|Keputusan teramati|
|---:|---:|---:|---|
|162 lux|150,66 lux|151 lux|LOLOS|
|161 lux|149,73 lux|150 lux|GAGAL|

Kedua kasus lulus uji perilaku. Temuan pembulatan ditutup untuk panel yang diuji. Sakelar fluks simulasi utama tidak diubah. Bukti berupa pengujian UI, tanpa inspeksi kode atau pengukuran fisik.

ELQA-01 tetap terbuka untuk LT-09…14: identitas dan rating luminer sesuai suhu serta cold-start, lalu fotometri IES/LDT dan evaluasi minimum area kerja di kedua bidang dengan toleransi tipe terpilih. Pilihan enam titik tetap DRAFT.