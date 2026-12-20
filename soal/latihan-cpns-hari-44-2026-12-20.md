# Latihan CPNS Hari 44 — Minggu, 20 Desember 2026
**Fokus: Review Mingguan + SKB SQL & Indeks Basis Data · 25 soal BARU (review 20 + SKB 5) · 5 opsi (A–E) · Label: Tryout (Elo 1520) · Target: review ≥16/20, SKB ≥4/5 · PG skala sesi ≈82/125, aman ≈101/125 · Waktu soal: ~24 menit, total sesi ~2 jam termasuk pelajaran dan review kesalahan**

*Sesuai rotasi mingguan: Minggu = review mingguan + SKB ringan 1 topik Pranata Komputer (topik SKB #7: SQL & Indeks Basis Data; sebelumnya ITIL, subnetting, normalisasi, SPBE, OSI, keamanan informasi). Acuan: KepmenPANRB Nomor 674 Tahun 2026. Semua soal BARU, dicek duplikat terhadap seluruh arsip sesi dan simulasi. Soal berpola sama dengan SKD 2023–2024 (bukan soal resmi BKN — BKN tidak mempublikasikan soal). Dikerjakan di aplikasi web Duolingo CPNS dengan klik; file ini hanya arsip.*

## Pelajaran fundamental: review mingguan + SQL & indeks basis data

Pelajaran fundamental — review mingguan + dasar SQL & Indeks Basis Data: (1) REVIEW: TWK tentukan benturan sila/pilar dulu, kunci memadukan dua prinsip; integritas bedakan gratifikasi (pemberian terkait jabatan, wajib lapor) dari suap (kesepakatan memengaruhi keputusan) dan pemerasan (pejabat meminta); silogisme 'sebagian' adalah kuantor eksistensial (∃) tanpa implikasi sisa, ikuti saksi yang sama mengikuti rantai implikasi; induktif pilih generalisasi moderat yang menghormati kasus menyimpang; analitis jangkar pasangan berhadapan/ujung antrean dulu; deret dua operasi bergantian periksa giliran operasinya; analisis tabel rata-rata keseluruhan memakai total dibagi total penyebut, bukan rata-rata dari rata-rata; perbandingan 3-data samakan representasi sebelum mengurutkan; figural pindai baris → kolom → diagonal, selesaikan satu atribut sampai tuntas; TKP skor 5 menyelesaikan akar masalah secara sah prosedural (jalur inklusi resmi, forum koordinasi, aturan bergilir, tolak-edukasi-lapor), skor 4 benar arahnya tetapi gagal satu unsur prosedural. (2) SQL & INDEKS: indeks B-tree efektif pada kolom selektif dan kolom terdepan indeks komposit (leftmost prefix), tetapi membebani penulisan; non-repeatable read = baris sama berubah setelah commit lain, dirty read = membaca data belum commit, phantom = baris baru pada kueri rentang; LEFT JOIN mempertahankan baris kiri, COUNT(kolom) mengabaikan NULL sedangkan COUNT(*) menghitung baris; deadlock dicegah urutan penguncian yang konsisten; fungsi pada kolom terindeks (YEAR(tanggal)=…) mematikan indeks, ganti dengan rentang tanggal. (3) Buku kesalahan: 46 kartu FSRS jatuh tempo hari ini — kerjakan lewat tab Buku sebelum sesi ini. Pola lemah dasbor: TKP jejaring kerja (4×), TKP pelayanan publik (3×), analisis tabel (3×) — ketiganya diuji lagi di sesi ini (No. 18, 17, 10). Acuan: KepmenPANRB Nomor 674 Tahun 2026.

### Aturan main sesi ini
- Kerjakan di aplikasi (klik). Tandai soal ragu, lewati, kembali di akhir. Jangan kosongkan soal.
- Review kesalahan: 46 kartu FSRS jatuh tempo hari ini — kerjakan mode ulangan buku kesalahan sebelum/sesudah sesi ini.
- Ulangan soal salah Hari 41 yang jatuh hari ini BATAL — Hari 41 belum dikerjakan Sandi, jadi tidak ada soal salah untuk diulang.
- Soal yang salah di sesi ini masuk buku kesalahan (diulang 3 hari kemudian, Rabu 23 Des 2026).

## Soal — Bagian A: TWK (Soal 1–4)

**1.** [Empat Konsensus — Pancasila (benturan antarsila)] Pemerintah sebuah kota pesisir merencanakan instalasi desalinasi untuk mengatasi kekurangan air bersih yang dialami warga setiap musim kemarau. Titik pengambilan air laut yang layak secara teknis hanya berada di perairan tempat nelayan setempat biasa menangkap ikan, sedangkan pesisir kecamatan lain berbatu dan jauh dari jaringan pipa kota. Para nelayan khawatir buangan air garam pekat dari instalasi itu menurunkan hasil tangkapan mereka, sementara sumur-sumur warga kota telah berubah payau. Kebijakan pemerintah kota yang paling mencerminkan keseimbangan nilai-nilai Pancasila adalah …

A. Menunda pembangunan sampai seluruh nelayan menyatakan persetujuan tertulis melalui perwakilan kelompoknya
B. Memindahkan instalasi ke pesisir kecamatan lain dan membiayai pipa penyalur tambahan
C. Melanjutkan pembangunan dengan teknologi pengendali limbah, jaminan tangkapan, dan pemantauan nelayan berkala
D. Menghentikan rencana instalasi dan mengalihkan anggaran untuk memperdalam sumur warga antarkecamatan
E. Membangun instalasi sesuai rencana awal karena kebutuhan air dinilai lebih mendesak daripada keberatan nelayan

**Kunci: C** (1) Jawaban & alasan: C karena kebijakan itu memenuhi kebutuhan air bersih warga kota sekaligus melindungi mata pencaharian nelayan melalui pengendalian limbah, jaminan atas tangkapan, dan pemantauan yang melibatkan nelayan, sehingga kepentingan bersama dan hak kelompok terdampak sama-sama terpenuhi. Acuan: KepmenPANRB Nomor 674 Tahun 2026. (2) Langkah: kenali dua kepentingan yang berbenturan, yaitu kebutuhan publik atas air bersih dan hak nelayan atas penghidupan, lalu pilih opsi yang mengakomodasi keduanya, bukan yang mengorbankan salah satu. (3) Trik: pada soal benturan antarsila, kunci biasanya berupa jalan tengah operasional yang menyebut perlindungan konkret bagi pihak terdampak. (4) Jebakan: opsi A dan D tampak berpihak pada warga kecil, tetapi menghentikan kebutuhan publik; opsi B mengabaikan fakta teknis pada stem; opsi E mengorbankan nelayan demi kepentingan kota.

**Jebakan:** Opsi yang membatalkan proyek terasa paling berpihak pada nelayan, padahal kebutuhan air bersih warga kota juga merupakan kepentingan publik yang wajib dipenuhi.

**2.** [Integritas — analisis klasifikasi tindak pidana korupsi] Seorang pejabat pengadaan menerima transfer dana dari direktur perusahaan pemenang tender dua minggu setelah kontrak pekerjaan selesai dilaksanakan. Penyidik tidak menemukan bukti kesepakatan sebelum tender, pejabat itu tidak pernah meminta pemberian tersebut, dan direktur perusahaan menyatakan dana itu sebagai ucapan terima kasih atas kelancaran pekerjaan. Klasifikasi yang paling tepat atas penerimaan dana tersebut adalah …

A. Gratifikasi terkait jabatan yang wajib dilaporkan kepada Komisi Pemberantasan Korupsi
B. Suap karena pemberian diterima setelah perusahaan memperoleh kontrak pekerjaan pemerintah
C. Pemerasan karena pejabat memanfaatkan kedudukannya untuk memperoleh keuntungan dari perusahaan
D. Konflik kepentingan karena pejabat memiliki hubungan pribadi dengan direktur perusahaan
E. Hadiah kedinasan yang boleh dimiliki karena kontrak pekerjaan telah selesai dilaksanakan

**Kunci: A** (1) Jawaban & alasan: A karena pemberian dari pihak yang berkepentingan dan berhubungan dengan jabatan penyelenggara negara tergolong gratifikasi, sehingga wajib dilaporkan kepada Komisi Pemberantasan Korupsi untuk ditetapkan statusnya. Acuan: KepmenPANRB Nomor 674 Tahun 2026. (2) Langkah: periksa unsur pembedanya, yaitu ada tidaknya kesepakatan untuk memengaruhi keputusan, ada tidaknya permintaan atau paksaan dari pejabat, dan hubungan pemberian dengan jabatan. (3) Trik: ingat rumus pembeda, suap menuntut kesepakatan timbal balik, pemerasan menuntut paksaan, sedangkan gratifikasi cukup berupa pemberian yang terkait jabatan. (4) Jebakan: opsi B menggoda karena pemberi adalah pemenang tender, tetapi stem menegaskan kesepakatan awal tidak terbukti; opsi E keliru karena selesainya kontrak tidak menghapus kewajiban melapor.

**Jebakan:** Pemberian setelah kontrak selesai terasa seperti hadiah biasa, padahal keterkaitannya dengan jabatan membuat kewajiban melapor tetap berlaku.

**3.** [Bela Negara — warga sipil era digital dan ekonomi] Seorang wirausaha muda pemilik usaha makanan kemasan menghadapi gempuran produk impor berharga murah di platform perdagangan digital. Sejumlah konten promosi produk asing itu bahkan merendahkan mutu produk dalam negeri dan mengajak konsumen meninggalkan merek lokal. Ia ingin usahanya bertahan sekaligus memberi sumbangan nyata bagi ketahanan ekonomi bangsa. Tindakan yang paling mencerminkan bela negara oleh warga sipil dalam situasi tersebut adalah …

A. Membagikan ulang konten viral tentang produk asing agar masyarakat mengetahui kelemahannya
B. Menolak seluruh produk impor dan mengajak konsumen memboikot toko penjualnya
C. Mendaftarkan merek dagang usahanya dan menjaga kerahasiaan resep produksinya sendiri
D. Menggunakan bahasa Indonesia pada seluruh kemasan dan label harga produknya
E. Meningkatkan mutu produk, memasarkannya secara digital, dan membina usaha sekitar

**Kunci: E** (1) Jawaban & alasan: E karena bela negara oleh warga sipil di era digital dan ekonomi diwujudkan dengan memperkuat daya saing produk dalam negeri, memanfaatkan ruang digital untuk memasarkannya, dan menumbuhkan pelaku usaha di sekitarnya sehingga ketahanan ekonomi bangsa menguat. Acuan: KepmenPANRB Nomor 674 Tahun 2026. (2) Langkah: nilai setiap opsi dari dampaknya bagi ketahanan bangsa, bukan hanya bagi usaha pribadi, lalu pilih tindakan yang produktif dan berdampak luas. (3) Trik: bela negara nonmiliter selalu berbentuk kontribusi nyata sesuai profesi, bukan penolakan emosional terhadap pihak asing. (4) Jebakan: opsi B terasa patriotik, tetapi boikot membabi buta merugikan konsumen dan perdagangan yang sah; opsi A justru menyebarluaskan konten yang merendahkan produk lokal; opsi C dan D baik, tetapi dampaknya terbatas pada usaha sendiri.

**Jebakan:** Boikot produk impor terasa paling patriotik, padahal bela negara menuntut penguatan daya saing, bukan penolakan membabi buta.

**4.** [Bahasa Indonesia — gagasan utama teks kebangsaan/birokrasi] Bacalah teks berikut!

Sejumlah instansi pemerintah mulai menyatukan basis data kependudukan, perizinan, dan bantuan sosial yang sebelumnya tersimpan terpisah. Penyatuan itu memangkas permintaan fotokopi dokumen yang sama berulang kali. Namun, pimpinan instansi menilai perangkat lunak saja tidak cukup. Alur persetujuan yang berjenjang dan kebiasaan meminta berkas fisik tetap membuat layanan lambat. Karena itu, beberapa instansi mengubah pembagian tugas, melatih petugas membaca data, dan menetapkan batas waktu penyelesaian yang terbuka bagi publik. Hasilnya, waktu layanan menurun dan keluhan berkurang. Pengalaman tersebut menunjukkan pembaruan birokrasi menuntut keselarasan antara sistem informasi dan perilaku organisasi.

Gagasan utama teks tersebut adalah …

A. Digitalisasi layanan terutama bertujuan mengurangi jumlah pegawai pada instansi pemerintah daerah
B. Perbaikan layanan publik memerlukan data terpadu dan perubahan cara kerja birokrasi
C. Masyarakat lebih menyukai layanan daring dibandingkan layanan tatap muka di kantor
D. Setiap instansi wajib membangun aplikasi layanan tersendiri untuk warganya masing-masing
E. Keberhasilan reformasi birokrasi ditentukan oleh kecepatan pengadaan perangkat teknologi informasi

**Kunci: B** (1) Jawaban & alasan: B karena seluruh paragraf mengarah pada satu pokok, yaitu layanan membaik ketika penyatuan data diiringi perubahan pembagian tugas, pelatihan petugas, dan batas waktu yang terbuka. Acuan: KepmenPANRB Nomor 674 Tahun 2026. (2) Langkah: tandai kalimat yang merangkum isi teks, lalu uji setiap opsi apakah mencakup keseluruhan paragraf atau hanya sebagian isinya. (3) Trik: gagasan utama biasanya parafrase kalimat simpulan, bukan pengulangan kata yang sama persis dari teks. (4) Jebakan: opsi E hanya menangkap sisi teknologi yang justru dinyatakan tidak cukup oleh teks; opsi A, C, dan D memuat klaim yang tidak pernah disebutkan penulis.

**Jebakan:** Opsi tentang teknologi terasa menonjol karena teks dibuka dengan penyatuan basis data, padahal pokok teks adalah keselarasan data dan cara kerja.

## Soal — Bagian B: TIU (Soal 5–16)

**5.** [Penalaran verbal — silogisme rantai dengan kuantor sebagian] Perhatikan premis-premis berikut!

(1) Semua instruktur vokasi adalah pengajar bersertifikat kompetensi.
(2) Sebagian pengajar bersertifikat kompetensi adalah peserta program magang industri.
(3) Semua peserta program magang industri adalah anggota tim pengembangan kurikulum.
(4) Semua anggota tim pengembangan kurikulum adalah pemegang akses bengkel praktik.
(5) Sebagian pemegang akses bengkel praktik bukan pengajar senior.

Simpulan yang pasti benar berdasarkan premis-premis tersebut adalah …

A. Sebagian instruktur vokasi adalah anggota tim pengembangan kurikulum
B. Semua pengajar bersertifikat kompetensi adalah pemegang akses bengkel praktik
C. Sebagian pemegang akses bengkel praktik adalah pengajar senior
D. Sebagian pengajar bersertifikat adalah pemegang akses bengkel praktik
E. Sebagian instruktur vokasi bukan pengajar senior pada lembaganya

**Kunci: D** (1) Jawaban & alasan: D karena saksi keberadaan dari premis (2) pasti menembus seluruh rantai himpunan berikutnya sampai menjadi pemegang akses bengkel praktik. Acuan: KepmenPANRB Nomor 674 Tahun 2026. (2) Langkah: misalkan I = instruktur vokasi, P = pengajar bersertifikat kompetensi, M = peserta program magang industri, K = anggota tim pengembangan kurikulum, A = pemegang akses bengkel praktik, dan S = pengajar senior. Premis menjadi I ⊆ P, ∃x(Px ∧ Mx), M ⊆ K, K ⊆ A, dan ∃x(Ax ∧ ~Sx). Dari ∃x(Px ∧ Mx) dengan M ⊆ K ⊆ A diperoleh ∃x(Px ∧ Ax), yaitu opsi D. Pemeriksaan arah balik memakai kontraposisi, misalnya K ⊆ A setara dengan ~A ⇒ ~K dan M ⊆ K setara dengan ~K ⇒ ~M, pola Modus Tollens yang menegaskan rantai hanya berjalan satu arah. (3) Trik: ikuti saksi ∃ dari premis sebagian menembus rantai ⊆; himpunan di hulu premis sebagian tidak pernah ikut terbawa. (4) Jebakan: opsi A dan E menarik instruktur vokasi ke dalam simpulan padahal saksi sebagian pengajar belum tentu instruktur; opsi C memakai konvensi sisa yang keliru karena ∃x(Ax ∧ ~Sx) tidak mengimplikasikan ∃x(Ax ∧ Sx); opsi B mengubah sebagian menjadi semua.

**Jebakan:** Premis sebagian bukan pengajar senior menggoda untuk menyimpulkan sebagian lainnya pengajar senior, padahal kuantor eksistensial tidak memberi informasi tentang sisanya.

**6.** [Penalaran Induktif] Empat perpustakaan desa memperpanjang jam layanan selama tiga bulan dan menambah koleksi dalam jumlah serupa. Perpustakaan A mengubah jam tutup dari 17.00 menjadi 20.00, lalu kunjungan naik 18%. Perpustakaan B mengubah jam tutup dari 16.00 menjadi 19.00, lalu kunjungan naik 12%. Perpustakaan C mengubah jam tutup dari 17.00 menjadi 21.00, lalu kunjungan naik 22%. Perpustakaan D mengubah jam tutup dari 16.00 menjadi 19.00, tetapi kunjungan tetap; selama periode itu, jalan menuju D sedang diperbaiki. Simpulan yang paling tepat adalah …

A. Kenaikan kunjungan menyebabkan perpustakaan memperpanjang jam layanan pada malam hari.
B. Perpanjangan jam layanan cenderung menaikkan kunjungan, dipengaruhi kondisi akses pengunjung.
C. Kondisi jalan merupakan penentu utama kunjungan pada setiap perpustakaan desa tersebut.
D. Perpustakaan D membuktikan perpanjangan jam layanan berakibat kunjungan tetap pada pengunjung.
E. Penambahan koleksi merupakan penyebab kenaikan kunjungan pada tiga perpustakaan desa tersebut.

**Kunci: B** (1) Jawaban & alasan: B karena tiga kasus menunjukkan kenaikan kunjungan setelah jam layanan diperpanjang, sedangkan kasus D menunjukkan hasil dapat dipengaruhi faktor akses. Acuan: KepmenPANRB Nomor 674 Tahun 2026. (2) Langkah: bandingkan pola tiga kasus pertama, lalu perlakukan D sebagai kasus menyimpang yang memiliki penjelasan tambahan berupa perbaikan jalan. (3) Trik: generalisasi induktif yang sehat memakai kata moderat seperti cenderung dan berpotensi. (4) Jebakan: opsi lain membalik sebab-akibat, menggeneralisasi satu kasus menyimpang, atau menonjolkan satu variabel secara berlebihan.

**Jebakan:** Menggeneralisasi kasus menyimpang D dan membalik arah sebab-akibat.

**7.** [Penalaran Analitis] Enam orang, yaitu Nadia, Raka, Sinta, Tio, Umar, dan Vina, duduk mengelilingi meja bundar menghadap ke pusat meja. Nadia berhadapan dengan Raka. Sinta duduk tepat di sebelah Nadia menurut arah jarum jam. Umar berhadapan dengan Sinta. Tio bersebelahan dengan Raka. Vina tidak bersebelahan dengan Sinta. Orang yang duduk tepat di sebelah Raka menurut arah jarum jam adalah …

A. Nadia
B. Sinta
C. Tio
D. Vina
E. Umar

**Kunci: E** (1) Jawaban & alasan: E karena urutan searah jarum jam yang memenuhi seluruh syarat adalah Nadia, Sinta, Tio, Raka, Umar, lalu Vina. Acuan: KepmenPANRB Nomor 674 Tahun 2026. (2) Langkah: tempatkan Nadia, letakkan Raka berhadapan dengannya, Sinta tepat sesudah Nadia, Umar berhadapan dengan Sinta, lalu Tio menempati kursi tersisa yang bersebelahan dengan Raka dan Vina menempati kursi terakhir. (3) Trik: tetapkan satu orang sebagai titik acuan, lalu isi posisi berhadapan sebelum posisi bersebelahan. (4) Jebakan: arah jarum jam menentukan sisi kursi; menukar sisi Tio dan Umar melanggar syarat berhadapan Sinta–Umar.

**Jebakan:** Menukar sisi kiri dan kanan Raka saat membaca arah jarum jam.

**8.** [Penalaran Analitis] Enam ketua kelompok, yaitu Andi, Bima, Citra, Dewi, Eko, dan Fajar, presentasi secara berurutan. Citra presentasi ketiga. Andi presentasi sebelum Bima, dan Bima presentasi sebelum Dewi. Fajar presentasi tepat sebelum Eko. Dewi presentasi tepat setelah Citra. Ketua kelompok yang presentasi kelima adalah …

A. Fajar
B. Eko
C. Bima
D. Dewi
E. Andi

**Kunci: A** (1) Jawaban & alasan: A karena urutan lengkapnya adalah Andi, Bima, Citra, Dewi, Fajar, lalu Eko. Acuan: KepmenPANRB Nomor 674 Tahun 2026. (2) Langkah: Citra menempati urutan ketiga dan Dewi keempat; pasangan Fajar–Eko yang berurutan menempati urutan kelima–keenam karena Andi dan Bima harus mendahului Dewi pada dua urutan pertama. (3) Trik: kunci posisi tetap terlebih dahulu, kemudian tempatkan pasangan berurutan sebagai satu blok. (4) Jebakan: menempatkan blok Fajar–Eko pada urutan pertama–kedua membuat Andi dan Bima tidak lagi dapat mendahului Dewi.

**Jebakan:** Memindahkan blok Fajar–Eko ke awal urutan dan melanggar urutan Andi–Bima–Dewi.

**9.** [Deret Bilangan] Bilangan berikutnya dari deret 6, 15, 41, 85, 251, 505, … adalah …

A. 1.013
B. 1.505
C. 1.519
D. 1.511
E. 1.523

**Kunci: D** (1) Jawaban & alasan: D karena polanya bergantian ×2 + 3 dan ×3 − 4, sehingga setelah 505 berlaku 505 × 3 − 4 = 1.511. Acuan: KepmenPANRB Nomor 674 Tahun 2026. (2) Langkah: 6 × 2 + 3 = 15; 15 × 3 − 4 = 41; 41 × 2 + 3 = 85; 85 × 3 − 4 = 251; 251 × 2 + 3 = 505; berikutnya 505 × 3 − 4 = 1.511. (3) Trik: periksa operasi pada posisi ganjil dan genap secara bergantian, bukan mencari satu operasi tetap. (4) Jebakan: memakai ×2 + 3 sekali lagi menghasilkan 1.013, padahal giliran berikutnya adalah ×3 − 4.

**Jebakan:** Mengulang operasi ×2 + 3 pada giliran yang seharusnya ×3 − 4.

**10.** [Analisis Tabel] Perhatikan tabel hasil produksi berikut.

Shift | Jumlah pekerja | Rata-rata unit per pekerja
Pagi | 24 | 85
Siang | 16 | 70
Malam | 10 | 55

Rata-rata unit yang dihasilkan setiap pekerja dari ketiga shift tersebut adalah …

A. 70,0 unit
B. 72,4 unit
C. 74,2 unit
D. 76,0 unit
E. 78,6 unit

**Kunci: C** (1) Jawaban & alasan: C karena total produksi adalah 24 × 85 + 16 × 70 + 10 × 55 = 3.710 unit dan total pekerja 50 orang, sehingga rata-ratanya 3.710 ÷ 50 = 74,2 unit. Acuan: KepmenPANRB Nomor 674 Tahun 2026. (2) Langkah: kalikan rata-rata tiap shift dengan jumlah pekerjanya, jumlahkan hasilnya, lalu bagi dengan total seluruh pekerja. (3) Trik: rata-rata gabungan adalah rata-rata berbobot; bobotnya jumlah pekerja tiap shift. (4) Jebakan: menjumlahkan 85 + 70 + 55 lalu membaginya dengan 3 menghasilkan 70,0, tetapi cara itu mengabaikan perbedaan jumlah pekerja.

**Jebakan:** Membagi jumlah rata-rata ketiga shift dengan 3, bukan memakai total pekerja sebagai penyebut.

**11.** [TIU — Perbandingan kuantitatif tiga data] Diketahui P, Q, dan R adalah bilangan real positif dengan P = 87,5% dari 41,6; Q = 4 3/5 × 8; dan R = √1.296 + 1/5. Hubungan yang benar antara P, Q, dan R adalah…

A. P < Q < R
B. R < Q < P
C. Q < P < R
D. R < P < Q
E. P < R < Q

**Kunci: D** (1) Jawaban & alasan: D karena nilai ketiganya berdekatan, yaitu R = 36,2, P = 36,4, dan Q = 36,8, sehingga urutannya R < P < Q. Acuan: KepmenPANRB Nomor 674 Tahun 2026. (2) Langkah: 1) P = 87,5% × 41,6 = 7/8 × 41,6 = 36,4. 2) Q = 4 3/5 × 8 = 23/5 × 8 = 184/5 = 36,8. 3) R = √1.296 + 1/5 = 36 + 0,2 = 36,2. 4) Bandingkan ketiganya: 36,2 < 36,4 < 36,8, jadi R < P < Q. (3) Trik: ubah persen istimewa 87,5% menjadi 7/8 dan samakan semua representasi ke desimal sebelum mengurutkan. (4) Jebakan: 87,5% terasa hampir utuh sehingga P dikira terbesar, padahal 7/8 dari 41,6 masih di bawah Q; selain itu √1.296 mudah keliru dibaca 34 atau 38.

