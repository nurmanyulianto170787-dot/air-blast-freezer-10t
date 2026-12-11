# Verifikasi lanjutan GA-001 dan RF-002 • Rev01.1
11 Desember 2026. Tindak lanjut [review kedua](ABF10T_GA001_Recheck_Rev01.1.md). Lingkup uji langsung: R03 dan R04 pada preview aplikasi.

|Uji|Hasil teramati|Putusan|
|---|---|---|
|R03 profil terkoreksi|8.500 mm horizontal, turun 85 mm dari +1,800 ke +1,715 m. A-S3 mulai +1,715 m. CHECK-06B LOLOS.|Sesuai ambang 1,000%.|
|R03 sebelum koreksi|Preset 80 mm / 8.500 mm menghasilkan CLASH pada A-S2, 0,941%.|Regresi negatif lulus.|
|R03 putus elevasi|Preset A-S2 berakhir +1,715 m dan A-S3 mulai +1,720 m menghasilkan CLASH dengan lokasi diskontinuitas.|Regresi kontinuitas lulus.|
|R04 pengukuran internal SVG|R04 TERVERIFIKASI. Lembar 594 × 420 mm, scale bar 5.000 mm = 100,00 mm, bentang 14.400 mm = 288,00 mm, teks minimum 2,50 mm.|Kesalahan skala pada preview telah dikoreksi.|
|R04 file terbit|File hasil ekspor SVG dan PDF belum diukur independen pada uji ini.|Pada saat uji preview, verifikasi akhir masih terbuka: periksa kedua dokumen pada ukuran asli terhadap bentang dan scale bar di atas.|

R03 ditutup untuk model simulasi. R01, R02, R05 mengikuti hasil review kedua. Setelah uji negatif, profil terkoreksi dipulihkan dan denah kembali menampilkan 0 clash geometri aktif.

## Penutupan R04 • 11 Desember 2026

**Keputusan: R04 ditutup untuk ABF10T-GA-001-S01 Rev01.1.** Dasar penerimaan adalah laporan pengukuran independen dari drafter pada file SVG dan PDF terbit. Pengujian preview oleh reviewer tercatat pada tabel sebelumnya. File PDF yang diidentifikasi drafter adalah `ABF10T-GA-001-S01-R01_1.pdf`.

|Parameter pada file terbit|Kriteria|Hasil yang dilaporkan pada SVG dan PDF|
|---|---:|---:|
|Halaman A2 landscape|594 × 420 mm|594 × 420 mm|
|Bentang fisik bangunan 14.400 mm pada 1:50|288,00 mm|288,00 mm|
|Dimensi luar 14.400 mm pada 1:50|288,00 mm|288,00 mm|
|Scale bar 5.000 mm pada 1:50|100,00 mm|100,00 mm|
|Tinggi huruf minimum|≥ 2,50 mm|2,50 mm|

Cakupan bukti: Warna CAD dan Monokrom ISO, konfigurasi default dengan 0 clash geometri aktif. Drafter melaporkan ekspor PDF A2 vektor langsung, pembaruan `@media print` pada ukuran asli (1:1 terhadap lembar), dan tombol **Uji Skala SVG & PDF (R04)**. Skala model pada lembar tetap 1:50.

Dengan penutupan ini, seluruh lima temuan review GA-001 (R01–R05) berstatus selesai dalam lingkup simulasi dan drafting Rev01.1.
