# Audit kelayakan shop drawing dan BIM • ABF-10T
11 Desember 2026. Penilaian pada lembar runtime Rev01.1 dan tampilan interior BIM, dengan inspeksi teks SVG ME-001, AR-002, RF-002, EL-003 serta objek DW-01. Review paket sebelumnya mencakup navigasi 13 lembar dan sampel EV-ABF-01A. File ekspor final tidak diukur dalam audit ini.

## Putusan berdasarkan penggunaan
- Studi kasus simulasi dan presentasi portofolio: layak bila diberi label FOR REVIEW.
- Review tata letak dan BIM lintas disiplin: layak bersyarat. Envelope, datum, hubungan ke gambar dan BOM membantu koordinasi. Konflik hanya dapat ditutup sesudah perbaikan dibuktikan dengan dimensi aktual.
- Shop drawing untuk fabrikasi, pemasangan, atau wiring panel: revisi dan ajukan kembali. BIM untuk spool/fabrikasi atau as-built: kelayakan belum dibuktikan.

## Bukti dan kriteria penerimaan
|Prioritas / sumber|Bukti yang dapat direproduksi|Keluaran yang diminta|
|---|---|---|
|1 · RF-002|Judul lembar 1:50/NTS; judul denah dan scale bar 1:75. Label profil A memberi +1,720 → +0,500 m; tabel memberi +1,715 → +0,600 m. B akhir juga +0,500 versus +0,600. Tabel berjudul A/B/C hanya menampilkan segmen A/B dan offset C1-FIX. Nama rute terpotong dalam sel. Teks tabel SVG memakai font-size 2,2 pada lembar A3, di bawah acuan 2,5 bila transformasi cetak satu banding satu.|Terbitkan denah/profil segmen A/B/C dari sumber yang sama, beri dimensi centerline, fitting, titik support serta data spool. Ukur skala, teks, dan label di PDF asli.|
|2 · ME-001|Envelope 900×1.200×2.100 mm, hollow SS304 40×40×2, caster Ø150, 20 tingkat pitch 95 tersedia. Celah basis nominal tertulis 45 mm tetapi detail dan baris zona 42 mm pada ikan tebal 50 mm.|Tunjukkan rantai pitch termasuk tebal tray/rel; cutting list, posisi dan panjang rel, detail las, dudukan serta pola baut roda. Cek satu troli dapat difabrikasi dari gambar.|
|3 · AR-002|Lembar menempatkan vapor barrier pada −125 mm, di atas XPS. Basis Rev01.1 menyebut urutan dari bawah slab, vapor barrier, XPS, topping. Pernyataan zero kondensasi pada detail glazing tidak disertai pembuktian di lembar.|Selaraskan susunan lapisan, datum dan definisi tiap membran; detailkan kontinuitas di dinding, ambang dan penetrasi serta penyangga glazing/catwalk. Bedakan sisa embedment ke muka bawah topping dari jarak ke vapor barrier.|
|4 · EL-003|Tersedia fungsi rung, kelompok X1–X5, serta schedule W-01…07. Satu ID W-05 merangkum tiga sirkuit; X3:1–36 mencantumkan beberapa fungsi bersama.|Pisahkan ID per kabel dan detailkan core, ferrule, terminal asal/tujuan, alamat I/O, kontak dan referensi silang; uji telusur satu loop E-stop dan satu loop defrost dari lapangan hingga panel.|
|5 · BIM DW-01|Objek dapat dipilih; properti memuat DN40, run 8.000 mm, slope 1:100, invert, B18 dan tautan gambar. Koordinat dipaparkan sebagai rentang X/Y. Tampilan interior terbaca sebagai envelope dan sistem; panel inspeksi dan layer menutup sebagian viewport sempit.|Untuk bukti pemasangan, terbitkan potongan terukur pada konflik: centerline drain, fitting/trap, insulasi, bracket, step-over dan envelope cabut fan pada posisi final. Cocokkan dengan AR-002/ME-002. Buka GLB di viewer independen, cek unit, datum dan geometri sampel.|
 
## Gate keputusan
Terima fase simulasi/koordinasi. Pertahankan ELQA-01 closed with accepted deviation. Sebelum paket disebut siap shop drawing, demonstrasikan tiga uji dari dokumen terbit: fabrikasi satu troli, pemasangan satu spool B-S1, dan terminasi satu loop panel. Pada ketiganya, seluruh dimensi dan identitas komponen harus dapat ditelusuri tanpa asumsi baru oleh pelaksana.