**Jebakan:** Persen 87,5% terasa hampir utuh sehingga P dikira paling besar; nilai sebenarnya P = 36,4, masih di bawah Q = 36,8 dan di atas R = 36,2.

**12.** [TIU — Soal cerita multi-langkah] Pekerja A dapat menyelesaikan satu pekerjaan dalam 10 hari, pekerja B dalam 15 hari, dan pekerja C dalam 6 hari, masing-masing bekerja sendiri dengan laju tetap. A dan B bekerja bersama selama 3 hari, kemudian A berhenti dan B melanjutkan sendiri selama 2 hari. Setelah itu C bergabung membantu B sampai pekerjaan selesai. Asumsikan laju tiap pekerja tetap, pekerjaan dapat dibagi merata, dan laju gabungan adalah jumlah laju masing-masing. Lama C membantu B sampai pekerjaan selesai adalah…

A. 1 1/7 hari
B. 1 2/7 hari
C. 1 4/7 hari
D. 1 5/7 hari
E. 1 6/7 hari

**Kunci: C** (1) Jawaban & alasan: C karena sebelum C bergabung pekerjaan yang selesai adalah 19/30 bagian, sisa 11/30 bagian dikerjakan B dan C dengan laju gabungan 7/30 bagian per hari, sehingga waktunya 11/7 = 1 4/7 hari. Acuan: KepmenPANRB Nomor 674 Tahun 2026. (2) Langkah: 1) Laju A = 1/10, B = 1/15, dan C = 1/6 bagian per hari. 2) Tiga hari A dan B menyelesaikan 3 × (1/10 + 1/15) = 3 × 1/6 = 1/2 bagian. 3) Dua hari B sendiri menambah 2 × 1/15 = 2/15 bagian, jadi total selesai 1/2 + 2/15 = 19/30 bagian dan sisanya 11/30 bagian. 4) Laju B dan C = 1/15 + 1/6 = 7/30 bagian per hari, sehingga waktu tahap akhir = (11/30) ÷ (7/30) = 11/7 = 1 4/7 hari. (3) Trik: pisahkan tiap tahap, catat bagian pekerjaan yang selesai pada tahap itu, lalu bagi sisa pekerjaan dengan laju gabungan tahap akhir. (4) Jebakan: merata-ratakan waktu penyelesaian atau melupakan tahap B bekerja sendiri dua hari membuat sisa pekerjaan terlihat lebih besar daripada 11/30 bagian.

