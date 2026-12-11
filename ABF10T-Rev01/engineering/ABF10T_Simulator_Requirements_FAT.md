# ABF-10T • Empat simulator wajib dan virtual FAT
Status: persyaratan implementasi untuk Google AI Studio. Penerimaan dilakukan setelah uji runtime. Basis [Design Freeze](ABF10T_Rev01_Design_Freeze.md) dan [peta shop drawing/BIM](ABF10T_Shop_Drawing_BIM_Gap_Map.md). Disposisi ELQA-01 berlaku sesuai keputusan simulasi.

## Kontrak integrasi
Sediakan empat workspace: Refrigeran, Panel Electrical, PLC, dan All Running ABF. Gunakan satu jam simulasi, indeks tag, I/O map, netlist dan model plant bersama. Pada mode mandiri, input pengganti bertanda STIMULUS/SIM dicatat di log. Pada mode terintegrasi input berasal dari subsistem pemiliknya. Pause, step dan percepatan waktu memakai langkah solver yang sama. Reset mengembalikan initial condition dan menghapus injeksi untuk run berikutnya; riwayat run dapat diekspor sebelumnya.

Alur satu langkah: sampel sensor/feedback → scan PLC (input image, logic, output image) → panel mengevaluasi sumber, proteksi dan safety chain independen → actuator aktual → plant refrigerasi/termal → feedback langkah berikut. Trip hardwired dapat memutus daya aktuator tanpa menunggu scan PLC. Bedakan command, tegangan coil, posisi kontak, daya beban, feedback lapangan dan kualitas input. Simpan nilai, unit, timestamp, sumber dan status kualitas. Klik tag pada P&ID, wiring, watch table atau BIM harus membuka histori peralatan yang sama.

## Fungsi dan bukti per workspace
|Workspace|Yang harus dihitung|Yang harus bisa diuji dan dilihat|
|---|---|---|
|RF • Uji aliran refrigeran|Model port-ke-port R448A pada discharge, kondensor, receiver, liquid line, katup, evaporator dan suction. Pisahkan sirkuit A/B 50 kW per zona dan C 8 kW. Kapasitas berubah menurut staging, posisi katup, fan dan beban. Catat basis properti, asumsi, timestep serta batas model; untuk superheat/subcooling nyatakan referensi dew/bubble.|P&ID hidup dengan arah dan laju alir, P/T di titik ukur, status solenoid/EEV, staging dan tren. Periksa kontinuitas massa per sirkuit termasuk akumulasi receiver; catat residual energi terhadap toleransi numerik yang dinyatakan. Katup tertutup menghentikan suplai cabang setelah transien yang dimodelkan.|
|EL • Uji panel electrical|Evaluasi netlist multi-line dan kontrol IEC: sumber 400/230 VAC dan 24 VDC, proteksi, coil, NO/NC, kontaktor, relay, overload, terminal per core, beban, auxiliary feedback. Batas starter internal skid tercatat.|Highlight jalur bertegangan pada lembar IEC; ukur potensial antarterminal virtual, tampilkan cabang terbuka, arus/daya sesuai model. Satu terminal open harus dapat dilacak meski PLC masih memberi perintah.|
|PLC • Uji logika|Scan siklik untuk mode operasi, permissive, interlock, timer, alarm latch/reset, staging dan state machine defrost. Mapping setiap input ke sensor/terminal/modul/alamat serta setiap output ke coil/aktuator. Sumber data lokal EKE dan bus dibedakan.|Watch table, trace per scan, daftar first-out, timeline perubahan state dan injeksi DI/AI/feedback. Uji timeout, probe invalid, feedback mismatch dan power recovery. Bedakan alarm bila dua kegagalan berlainan menimbulkan gejala yang sama.|
|SYS • All Running ABF|Jalankan RF+EL+PLC bersama model udara, coil, pintu, fan, beban produk dan probe inti. Zona A/B dan anteroom C berjalan sesuai permintaan masing-masing. Muatan nominal 20 troli/10.000 kg, plus kasus campuran. Gunakan model suhu inti yang merespons perubahan beban dan debit udara.|Dashboard siklus standby, precheck, pull-down/freeze, batch complete/overrun, defrost dan recovery. Plot suhu inti per probe, suhu udara dan coil, tekanan, status peralatan, daya kW dan energi kWh. BIM boleh mewarnai objek dari state aktual. Tampilkan penyebab batch belum selesai.|

