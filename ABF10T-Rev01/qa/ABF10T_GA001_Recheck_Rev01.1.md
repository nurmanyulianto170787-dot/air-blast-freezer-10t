# ABF10T-GA-001-S01 • Review ulang Rev01.1
11 Desember 2026 • Uji interaktif pada [preview](https://ai.studio/apps/6df2bb00-3443-428f-912f-613e05b4cae5) • Tindak lanjut [review awal](ABF10T_GA001_Review_Rev01.1.md).

**Keputusan: revisi sebelum penerbitan GA berskala.** R04 gagal pada pemeriksaan internal SVG. R03 menemukan status lulus yang salah untuk RF-002. R01, R02 dan R05 memenuhi demonstrasi yang diminta dalam lingkup simulator.

|ID|Status|Bukti dan tindak lanjut|
|---|---|---|
|R01|Lulus skenario model yang diuji|Lintasan T01 dan T16 menuju luar DR-02 ditampilkan dengan unloading kolom timur → barat, pintu sliding terbuka dan clearance minimum 300 mm/sisi pada ambang. Lorong normal 2.860 mm dengan sisa putar 680 mm. Orientasi uji mengurangi lorong ke 1.360 mm, sisa putar −70 mm dan menghasilkan satu clash pada skenario uji.|
|R02|Lulus koreksi label|CHECK-07 menyatakan LOLOS GEOMETRI, datum FFL, embedment 90 mm dalam topping minimum 125 mm dan sisa nominal 35 mm. Untuk detail AR, referensikan 35 mm ke muka bawah topping; posisi vapor barrier mengikuti susunan lantai.|
|R03|Terbuka: CHECK-06B salah lulus|A-S2 sepanjang horizontal 8.500 mm turun 80 mm, dari +1,800 ke +1,720 m. Slope 0,941% atau 1:106,25, di bawah minimum 1%. Perlu beda elevasi minimal 85 mm. Uji sebelum perubahan harus gagal. Jika elevasi awal dipertahankan, akhir maksimal +1,715 m; sinkronkan awal A-S3, profil dan gambar. CHECK-06A untuk kuantitas 112 m dinilai terpisah.|
|R04|Gagal: bentang SVG|Uji internal melaporkan halaman 594 × 420 mm, viewBox sesuai, teks minimum 2,50 mm dan scale bar 100,00 mm. Bentang 14.400 mm terukur 291,10 mm, target 288,00 mm. Selisih +3,10 mm pada kertas, setara +155 mm pada model. Periksa titik ukur muka luar dan transformasi geometri. Hindari rescale keseluruhan lembar. Verifikasi juga file SVG/PDF aktual pada ukuran asli.|
|R05|Lulus dua skenario muatan|Nominal 400 tray × 25 kg = 10.000 kg; preset campuran 75/50 menghasilkan 380 tray × 25 kg = 9.500 kg. Kapasitas nominal ditampilkan terpisah. Ini verifikasi perilaku model muatan.|

Pengujian meliputi membaca laporan baseline, mengaktifkan campuran dan orientasi uji, reset Rev01.1, menjalankan uji skala dan membaca profil segmen. Tampilan dikembalikan ke GA. File PDF dan SVG hasil unduhan belum diukur secara independen. Penerimaan R04 membutuhkan bukti dari file terbit; penerimaan R03 membutuhkan regresi segmen tepat 1%, di bawah 1%, dan perubahan elevasi berurutan.