**Jebakan:** Tahap B bekerja sendiri selama dua hari mudah terlewat; tahap itu menambah 2/15 bagian sehingga sisa pekerjaan sebelum C bergabung adalah 11/30 bagian.

**13.** [TIU — Figural — matriks 3×3] Perhatikan matriks 3×3 berikut. Tiap kotak berisi satu panah dan satu bangun. Isi yang tepat untuk kotak bertanda ? adalah…

*↑▲ | →▨ | ↓◇*
*→□ | ↓◆ | ←◭*
*↓◈ | ←△ | ?*

A. →■
B. ↑■
C. ↑◆
D. ↑▨
E. ↓■

**Kunci: B** (1) Jawaban & alasan: B karena tiga aturan bertemu pada panah menghadap atas dan persegi penuh. Acuan: KepmenPANRB Nomor 674 Tahun 2026. (2) Langkah: 1) Arah panah pada tiap baris berputar 90° searah jarum jam dari kiri ke kanan; baris ketiga berjalan ↓ lalu ←, jadi kotak terakhir ↑. 2) Bentuk pada tiap baris dan kolom memuat segitiga, persegi, dan belah ketupat tepat sekali; baris ketiga sudah berisi belah ketupat dan segitiga, jadi bentuk terakhir persegi. 3) Isi bangun pada tiap baris dan kolom memuat penuh, abu-abu, dan kosong tepat sekali; baris ketiga sudah berisi abu-abu dan kosong, jadi isi terakhir penuh. (3) Trik: pisahkan atributnya dan periksa satu aturan pada satu waktu: arah panah, bentuk, lalu isi. (4) Jebakan: mengikuti arah panah kolom terakhir saja mengarah ke ↓, padahal aturan panah berjalan sepanjang baris dan berlanjut dari ← menjadi ↑.