## Matriks FAT minimum
|ID|Stimulus|Kriteria penerimaan|
|---|---|---|
|RF-01|Start satu sirkuit, lalu ubah staging dan beban|Perubahan aliran dan pelepasan panas dapat ditelusuri ke state kompresor/katup; sirkuit lain mempertahankan inventori sendiri.|
|RF-02|Solenoid virtual macet tertutup saat diperintah buka|Command dan posisi berbeda; suplai evaporator turun, tren dan event menunjukkan cabang terdampak.|
|EL-01|Permintaan fan aktif, putus satu jalur kontrol virtual|PLC command tetap terlihat, coil/beban/feedback merespons titik putus. Dari alarm dapat ditelusuri nomor wire dan terminal.|
|EL-02|Trip safety chain saat PLC output aktif|Beban yang tercantum dalam cause-effect kehilangan enable melalui jalur hardwired. Alarm orang terjebak diuji terpisah terhadap matriksnya. Reset saat penyebab aktif ditolak.|
|PLC-01|Minta defrost dua zona bersamaan|Hanya satu zona masuk defrost. Uji terminasi coil +8 °C dan timeout 30 menit sebagai kasus terpisah; drip 5 menit. Fan menunggu suhu coil ≤−5 °C. High-limit independen tercatat.|
|PLC-02|Probe inti terputus dan feedback kontaktor terlambat|Kualitas probe invalid; tidak ada batch complete palsu. Timeout feedback dan first-out mengacu ke timer versi konfigurasi.|
|SYS-01|Siklus nominal dari kondisi awal +5 °C, target udara ABF −35 °C dan anteroom +5 °C|Laporan suhu inti seluruh probe valid; selesai hanya jika semuanya ≤−18 °C. Jam ke-12 mencatat hasil atau overrun. Integrasi daya terhadap waktu menghasilkan kWh.|
|SYS-02|Ulangi run dengan ikan lebih tebal atau satu fan gagal|Tren suhu inti dan waktu batch merespons kondisi baru. Event RF/EL/PLC tersinkron; jelaskan setiap perbedaan dari baseline.|
|SYS-03|Blackout dan pemulihan|Status sumber, coil, command, feedback, alarm dan urutan restart terekam. Restart mengikuti matriks pemulihan yang diberi versi; tidak menghidupkan seluruh tahap bersamaan.|
|SYS-04|Ulangi skenario dan percepat jam tampilan|Urutan event, keputusan lulus/gagal dan hasil akhir sama dalam toleransi solver yang dicatat.|

## Handoff dan penerimaan
Planner membekukan port map, I/O dan terminal map, cause-effect, kondisi awal, properti model dan toleransi sebelum klaim FAT lulus. Parameter yang belum memiliki data OEM diberi sumber SIM dan dapat diekspor. Implementasi pertama adalah satu loop vertikal zona A: perintah pendinginan → panel → supply refrigeran → suhu coil/produk → sensor → PLC, termasuk satu gangguan. Setelah rantai ini lulus, replikasi A/B/C dan uji siklus lengkap.

Setiap test run menghasilkan scenario ID, revisi konfigurasi, initial condition, langkah stimulus, expected/actual, timestamp simulasi, status PASS/FAIL/BELUM DIUJI, serta file tren CSV dan event log. Sertakan ringkasan empat simulator dalam Paket Akhir Review. Status simulasi tidak menyatakan commissioning fisik atau seleksi OEM final.
