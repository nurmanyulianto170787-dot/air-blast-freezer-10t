# ABF-10T • Addendum standar gambar Rev01
Berlaku untuk 13 nomor gambar pada register Rev00. Basis peralatan, dimensi dan rating simulasi mengikuti ABF Rev01. Drafter menggunakan aturan ini sejak GA-001.

|Lembar|Konvensi dari contoh TIM-1000|Penerapan ABF|
|---|---|---|
|GA-001/002|GA contoh memakai A2, tampak ortografis first-angle dan scale bar|A2 landscape 594 × 420 mm, skala utama 1:50. Tampilkan dimensi bersih, partisi, datum FFL, panah potongan, plenum serta akses troli. Pada kelompok tampak first-angle, letakkan tampak atas di bawah tampak depan dan tampak kiri di kanan. Denah bangunan mandiri memakai label orientasi.|
|ME/AR|Detail dapat dipecah menjadi beberapa sheet|A3 landscape, skala per view. Tunjukkan joint panel, penggantung, thermal break, dan outline ruang servis pada detail terkait.|
|RF-001|P&ID A3 NTS dengan tag, nomor line, arah aliran dan legenda|Pisahkan sirkuit A/B/C; tulis OD pada line refrigeran. Bedakan sinyal kontrol dan pipa fisik dengan jenis garis; hitung panjang hanya dari jalur fisik pada RF-002. Gunakan simbol instrumen ISA-5.1.|
|EL/AU|SLD A3 NTS dengan simbol IEC, feeder, proteksi, terminal dan tag beban|Gunakan IEC 60617 dan penyajian IEC 61082. Tarik rating dan kabel dari EL Rev01. Cantumkan referensi silang ke terminal, I/O dan wire schedule.|
|Register|Nomor, judul, format, jumlah sheet, skala, revisi dan sumber data|Tambahkan ID sheet S01/S02, status SIM-FROZEN untuk data, status review terpisah untuk gambar. Kolom sumber menunjuk file dan tabel Rev01 yang memasok dimensi atau rating.|

## Pemeriksaan cetak
Ukur scale bar pada ekspor SVG/PDF cetak 100%. Pada GA 1:50, panjang nyata 5.000 mm menghasilkan 100 mm di kertas. Periksa teks minimum 2,5 mm, keterbacaan monokrom, tag unik per objek, serta kecocokan tag dengan BIM, BOM dan schedule. Ekspor SVG dalam unit mm dengan viewBox sesuai ukuran lembar. Pertahankan aturan title block, dimensi, layer dan ketebalan garis Rev00. Ketentuan A2 untuk GA di atas memperbarui default A3 pada Rev00.

## Sumber acuan
[TIM-1000 Studio](https://tim-1000-bim-industrial-refrigeration-simulator.ai.studio/) dan paket contoh yang diserahkan pemilik proyek: TIM1000-GA-001-S1.svg, TIM1000-RF-001-S1.svg, TIM1000-EL-001-S1.svg serta drawing-register.csv. Format presentasi diadaptasi untuk ABF; data proses dan tag berasal dari paket ABF sendiri.