**Jebakan:** Arah panah pada kolom terakhir menggoda untuk melanjutkan ↓, padahal putaran 90° berjalan sepanjang baris ketiga dari ↓ ke ← lalu ke ↑.

**14.** [TIU — Figural — matriks 3×3] Perhatikan matriks 3×3 berikut. Tiap kotak berisi bangun kecil dan sejumlah titik. Isi yang tepat untuk kotak bertanda ? adalah…

*▲■•• | ■●••••• | ▲●•••*
*▲●•••• | ▲■• | ■●•••*
*■●•••••• | ▲■●•• | ?*

A. ▲■••••
B. ▲•••
C. ▲●••••
D. ▲•••••
E. ▲••••

**Kunci: E** (1) Jawaban & alasan: E karena pada baris ketiga bangun yang tersisa sesudah penghapusan bangun yang muncul pada dua kotak pertama adalah segitiga, dan titiknya adalah selisih mutlak titik dua kotak pertama. Acuan: KepmenPANRB Nomor 674 Tahun 2026. (2) Langkah: 1) Pada tiap baris, kotak ketiga memuat bangun yang muncul tepat pada satu dari dua kotak pertama, sedangkan bangun yang muncul pada keduanya hilang; baris pertama {segitiga, persegi} dan {persegi, lingkaran} menghasilkan {segitiga, lingkaran}, dan baris kedua memeriksa aturan yang sama. 2) Baris ketiga {persegi, lingkaran} dan {segitiga, persegi, lingkaran} menyisakan {segitiga} saja. 3) Titik kotak ketiga adalah selisih mutlak titik dua kotak pertama: |2 − 5| = 3 dan |4 − 1| = 3, jadi baris ketiga |6 − 2| = 4 titik. (3) Trik: coret bangun yang berpasangan pada dua kotak pertama, lalu hitung titiknya sebagai selisih, bukan jumlah. (4) Jebakan: menggabungkan semua bangun dua kotak pertama menghasilkan tiga bangun, padahal bangun yang muncul dua kali justru hilang; menjumlahkan titik juga keliru karena polanya selisih mutlak.

**Jebakan:** Menggabungkan bangun dua kotak pertama terasa alami, padahal bangun yang muncul pada keduanya hilang dan hanya bangun yang muncul sekali yang tersisa.

**15.** [TIU — Figural — serial gambar] Perhatikan deret gambar berikut. Gambar yang tepat untuk melanjutkan deret pada kotak bertanda ? adalah…

*⌊●••••• | ⌐◐•••• | ⌋○•••••• | ⌈●••• | ?*

A. ⌊◐•••••••
B. ⌈◐•••••••
C. ⌊○•••••••
D. ⌊◐••••••
E. ⌊●•••••••

**Kunci: A** (1) Jawaban & alasan: A karena tiga pola berlanjut bersama: huruf L kembali ke posisi awal sesudah empat putaran, isi lingkaran masuk ke abu-abu, dan titik bertambah empat. Acuan: KepmenPANRB Nomor 674 Tahun 2026. (2) Langkah: 1) Huruf L berputar 90° searah jarum jam tiap langkah, jadi sesudah posisi keempat ia kembali ke posisi pertama. 2) Isi lingkaran berputar penuh, abu-abu, kosong, lalu penuh lagi, jadi langkah berikutnya abu-abu. 3) Titik berubah −1, +2, −3, jadi perubahan berikutnya +4 dan titiknya 3 + 4 = 7. (3) Trik: baca deret per atribut dan tulis perubahan titiknya sebagai barisan bertanda sebelum menebak gambar akhir. (4) Jebakan: titik terlihat naik turun sehingga mudah ditebak kembali ke lima, padahal besar perubahannya bertambah satu tiap langkah dengan tanda bergantian.

**Jebakan:** Titik yang naik turun menggoda untuk ditebak kembali ke lima, padahal perubahannya −1, +2, −3, lalu +4 sehingga menjadi tujuh.

**16.** [Figural — analogi gambar] Perhatikan analogi gambar berikut. Gambar yang tepat untuk mengisi kotak bertanda ? adalah…

*▲• : ⬟•• = ▨•• : ?*

A. ⬟••••
B. ⬢••••
C. ⬡•••
D. ⬡•••••
E. ⬡••••

**Kunci: E** (1) Jawaban & alasan: E karena tiga aturan bekerja bersama: jumlah sisi bangun bertambah dua, isi bergerak satu tingkat lebih terang, dan titik berlipat dua — ketiganya bertemu pada segienam kosong bertitik empat. Acuan: KepmenPANRB Nomor 674 Tahun 2026. (2) Langkah: 1) Sisi: segitiga menjadi segilima, jadi persegi menjadi segienam. 2) Isi: penuh menjadi abu-abu, jadi abu-abu menjadi kosong. 3) Titik: satu menjadi dua, jadi dua menjadi empat. (3) Trik: pisahkan tiga lapis atribut dan uji satu per satu; coret opsi yang gagal pada satu lapis saja. (4) Jebakan: opsi segilima menggoda karena isinya sudah kosong, tetapi sisinya kurang satu; opsi segienam abu-abu menggoda karena sisi dan titiknya tepat, tetapi isinya belum bergerak.

**Jebakan:** Opsi segienam abu-abu menggoda karena jumlah sisi dan titiknya sudah tepat, tetapi aturan isi menuntut satu tingkat lebih terang dari gambar ketiga.

## Soal — Bagian C: TKP (Soal 17–20)

**17.** [TKP — Pelayanan Publik] Anda bertugas di meja informasi layanan perizinan dan jam layanan berakhir dua jam lagi. Seorang warga tunarungu datang menanyakan langkah perpanjangan izin usaha yang tenggat pengajuannya besok, sementara juru bahasa isyarat terjadwal baru bertugas Kamis. Prosedur layanan inklusi menyediakan pendampingan bahasa isyarat jarak jauh melalui koordinator inklusi pada jam layanan. Rekan Anda menyarankan warga itu menuliskan pertanyaannya di kertas saja agar antrean informasi tetap bergerak. Langkah Anda yang paling tepat adalah…

A. Menghubungi koordinator inklusi untuk pendampingan bahasa isyarat jarak jauh lalu mendampingi warga memahami langkah perpanjangan izinnya hari ini. (skor 5)
B. Berkomunikasi tertulis dua arah melalui tablet layanan dan memastikan warga memahami langkah perpanjangan izin usaha beserta tenggat pengajuannya besok. (skor 4)
C. Menuliskan ringkasan langkah perpanjangan izin di kertas lalu menyerahkannya kepada warga agar dipelajari di rumah bersama keluarganya malam ini. (skor 3)
D. Meminta warga datang kembali Kamis saat juru bahasa isyarat bertugas agar penjelasan perpanjangan izin tersampaikan lebih jelas dan lengkap. (skor 2)
E. Menyarankan warga meminta bantuan keluarga di rumah untuk membaca brosur perpanjangan izin lalu kembali bila masih ada pertanyaan lanjutan. (skor 1)

**Kunci: A** (1) Jawaban & alasan: A skor 5 karena warga tunarungu dilayani hari ini lewat pendampingan bahasa isyarat jarak jauh yang dikoordinasikan unit layanan inklusi, sehingga kebutuhan komunikasinya terpenuhi melalui kanal resmi yang memang disediakan untuk itu. Pembeda prosedural dari B: B berkomunikasi tertulis lewat tablet atas inisiatif sendiri, sedangkan A mengaktifkan pendampingan resmi koordinator inklusi sehingga penjelasan tersampaikan dalam bahasa warga itu sendiri. Acuan: KepmenPANRB Nomor 674 Tahun 2026. (2) Langkah: hubungi koordinator inklusi, sambungkan pendampingan jarak jauh, dampingi warga memahami langkah perpanjangan izinnya. Skor tiap opsi: 5=A, 4=B, 3=C, 2=D, 1=E. (3) Trik: kebutuhan aksesibilitas diselesaikan lewat kanal pendampingan resmi yang tersedia hari ini, bukan ditunda ke jadwal petugas berikutnya. (4) Jebakan: D terasa rapi karena menunggu juru bahasa isyarat terjadwal, padahal tenggat izin warga itu besok sehingga penundaan merugikannya.

**Jebakan:** Opsi D menggoda karena menunggu juru bahasa isyarat terjadwal terasa paling jelas, padahal tenggat pengajuan izin warga itu besok sehingga penundaan justru merugikannya.

**18.** [TKP — Jejaring Kerja] Anda menyusun laporan capaian program untuk pimpinan yang harus diserahkan Jumat ini. Data terbaru dari dinas mitra belum juga tiba, padahal permintaan resmi sudah Anda kirim awal pekan lalu. Aturan berbagi data antarinstansi menyediakan forum koordinasi resmi untuk menyelesaikan hambatan pertukaran data semacam ini. Atasan Anda menyarankan memakai data periode sebelumnya saja agar laporan tetap selesai tepat waktu. Langkah Anda yang paling tepat adalah…

A. Mengirim surat permintaan data resmi kepada dinas mitra dan menindaklanjuti lewat telepon agar data terbaru tiba sebelum tenggat laporan Jumat. (skor 4)
B. Memakai data periode sebelumnya untuk laporan Jumat dan memberi catatan kaki mengenai keterbatasan pembaruan data dari dinas mitra terkait. (skor 3)
C. Menunggu balasan dinas mitra sambil menyusun bagian laporan lain dan berharap data terbaru masuk sebelum laporan diserahkan kepada pimpinan Jumat. (skor 1)
D. Menghubungi penanggung jawab data dinas mitra melalui forum koordinasi resmi dan menyepakati jadwal berbagi data berkala untuk laporan berikutnya. (skor 5)
E. Meminta rekan yang mengenal pegawai dinas mitra secara pribadi agar data dikirim lewat pesan pribadi demi mengejar tenggat laporan Jumat. (skor 2)

**Kunci: D** (1) Jawaban & alasan: D skor 5 karena kebutuhan data diselesaikan lewat forum koordinasi resmi antarinstansi sekaligus diubah menjadi kesepakatan jadwal berbagi data berkala, sehingga laporan berikutnya memiliki jalur pasokan yang pasti. Pembeda sistemik dari A: A mengejar data kali ini lewat surat resmi dan telepon, sedangkan D membangun kesepakatan berkala yang mencegah keterlambatan yang sama terulang. Acuan: KepmenPANRB Nomor 674 Tahun 2026. (2) Langkah: hubungi penanggung jawab data dinas mitra lewat forum koordinasi, sepakati jadwal berbagi data berkala, pakai kesepakatan itu untuk laporan berikutnya. Skor tiap opsi: 5=D, 4=A, 3=B, 2=E, 1=C. (3) Trik: jejaring kerja dinilai dari jalur resmi yang dibangun untuk seterusnya, bukan kecepatan sesaat lewat jalur pribadi. (4) Jebakan: E terasa cepat karena memakai kenalan pribadi, padahal data yang berpindah lewat pesan pribadi luput dari jejak resmi antarinstansi.

**Jebakan:** Opsi E menggoda karena jalur kenalan pribadi terasa paling cepat mengejar tenggat, padahal data yang berpindah lewat pesan pribadi luput dari jejak resmi antarinstansi.

**19.** [TKP — Sosial Budaya] Anda menjadi panitia festival budaya kelurahan dan susunan acara harus dikunci besok pagi. Kelompok seni dari komunitas budaya setempat yang jumlahnya kecil mendapat giliran tampil tahun ini sesuai aturan bergilir antarkelompok. Beberapa panitia mengusulkan giliran itu diganti kelompok mayoritas saja agar acara terasa lebih aman dan meriah. Perwakilan kelompok seni itu sudah menyiapkan latihan sejak sebulan lalu dan menanyakan kepastian jadwal tampilnya kepada Anda. Langkah Anda yang paling tepat adalah…

A. Mengusulkan kelompok seni itu tetap tampil pada festival ini dan mengatur durasi penampilannya agar seluruh kelompok kebagian panggung bergantian. (skor 4)
B. Mengikuti usulan panitia menampilkan kelompok mayoritas saja tahun ini dan menyimpan giliran kelompok seni itu untuk festival budaya berikutnya nanti. (skor 1)
C. Mempertahankan giliran tampil kelompok seni itu sesuai aturan bergilir dan memasukkannya ke susunan acara resmi festival budaya kelurahan tahun ini. (skor 5)
D. Mengajak perwakilan kelompok seni itu berdiskusi sore ini untuk mencari format penampilan yang diterima panitia dan kelompok budaya lainnya. (skor 3)
E. Mengalihkan kelompok seni itu ke panggung pendamping di area bazar agar susunan acara utama tetap berjalan sesuai rencana awal panitia festival. (skor 2)

**Kunci: C** (1) Jawaban & alasan: C skor 5 karena giliran tampil kelompok seni itu dipertahankan sesuai aturan bergilir dan dimasukkan ke susunan acara resmi, sehingga hak tampilnya mengikat dan bisa dirujuk semua kelompok. Pembeda prosedural dari A: A mengusulkan kelompok itu tetap tampil lewat pengaturan durasi, sedangkan C menegakkan aturan giliran yang berlaku dan menuangkannya ke dokumen acara resmi. Acuan: KepmenPANRB Nomor 674 Tahun 2026. (2) Langkah: pertahankan giliran sesuai aturan bergilir, masukkan ke susunan acara resmi, sampaikan susunan itu kepada seluruh kelompok. Skor tiap opsi: 5=C, 4=A, 3=D, 2=E, 1=B. (3) Trik: keberagaman budaya dijaga dengan menegakkan aturan giliran yang sudah disepakati, bukan menggeser kelompok kecil demi kenyamanan panitia. (4) Jebakan: E terasa memberi jalan tengah lewat panggung pendamping, padahal pengalihan itu tetap menyingkirkan kelompok tersebut dari panggung utama festival.

**Jebakan:** Opsi E menggoda karena panggung pendamping terasa memberi jalan tengah, padahal pengalihan itu tetap menyingkirkan kelompok tersebut dari panggung utama yang menjadi hak gilirannya.

**20.** [TKP — Anti Radikalisme] Anda bertugas di layanan percetakan dokumen kantor yang melayani kebutuhan administrasi warga. Seorang warga meminta Anda mencetak selebaran berisi ajakan mengganti Pancasila sebagai dasar negara untuk dibagikan pada acara besok. Aturan layanan kantor mewajibkan materi yang dicetak selaras dengan koridor hukum dan nilai Pancasila. Rekan Anda menyarankan warga itu diarahkan saja ke percetakan swasta agar urusan kantor tetap cepat selesai. Langkah Anda yang paling tepat adalah…

A. Menjelaskan alasan hukum penolakan cetak kepada warga secara santun dan menyarankan materi kegiatan yang selaras dengan nilai Pancasila untuk dicetak. (skor 4)
B. Menolak mencetak selebaran itu di kantor lalu menjelaskan koridor hukumnya kepada warga dan melaporkan permintaan itu kepada atasan. (skor 5)
C. Mengarahkan warga mencetak selebaran itu di percetakan swasta dekat kantor agar tenggat acaranya besok tetap terpenuhi sesuai rencana awal mereka. (skor 2)
D. Mencetak selebaran itu sesuai permintaan warga karena layanan percetakan kantor melayani semua pemohon selama jam operasional masih berlangsung hari ini. (skor 1)
E. Menyimpan contoh selebaran itu untuk dibahas bersama rekan satu unit sebelum menentukan sikap layanan kantor terhadap permintaan cetak berikutnya nanti. (skor 3)

**Kunci: B** (1) Jawaban & alasan: B skor 5 karena permintaan mencetak selebaran anti-Pancasila ditolak di tempat layanan, warga dijelaskan koridor hukumnya, dan permintaan itu dilaporkan kepada atasan untuk ditindaklanjuti sesuai kewenangan. Pembeda prosedural dari A: A menolak dan menjelaskan alasan hukumnya kepada warga, sedangkan B menambahkan pelaporan kepada atasan sehingga penyebaran materi itu bisa ditangani pihak berwenang. Acuan: KepmenPANRB Nomor 674 Tahun 2026. (2) Langkah: tolak pencetakan di kantor, jelaskan koridor hukum kepada warga, laporkan permintaan itu kepada atasan. Skor tiap opsi: 5=B, 4=A, 3=E, 2=C, 1=D. (3) Trik: konten anti-konstitusi ditolak di tempat, dijelaskan koridor hukumnya, lalu dilaporkan — mengarahkan ke percetakan lain tetap fasilitasi. (4) Jebakan: C terasa sopan karena membantu warga mengejar tenggat acaranya, padahal mengarahkan ke percetakan swasta ikut memfasilitasi penyebaran materi anti-Pancasila itu.

**Jebakan:** Opsi C menggoda karena mengarahkan ke percetakan swasta terasa sopan dan membantu tenggat warga, padahal langkah itu tetap memfasilitasi penyebaran materi anti-Pancasila.

## Soal — Bagian D: SKB SQL & Indeks Basis Data (Soal 21–25)

**21.** [SKB — SQL & Indeks Basis Data (Indeks B-tree, selektivitas, dan indeks komposit)] Tabel pesanan berisi dua juta baris. Kolom status hanya memiliki tiga nilai yang tersebar merata, sedangkan indeks komposit dibuat pada (pelanggan_id, tanggal_pesan). Pernyataan yang benar mengenai pemanfaatan indeks tersebut adalah…

A. Indeks komposit tersebut efektif untuk filter pelanggan_id saja karena kolom terdepan menjadi awalan pencarian B-tree.
B. Indeks pada status selalu mempercepat filter status karena B-tree langsung membaca baris yang cocok pada tabel utama.
C. Indeks komposit tersebut efektif untuk filter tanggal_pesan saja karena kedua kolom tersimpan berurutan dalam B-tree.
D. Penambahan indeks mempercepat INSERT karena setiap penulisan cukup memperbarui satu struktur B-tree tambahan secara berurutan.
E. Indeks B-tree paling efektif pada kolom boolean karena dua nilai membuat pohon pencarian menjadi sangat dangkal.

**Kunci: A** (1) Jawaban & alasan: A karena indeks komposit B-tree terurut pertama menurut pelanggan_id, sehingga filter pada kolom terdepan dapat memakai awalan kiri (leftmost prefix) untuk pencarian. Acuan: KepmenPANRB Nomor 674 Tahun 2026. (2) Langkah: periksa urutan kolom indeks, lalu cocokkan kolom filter dengan awalan kiri; nilai status yang hanya tiga macam memiliki selektivitas rendah sehingga pemindaian tabel sering lebih murah daripada lompatan acak melalui indeks. (3) Trik: indeks komposit dibaca dari kolom paling kiri, dan indeks membantu pembacaan selektif tetapi menambah biaya INSERT, UPDATE, dan DELETE. (4) Jebakan: menganggap setiap kolom dalam indeks komposit dapat dipakai sendiri-sendiri dan menganggap kolom bernilai sedikit justru paling selektif.

**Jebakan:** Filter tanggal_pesan saja tidak dapat memakai awalan kiri indeks (pelanggan_id, tanggal_pesan), sedangkan status tiga nilai memiliki selektivitas rendah.

**22.** [SKB — SQL & Indeks Basis Data (Transaksi ACID dan level isolasi)] Transaksi T1 membaca saldo sebuah rekening, kemudian transaksi T2 mengubah saldo itu dan melakukan commit. Ketika T1 membaca baris yang sama lagi, nilai yang diperoleh sudah berubah. Fenomena dan level isolasi yang berkaitan dengan kejadian tersebut adalah…

A. Fenomena phantom read terjadi ketika transaksi membaca baris yang diubah transaksi lain yang belum melakukan commit.
B. Fenomena non-repeatable read terjadi ketika pembacaan ulang baris sama menghasilkan nilai berbeda setelah commit lain.
C. Fenomena dirty read terjadi ketika kueri rentang kedua menemukan baris baru yang disisipkan transaksi lain setelah commit.
D. Level Read Committed mencegah non-repeatable read karena baris yang dibaca dikunci sampai transaksi pembaca selesai.
E. Level Serializable mengizinkan phantom read karena transaksi berjalan seolah berurutan dan rentang predikat tetap terbuka.

**Kunci: B** (1) Jawaban & alasan: B karena baris yang sama dibaca dua kali dalam satu transaksi dan nilainya berubah akibat commit transaksi lain, sesuai definisi non-repeatable read. Acuan: KepmenPANRB Nomor 674 Tahun 2026. (2) Langkah: bedakan dirty read sebagai membaca data belum commit, non-repeatable read sebagai nilai baris sama berubah, dan phantom read sebagai baris baru muncul pada kueri predikat yang sama; Read Committed mencegah dirty read tetapi masih mengizinkan dua fenomena terakhir, sedangkan Serializable mencegah ketiganya. (3) Trik: kata kuncinya adalah objek yang berubah, yaitu nilai baris lama untuk non-repeatable read dan himpunan baris untuk phantom read. (4) Jebakan: menukar dirty read dengan phantom read serta mengira Read Committed memberi snapshot yang tetap selama transaksi.

**Jebakan:** Read Committed hanya menjamin data yang dibaca sudah commit, bukan menjamin nilai yang sama pada pembacaan ulang.

**23.** [SKB — SQL & Indeks Basis Data (LEFT JOIN dan COUNT terhadap NULL)] Tabel pelanggan berisi (1, Ani), (2, Budi), dan (3, Citra). Tabel pesanan berisi (101, pelanggan_id 1), (102, pelanggan_id 1), dan (103, pelanggan_id 2). Kueri SELECT p.nama, COUNT(o.id) AS jumlah FROM pelanggan p LEFT JOIN pesanan o ON o.pelanggan_id = p.id GROUP BY p.nama dijalankan. Hasil yang benar adalah…

A. Citra memperoleh jumlah 1 dan hasil kueri memuat tiga baris kelompok pelanggan.
B. Citra memperoleh jumlah 0 dan hasil kueri memuat dua baris kelompok pelanggan.
C. Citra memperoleh jumlah 0 dan hasil kueri memuat tiga baris kelompok pelanggan.
D. Citra memperoleh jumlah 1 dan hasil kueri memuat empat baris kelompok pelanggan.
E. Citra memperoleh jumlah NULL dan hasil kueri memuat tiga baris kelompok pelanggan.

**Kunci: C** (1) Jawaban & alasan: C karena LEFT JOIN mempertahankan Citra dengan o.id bernilai NULL, lalu COUNT(o.id) mengabaikan NULL sehingga jumlahnya 0 dan tiga kelompok pelanggan tetap tampil. Acuan: KepmenPANRB Nomor 674 Tahun 2026. (2) Langkah: hasil gabungan sebelum pengelompokan adalah Ani dua baris, Budi satu baris, dan Citra satu baris ber-NULL; GROUP BY p.nama merangkumnya menjadi Ani 2, Budi 1, dan Citra 0. (3) Trik: COUNT(kolom) menghitung nilai bukan NULL, sedangkan COUNT(*) menghitung baris termasuk baris hasil LEFT JOIN yang kolom pasangannya NULL. (4) Jebakan: memakai COUNT(*) akan memberi Citra nilai 1, sedangkan INNER JOIN akan menghilangkan Citra sehingga hanya dua kelompok tersisa.

**Jebakan:** COUNT(*) menghitung baris Citra yang berpasangan dengan NULL, sedangkan COUNT(o.id) mengabaikan NULL tersebut.

**24.** [SKB — SQL & Indeks Basis Data (Deadlock dan urutan penguncian)] Transaksi T1 mengunci baris A lalu meminta kunci baris B. Pada saat yang sama, transaksi T2 mengunci baris B lalu meminta kunci baris A, sehingga keduanya saling menunggu. Cara pencegahan yang paling tepat untuk pola tersebut adalah…

A. Pencegahan deadlock dilakukan dengan memperpanjang timeout kunci agar kedua transaksi memperoleh waktu tunggu yang lebih lama.
B. Pencegahan deadlock dilakukan dengan menaikkan level isolasi menjadi Serializable agar urutan penguncian otomatis menjadi konsisten.
C. Pencegahan deadlock dilakukan dengan menghapus indeks tabel agar penguncian baris berubah menjadi penguncian tabel secara penuh.
D. Pencegahan deadlock dilakukan dengan mengakses baris dalam urutan kunci yang konsisten pada semua transaksi yang bersaing.
E. Pencegahan deadlock dilakukan dengan menjalankan transaksi yang lebih lama terlebih dahulu agar transaksi singkat menunggu gilirannya.

**Kunci: D** (1) Jawaban & alasan: D karena urutan penguncian yang konsisten memutus syarat tunggu melingkar, misalnya semua transaksi selalu mengunci A sebelum B. Acuan: KepmenPANRB Nomor 674 Tahun 2026. (2) Langkah: gambar graf tunggu T1 menuju T2 dan T2 menuju T1, lalu hilangkan siklusnya dengan menyeragamkan urutan akses sumber daya pada seluruh transaksi. (3) Trik: deadlock membutuhkan siklus tunggu, sehingga pencegahan struktural lebih kuat daripada sekadar menunggu lebih lama atau membatalkan korban setelah kejadian. (4) Jebakan: timeout hanya menunda deteksi atau pembatalan, level Serializable tidak otomatis menyeragamkan urutan kunci aplikasi, dan penguncian tabel memperbesar kontensi.

**Jebakan:** Menaikkan level isolasi tidak mengubah urutan permintaan kunci yang berlawanan pada T1 dan T2.

**25.** [SKB — SQL & Indeks Basis Data (Optimasi kueri dan EXPLAIN)] Kolom tanggal_pesan pada tabel pesanan memiliki indeks B-tree. Kueri SELECT * FROM pesanan WHERE YEAR(tanggal_pesan) = 2026 menunjukkan full table scan pada hasil EXPLAIN. Perbaikan kueri yang tepat adalah…

A. Perbaikan kueri yang tepat adalah menambahkan indeks kedua pada tanggal_pesan agar YEAR() memakai kedua indeks bergantian.
B. Perbaikan kueri yang tepat adalah mengubah syarat menjadi YEAR(tanggal_pesan) LIKE '2026' agar pola teks memakai indeks tanggal.
C. Perbaikan kueri yang tepat adalah menghapus indeks tanggal_pesan agar pemindaian tabel penuh berjalan melalui urutan fisik baris.
D. Perbaikan kueri yang tepat adalah membungkus kolom menjadi DATE(tanggal_pesan) agar fungsi tanggal dapat memakai indeks B-tree yang tersedia.
E. Perbaikan kueri yang tepat adalah memakai rentang tanggal_pesan >= '2026-01-01' AND tanggal_pesan < '2027-01-01' agar indeks terpakai.

**Kunci: E** (1) Jawaban & alasan: E karena syarat rentang pada kolom telanjang tanggal_pesan bersifat sargable, sehingga B-tree dapat mencari batas awal dan akhir rentang tahun 2026. Acuan: KepmenPANRB Nomor 674 Tahun 2026. (2) Langkah: baca EXPLAIN untuk memastikan full table scan, kenali YEAR() yang membungkus kolom terindeks, lalu ubah menjadi rentang setengah terbuka mulai 1 Januari 2026 sampai sebelum 1 Januari 2027. (3) Trik: jauhkan fungsi dari kolom terindeks dan pindahkan perhitungan ke konstanta pembanding agar indeks tetap dapat dipakai. (4) Jebakan: mengganti YEAR() dengan DATE() tetap membungkus kolom, indeks duplikat tidak membuat ekspresi YEAR() menjadi sargable, dan menghapus indeks justru mempertahankan pemindaian penuh.

**Jebakan:** Fungsi YEAR() pada kolom terindeks membuat syarat tidak sargable terhadap indeks B-tree biasa pada tanggal_pesan.

---
*Acuan: KepmenPANRB Nomor 674 Tahun 2026. Sesi ini juga tersedia di aplikasi Duolingo CPNS sebagai sesi hari-44.*
