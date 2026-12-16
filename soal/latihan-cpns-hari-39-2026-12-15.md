# Hari 39 — TIU Verbal HARD: Silogisme, Induktif & Analitis

Tanggal: 2026-12-15 · Durasi: 29 menit · 30 soal

Pelajaran fundamental TIU verbal: (1) SILOGISME — ikuti satu saksi 'sebagian' (∃, tanpa implikasi sisa) melewati rantai 'semua'; konjungsi di konsekuen gugur bila satu unsurnya gugur (De Morgan), lalu Modus Tollens/kontraposisi bekerja mundur; konvers dan sisa 'sebagian tidak ⇒ sebagian iya' selalu sesat. (2) INDUKTIF — kunci adalah generalisasi moderat (cenderung/berpotensi/mengindikasikan) yang menghormati kasus menyimpang; waspadai over-generalisasi satu kasus, variabel parsial, dan kausalitas terbalik. (3) ANALITIS — jangkar syarat absolut dan blok 'tepat di antara/berhadapan' dulu, enumerasi susunan yang tersisa, dan opsi 'pasti benar' harus tahan di semua susunan. Kerjakan 30 soal dalam 29 menit (58 detik per soal); tandai yang ragu, lewati, kembali di akhir.

Target: PG skala sesi ≈69/150 · aman ≈94/150 · target ≥24/30 benar · 29 menit · Label: Tryout (Elo 1520–1550)

## Soal 1 — TIU — Silogisme

Perhatikan premis berikut. (1) Semua citra yang terindeks metadata lengkap lolos audit kalibrasi. (2) Semua citra yang lolos audit kalibrasi tersimpan di server cadangan. (3) Semua citra yang tersimpan di server cadangan memiliki checksum terverifikasi. (4) Sebagian citra satelit pesisir terindeks metadata lengkap. Kesimpulan yang pasti benar adalah…

A. Semua citra satelit pesisir tersimpan di server cadangan
B. Sebagian citra satelit pesisir tersimpan di server cadangan
C. Sebagian citra satelit pesisir tidak tersimpan di server cadangan
D. Sebagian citra satelit pesisir tidak memiliki checksum terverifikasi
E. Semua citra ber-checksum terverifikasi adalah citra satelit pesisir

Kunci: B

Pembahasan: (1) Jawaban & alasan: B karena saksi yang sama mengikuti rantai universal: terindeks ⇒ lolos audit ⇒ tersimpan di server cadangan, dengan Peta ∩ Terindeks ≠ ∅ sehingga Peta ∩ Tersimpan ≠ ∅; dari 'sebagian' tidak boleh disimpulkan adanya anggota ~Tersimpan. Acuan: KepmenPANRB Nomor 674 Tahun 2026. (2) Langkah: 1) ambil saksi citra satelit pesisir yang terindeks metadata lengkap; 2) terapkan Modus Ponens berantai pada saksi itu sampai tersimpan di server cadangan. (3) Trik: ikuti satu saksi 'sebagian' melewati semua premis 'semua', jangan memperluasnya menjadi 'semua'. (4) Jebakan: opsi C dan D mengandaikan sisa anggota di luar saksi, padahal sebagian dalam logika ketat hanya berarti ada yang, bukan ada sisanya.

Jebakan: Opsi C menggoda karena terasa seperti pasangan alami dari 'sebagian', padahal sisa di luar saksi tidak pernah dijamin premis.

## Soal 2 — TIU — Silogisme

Perhatikan premis berikut. (1) Jika benih lolos uji viabilitas, maka kadar airnya rendah dan benih itu dikemas vakum. (2) Jika benih dikemas vakum dan diberi label tanggal, maka benih itu masuk gudang dingin. (3) Semua benih di gudang dingin tercatat pada sistem stok. (4) Benih X tidak dikemas vakum. Kesimpulan yang pasti benar adalah…

A. Benih X pasti masuk gudang dingin pekan ini
B. Benih X tidak tercatat pada sistem stok gudang
C. Benih X diberi label tanggal pada kemasannya
D. Benih X tidak lolos uji viabilitas benih
E. Benih X lolos uji viabilitas tetapi belum dikemas

Kunci: D

Pembahasan: (1) Jawaban & alasan: D karena lolos viabilitas ⇒ (kadar rendah ∧ dikemas vakum); fakta ~dikemas vakum membuat konsekuen konjungsi itu gugur menurut De Morgan, ~(Q ∧ R), lalu Modus Tollens memberi ~lolos viabilitas. Acuan: KepmenPANRB Nomor 674 Tahun 2026. (2) Langkah: 1) satu anggota konjungsi konsekuen disangkal fakta; 2) sangkalan konsekuen menyangkal antesedennya, sedangkan jalur gudang dingin tidak ikut gugur. (3) Trik: pada konsekuen berbentuk 'dan', cukup satu bagian gugur untuk menggugurkan seluruh konsekuen. (4) Jebakan: opsi B menyangkal akibat lanjutan seolah-olah gudang dingin hanya bisa dicapai lewat satu jalur, padahal premis tidak menyatakan hal itu.

Jebakan: Opsi B menggoda karena rantai vakum menuju gudang dingin tampak ikut runtuh, padahal menyangkal anteseden tidak menyangkal konsekuennya.

## Soal 3 — TIU — Silogisme

Perhatikan premis berikut. (1) Semua relawan yang boleh memasuki gudang logistik mengikuti briefing keselamatan. (2) Semua relawan gudang logistik boleh memasuki gudang logistik. (3) Sebagian relawan dapur umum tidak mengikuti briefing keselamatan. Kesimpulan yang pasti benar adalah…

A. Sebagian relawan dapur umum tidak boleh memasuki gudang logistik
B. Semua relawan dapur umum tidak boleh memasuki gudang logistik
C. Sebagian relawan dapur umum boleh memasuki gudang logistik
D. Semua relawan yang tidak boleh memasuki gudang adalah relawan dapur
E. Sebagian relawan dapur umum mengikuti briefing keselamatan pagi

Kunci: A

Pembahasan: (1) Jawaban & alasan: A karena kontraposisi premis pertama berbunyi ~briefing ⇒ ~boleh memasuki gudang, dan saksi dapur umum yang ~briefing mengikuti kontraposisi itu sehingga Dapur ∩ ~BolehMasuk ≠ ∅. Acuan: KepmenPANRB Nomor 674 Tahun 2026. (2) Langkah: 1) balik dan negasikan premis pertama menjadi kontraposisinya; 2) terapkan pada saksi relawan dapur umum yang tidak mengikuti briefing. (3) Trik: 'semua yang boleh masuk pasti briefing' setara persis dengan 'yang tidak briefing pasti tidak boleh masuk'. (4) Jebakan: opsi C dan E lahir dari anggapan sisa, seolah-olah sebagian yang tidak briefing menjamin sebagian lain yang briefing atau boleh masuk.

Jebakan: Opsi E menggoda sebagai pasangan 'sebagian tidak', padahal seluruh relawan dapur umum bisa saja tidak mengikuti briefing.

## Soal 4 — TIU — Silogisme

Perhatikan premis berikut. (1) Jika paket dinyatakan prioritas, maka paket itu dipindai di hub dan kurirnya menerima notifikasi rute. (2) Jika paket dinyatakan prioritas, maka paket itu dijadwalkan tiba sebelum siang. (3) Paket K dipindai di hub, tetapi kurirnya tidak menerima notifikasi rute. Kesimpulan yang pasti benar adalah…

A. Paket K tidak dijadwalkan tiba sebelum siang hari
B. Paket K dinyatakan prioritas pada jadwal pengantaran
C. Paket K pasti dijadwalkan tiba sebelum siang hari
D. Semua paket yang dipindai dinyatakan sebagai paket prioritas
E. Paket K tidak dinyatakan sebagai paket prioritas

Kunci: E

Pembahasan: (1) Jawaban & alasan: E karena prioritas ⇒ (dipindai ∧ notifikasi diterima), sedangkan fakta ~notifikasi menggugurkan konjungsi konsekuen menurut De Morgan, ~(Q ∧ R), sehingga Modus Tollens memberi ~prioritas. Acuan: KepmenPANRB Nomor 674 Tahun 2026. (2) Langkah: 1) periksa kedua anggota konjungsi konsekuen, satu di antaranya gugur; 2) sangkal antesedennya, tetapi jangan menyangkal jadwal tiba yang merupakan konsekuen terpisah. (3) Trik: terpenuhinya satu anggota konjungsi tidak menyelamatkan konjungsi itu bila anggota lainnya gugur. (4) Jebakan: opsi A memperpanjang sangkalan ke jadwal tiba, padahal paket nonprioritas pun bisa dijadwalkan tiba sebelum siang.

Jebakan: Opsi A menggoda karena jadwal tiba melekat pada status prioritas, padahal gugurnya status itu tidak menggugurkan jadwalnya.

## Soal 5 — TIU — Silogisme

Perhatikan premis berikut. (1) Semua buku yang dibawa rute pegunungan adalah buku berstempel inventaris. (2) Semua buku yang dibawa rute pegunungan dikatalogkan ulang setiap bulan. (3) Sebagian buku cerita anak tidak berstempel inventaris. Kesimpulan yang pasti benar adalah…

A. Semua buku cerita anak tidak dibawa rute pegunungan
B. Sebagian buku cerita anak dibawa rute pegunungan
C. Sebagian buku cerita anak tidak dibawa rute pegunungan
D. Semua buku berstempel inventaris dibawa rute pegunungan
E. Sebagian buku cerita anak dikatalogkan ulang setiap bulan

Kunci: C

Pembahasan: (1) Jawaban & alasan: C karena kontraposisi premis pertama berbunyi ~berstempel ⇒ ~dibawa rute pegunungan, dan saksi cerita anak yang ~berstempel mengikuti kontraposisi itu sehingga Cerita ∩ ~Dibawa ≠ ∅. Acuan: KepmenPANRB Nomor 674 Tahun 2026. (2) Langkah: 1) bentuk kontraposisi dari premis stempel inventaris; 2) terapkan pada saksi buku cerita anak yang tidak berstempel. (3) Trik: saksi 'sebagian tidak' hanya sah ditarik kesimpulannya lewat kontraposisi, bukan lewat pembalikan premis. (4) Jebakan: opsi B mengandaikan sisa buku cerita anak yang berstempel dan dibawa, padahal keberadaan sisa itu tidak dijamin.

Jebakan: Opsi B menggoda karena terdengar seimbang dengan premis ketiga, padahal 'sebagian tidak' tidak menjamin 'sebagian iya'.

## Soal 6 — TIU — Silogisme

Perhatikan premis berikut. (1) Teknisi yang tidak memakai sarung tangan isolasi tidak membuka panel kontrol lift. (2) Semua teknisi yang membuka panel kontrol tercatat pada log akses. (3) Sebagian teknisi magang mengikuti pelatihan K3 dasar. (4) Teknisi R membuka panel kontrol pada giliran malam. Kesimpulan yang pasti benar adalah…

A. Teknisi R tidak memakai sarung tangan isolasi bertugas
B. Teknisi R memakai sarung tangan isolasi saat bertugas
C. Semua teknisi bersarung tangan isolasi membuka panel kontrol
D. Teknisi R tidak tercatat pada log akses panel
E. Sebagian teknisi magang membuka panel kontrol lift

Kunci: B

Pembahasan: (1) Jawaban & alasan: B karena premis pertama berbentuk ~memakai ⇒ ~membuka panel, kontraposisinya membuka panel ⇒ memakai sarung tangan, dan fakta teknisi R membuka panel mengaktifkan Modus Ponens pada kontraposisi itu. Acuan: KepmenPANRB Nomor 674 Tahun 2026. (2) Langkah: 1) kontraposisikan premis bernegasi ganda itu; 2) cocokkan fakta tentang teknisi R dengan anteseden kontraposisinya. (3) Trik: dua negasi pada satu implikasi dibaca lewat kontraposisi, bukan dibatalkan begitu saja di tempat. (4) Jebakan: opsi C adalah konvers premis, membalik arah implikasi seolah-olah memakai sarung tangan pasti membuka panel.

Jebakan: Opsi C menggoda karena memakai kata-kata premis yang sama, padahal arah implikasinya dibalik secara tidak sah.

## Soal 7 — TIU — Silogisme

Perhatikan premis berikut. (1) Jika pelatih menangani kelas lanjutan, maka pelatih itu memiliki lisensi penyelamatan air. (2) Jika pelatih memiliki lisensi penyelamatan air, maka pelatih itu mengikuti uji kebugaran dan tercatat di federasi. (3) Sebagian pelatih renang anak menangani kelas lanjutan. Kesimpulan yang pasti benar adalah…

A. Semua pelatih renang anak tercatat di federasi renang
B. Sebagian pelatih renang anak tidak tercatat di federasi
C. Semua pelatih tercatat di federasi menangani kelas lanjutan
D. Sebagian pelatih renang anak tidak mengikuti uji kebugaran
E. Sebagian pelatih renang anak tercatat di federasi renang

Kunci: E

Pembahasan: (1) Jawaban & alasan: E karena saksi pelatih renang anak yang menangani kelas lanjutan mengikuti rantai kelas lanjutan ⇒ berlisensi ⇒ (uji kebugaran ∧ tercatat di federasi), dan satu anggota konjungsi boleh diambil sebagai kesimpulan; saksi itu tidak menjamin anggota ~tercatat. Acuan: KepmenPANRB Nomor 674 Tahun 2026. (2) Langkah: 1) ikuti saksi yang sama melewati kedua implikasi; 2) ambil anggota 'tercatat di federasi' dari konjungsi terakhir. (3) Trik: dari konjungsi yang terbukti, masing-masing anggotanya terbukti sendiri-sendiri. (4) Jebakan: opsi B dan D mengarang sisa pelatih anak di luar saksi, padahal seluruh pelatih anak bisa saja tercatat dan mengikuti uji.

Jebakan: Opsi D menggoda sebagai bayangan cermin premis ketiga, padahal sisa di luar saksi tidak pernah dinyatakan ada.

## Soal 8 — TIU — Silogisme

Perhatikan premis berikut. (1) Semua penerjemah yang menangani dokumen hukum adalah penerjemah tersumpah. (2) Semua penerjemah tersumpah terdaftar di kementerian terkait. (3) Sebagian penerjemah lepas menguasai bahasa daerah. (4) Sebagian penerjemah lepas bukan penerjemah tersumpah. Kesimpulan yang pasti benar adalah…

A. Sebagian penerjemah lepas tidak menangani dokumen hukum
B. Sebagian penerjemah lepas menangani dokumen hukum resmi
C. Semua penerjemah lepas tidak menangani dokumen hukum
D. Semua penerjemah terdaftar di kementerian menangani dokumen hukum
E. Sebagian penerjemah lepas terdaftar di kementerian terkait

Kunci: A

Pembahasan: (1) Jawaban & alasan: A karena kontraposisi premis pertama berbunyi ~tersumpah ⇒ ~menangani dokumen hukum, dan saksi penerjemah lepas yang ~tersumpah mengikuti kontraposisi itu sehingga Lepas ∩ ~Menangani ≠ ∅. Acuan: KepmenPANRB Nomor 674 Tahun 2026. (2) Langkah: 1) kontraposisikan premis dokumen hukum; 2) terapkan pada saksi penerjemah lepas yang bukan penerjemah tersumpah, abaikan premis bahasa daerah sebagai pengalih. (3) Trik: premis pengalih tentang bahasa daerah tidak terhubung ke rantai mana pun, jadi jangan dipaksakan masuk kesimpulan. (4) Jebakan: opsi B mengandaikan sisa penerjemah lepas yang tersumpah dan menangani dokumen hukum, padahal sisa itu tidak dijamin ada.

Jebakan: Opsi B menggoda karena terasa melengkapi premis keempat, padahal 'sebagian bukan' tidak menjamin 'sebagian iya'.

## Soal 9 — TIU — Silogisme

Perhatikan premis berikut. (1) Jika koloni lebah terinfeksi varroa, maka peternak memasang perangkap tungau dan mengisolasi kotak sarang. (2) Jika peternak mengisolasi kotak sarang, maka produksi madu koloni itu dicatat terpisah. (3) Produksi madu koloni L tidak dicatat terpisah. Kesimpulan yang pasti benar adalah…

A. Koloni L terinfeksi tungau varroa pada saat ini
B. Peternak memasang perangkap tungau untuk koloni L
C. Peternak tidak memasang perangkap tungau koloni L
D. Koloni L tidak terinfeksi tungau varroa saat ini
E. Produksi madu koloni L dicatat secara terpisah

Kunci: D

Pembahasan: (1) Jawaban & alasan: D karena rantai simboliknya terinfeksi ⇒ (perangkap ∧ isolasi) dan isolasi ⇒ dicatat terpisah; fakta ~dicatat terpisah memberi ~mengisolasi lewat Modus Tollens pada premis kedua, lalu ~mengisolasi menggugurkan konjungsi (perangkap ∧ isolasi) menurut De Morgan, dan Modus Tollens berikutnya memberi ~terinfeksi varroa. Acuan: KepmenPANRB Nomor 674 Tahun 2026. (2) Langkah: 1) sangkal isolasi dari fakta pencatatan; 2) gugurnya satu anggota konjungsi menggugurkan anteseden infeksi. (3) Trik: kerjakan rantai sangkalan dari fakta paling akhir mundur selangkah demi selangkah. (4) Jebakan: opsi B dan C sama-sama mengklaim kepastian soal perangkap, padahal gugurnya konjungsi hanya memastikan satu anggota gugur, bukan status anggota lainnya.

Jebakan: Opsi C menggoda karena isolasi yang gugur terasa menyeret perangkap ikut gugur, padahal perangkap bisa saja tetap dipasang.

## Soal 10 — TIU — Silogisme

Perhatikan premis berikut. (1) Semua situs yang berstatus cagar budaya adalah situs yang dilindungi undang-undang. (2) Semua situs yang dilindungi undang-undang tidak digali untuk tujuan komersial. (3) Sebagian situs pesisir berstatus cagar budaya. (4) Sebagian situs pesisir dibuka untuk kunjungan edukasi. Kesimpulan yang pasti benar adalah…

A. Semua situs pesisir tidak digali untuk tujuan komersial
B. Sebagian situs pesisir digali untuk tujuan komersial
C. Sebagian situs pesisir tidak digali untuk tujuan komersial
D. Semua situs tidak digali komersial berstatus cagar budaya
E. Sebagian situs pesisir tidak dibuka untuk kunjungan edukasi

Kunci: C

Pembahasan: (1) Jawaban & alasan: C karena saksi situs pesisir yang berstatus cagar budaya mengikuti rantai cagar budaya ⇒ dilindungi ⇒ ~digali komersial, sehingga Pesisir ∩ ~DigaliKomersial ≠ ∅ menurut subalternasi saksi sebagian. Acuan: KepmenPANRB Nomor 674 Tahun 2026. (2) Langkah: 1) ambil saksi situs pesisir berstatus cagar budaya; 2) terapkan kedua premis universal berurutan pada saksi yang sama. (3) Trik: premis kunjungan edukasi adalah pengalih yang tidak terhubung ke rantai perlindungan situs. (4) Jebakan: opsi B dan E mengandaikan sisa situs pesisir di luar saksi, padahal sebagian tidak pernah menjamin keberadaan sisa.

Jebakan: Opsi E menggoda karena menempel pada premis keempat, padahal seluruh situs pesisir bisa saja dibuka untuk kunjungan edukasi.

## Soal 11 — TIU — Penalaran Induktif

Lima petak kebun cabai seluas sama ditanami varietas yang sama, diberi pupuk dengan dosis sama, dan dipanen pada musim yang sama. Petak A bermulsa plastik menghasilkan 44 kg, petak B bermulsa plastik 41 kg, petak C bermulsa jerami 32 kg, petak D bermulsa jerami 35 kg, dan petak E berpermukaan tanah terbuka 27 kg. Generalisasi yang paling didukung data tersebut adalah…

A. Mulsa jerami cenderung menghasilkan panen cabai lebih tinggi daripada mulsa plastik
B. Tanah terbuka berpotensi menghasilkan panen cabai paling tinggi pada musim berikutnya
C. Mulsa plastik cenderung berkaitan dengan hasil panen cabai yang lebih tinggi
D. Hasil panen cabai cenderung menurun ketika petak diberi lapisan mulsa plastik
E. Lapisan mulsa mengindikasikan penurunan hasil panen cabai pada petak percobaan tersebut

Kunci: C

Pembahasan: (1) Jawaban & alasan: C karena dua petak bermulsa plastik menghasilkan 44 kg dan 41 kg, melampaui petak jerami (32 kg dan 35 kg) serta tanah terbuka (27 kg), dengan varietas, luas, dan pupuk yang disamakan. Acuan: KepmenPANRB Nomor 674 Tahun 2026. (2) Langkah: 1) kelompokkan hasil menurut jenis penutup tanah; 2) bandingkan rentang tiap kelompok; 3) rumuskan generalisasi moderat sesuai arah data. (3) Trik: cari variabel yang disamakan agar perbandingan antarkelompok sah. (4) Jebakan: opsi lain membalik arah perbandingan atau mengangkat kelompok terendah menjadi tertinggi.

Jebakan: Membalik arah perbandingan antarkelompok mulsa.

## Soal 12 — TIU — Penalaran Induktif

Sebuah puskesmas mencatat waktu tunggu rata-rata pasien pagi selama lima hari dengan jumlah pasien yang mirip, yaitu 118–126 orang per hari. Pada Senin dan Rabu, ketika satu loket pendaftaran melayani, waktu tunggu rata-rata 38 menit dan 41 menit. Pada Selasa, Kamis, dan Jumat, ketika loket tambahan dibuka, waktu tunggu rata-rata berturut-turut 22 menit, 24 menit, dan 21 menit. Generalisasi yang paling didukung data tersebut adalah…

A. Loket tambahan cenderung memperpanjang waktu tunggu pasien pada pagi hari sibuk
B. Waktu tunggu pasien mengindikasikan kenaikan ketika loket tambahan mulai dibuka
C. Pasien cenderung datang lebih pagi ketika loket tambahan dibuka petugas
D. Jumlah pasien berpotensi menurun tajam ketika loket tambahan dibuka pagi
E. Pembukaan loket tambahan cenderung berkaitan dengan waktu tunggu lebih singkat

Kunci: E

Pembahasan: (1) Jawaban & alasan: E karena pada tiga hari berloket tambahan waktu tunggu rata-rata 21–24 menit, jauh di bawah dua hari berloket tunggal yang mencapai 38 dan 41 menit, padahal jumlah pasien mirip. Acuan: KepmenPANRB Nomor 674 Tahun 2026. (2) Langkah: 1) pisahkan hari menurut jumlah loket; 2) bandingkan rentang waktu tunggu kedua kelompok; 3) periksa apakah jumlah pasien ikut berubah. (3) Trik: generalisasi kuat lahir dari pola berulang, bukan satu hari pengamatan. (4) Jebakan: opsi C dan D mengarang perubahan perilaku atau jumlah pasien yang tidak dicatat data.

Jebakan: Mengarang variabel perilaku pasien yang tidak ada dalam data.

## Soal 13 — TIU — Penalaran Induktif

Lima ruas jalan masing-masing memiliki 20 lampu jalan tenaga surya sejenis. Ruas 1 dan 2 yang panelnya dibersihkan tiap bulan mengalami 2 dan 3 lampu padam. Ruas 4 dan 5 yang panelnya dibersihkan setahun sekali mengalami 8 dan 9 lampu padam. Ruas 3 yang panelnya dibersihkan tiap bulan mengalami 7 lampu padam, dan pemeriksaan menemukan kabel utama ruas itu rusak. Generalisasi yang paling didukung data tersebut adalah…

A. Panel surya yang dibersihkan cenderung mengalami kerusakan kabel lebih sering
B. Pembersihan panel berkala berpotensi berkaitan dengan lebih sedikit lampu padam
C. Lampu jalan surya mengindikasikan kepadaman lebih banyak pada ruas bersih
D. Kerusakan kabel cenderung menjadi penyebab utama kepadaman pada ruas yang diamati
E. Ruas jalan berpotensi lebih terang ketika panel surya jarang dibersihkan

Kunci: B

Pembahasan: (1) Jawaban & alasan: B karena ruas yang panelnya dibersihkan tiap bulan umumnya mengalami 2–3 lampu padam, sedangkan ruas yang jarang dibersihkan mengalami 8–9 lampu padam; ruas 3 menyimpang karena kabel utamanya rusak. Acuan: KepmenPANRB Nomor 674 Tahun 2026. (2) Langkah: 1) kelompokkan ruas menurut frekuensi pembersihan; 2) tandai kasus menyimpang dan cari penjelasan khususnya; 3) rumuskan kecenderungan umum secara moderat. (3) Trik: satu kasus menyimpang dengan sebab khusus tidak membatalkan pola kelompok. (4) Jebakan: opsi D mengangkat sebab khusus ruas 3 menjadi penyebab utama seluruh ruas.

Jebakan: Over-generalisasi sebab khusus satu ruas ke seluruh ruas.

## Soal 14 — TIU — Penalaran Induktif

Enam kolam lele berisi benih seumur dan seukuran, dengan kepadatan serta jadwal pemberian pakan yang sama selama 60 hari. Dua kolam berpakan protein 32% mencatat kenaikan bobot rata-rata 412 gram dan 398 gram per ekor. Dua kolam berpakan protein 28% mencatat 351 gram dan 344 gram. Dua kolam berpakan protein 24% mencatat 298 gram dan 305 gram. Generalisasi yang paling didukung data tersebut adalah…

A. Pakan berprotein tinggi cenderung berkaitan dengan pertumbuhan lele lebih cepat
B. Pakan berprotein rendah berpotensi mempercepat pertumbuhan lele pada kolam percobaan
C. Pertumbuhan lele mengindikasikan penurunan ketika kadar protein pakan dinaikkan bertahap
D. Kadar protein cenderung menentukan warna air kolam lele selama percobaan
E. Lele berpotensi tumbuh lambat ketika menerima pakan berprotein paling tinggi

Kunci: A

Pembahasan: (1) Jawaban & alasan: A karena kenaikan bobot tersusun searah dengan kadar protein: sekitar 400 gram pada protein 32%, sekitar 350 gram pada 28%, dan sekitar 300 gram pada 24%, dengan kondisi kolam disamakan. Acuan: KepmenPANRB Nomor 674 Tahun 2026. (2) Langkah: 1) urutkan kelompok menurut kadar protein; 2) periksa apakah hasil bergerak searah pada tiap tingkat; 3) simpulkan kecenderungan, bukan kepastian sebab-akibat mutlak. (3) Trik: pola bertingkat yang konsisten lebih kuat daripada perbandingan dua kelompok saja. (4) Jebakan: opsi D melompat ke variabel warna air yang tidak pernah diukur.

Jebakan: Lompatan ke variabel yang tidak diukur dalam percobaan.

## Soal 15 — TIU — Penalaran Induktif

Sebuah perpustakaan daerah mencatat kunjungan harian selama delapan pekan. Pada empat pekan ketika layanan tutup pukul 16.00, kunjungan rata-rata 132, 128, 141, dan 135 orang per hari. Pada empat pekan ketika layanan diperpanjang sampai pukul 20.00, kunjungan rata-rata 196, 188, 204, dan 191 orang per hari, dengan koleksi dan program kegiatan yang tidak berubah. Generalisasi yang paling didukung data tersebut adalah…

A. Jam buka lebih panjang cenderung menurunkan jumlah kunjungan perpustakaan daerah
B. Pengunjung berpotensi datang lebih sedikit ketika perpustakaan buka hingga malam
C. Perpanjangan jam buka mengindikasikan penurunan peminjaman buku oleh pengunjung perpustakaan
D. Jam buka hingga malam cenderung berkaitan dengan kunjungan yang meningkat
E. Kunjungan perpustakaan berpotensi meningkat ketika jam layanan dipersingkat petugas perpustakaan

Kunci: D

Pembahasan: (1) Jawaban & alasan: D karena kunjungan rata-rata naik dari kisaran 128–141 orang per hari saat tutup pukul 16.00 menjadi 188–204 orang saat buka sampai pukul 20.00, sementara koleksi dan program tetap. Acuan: KepmenPANRB Nomor 674 Tahun 2026. (2) Langkah: 1) bandingkan rentang kunjungan kedua periode; 2) cek variabel lain yang berubah; 3) rumuskan kaitan secara moderat. (3) Trik: pengulangan empat pekan pada tiap kondisi memperkuat pola. (4) Jebakan: opsi C berbicara tentang peminjaman buku, padahal data mencatat kunjungan.

Jebakan: Mengganti variabel kunjungan dengan peminjaman yang tidak dicatat.

## Soal 16 — TIU — Penalaran Induktif

Sebuah layanan ojek daring mencatat data pukul 16.00–19.00 di satu kawasan selama enam sore. Pada tiga sore cerah, pesanan tercatat 1.240, 1.185, dan 1.310 dengan waktu penjemputan rata-rata 6, 5, dan 7 menit. Pada tiga sore hujan, pesanan tercatat 1.860, 1.795, dan 1.920 dengan waktu penjemputan rata-rata 13, 12, dan 14 menit. Generalisasi yang paling didukung data tersebut adalah…

A. Hujan sore cenderung mempercepat penjemputan penumpang ojek daring di kota
B. Pesanan ojek berpotensi menurun ketika hujan turun pada sore hari
C. Hujan sore hari mengindikasikan kenaikan pesanan dan waktu penjemputan ojek
D. Waktu penjemputan cenderung memendek ketika hujan turun pada sore hari
E. Penumpang berpotensi membatalkan pesanan lebih jarang ketika hujan sangat deras

Kunci: C

Pembahasan: (1) Jawaban & alasan: C karena pada tiga sore hujan pesanan berada di kisaran 1.795–1.920 dan penjemputan 12–14 menit, keduanya melampaui sore cerah yang berkisar 1.185–1.310 pesanan dan 5–7 menit. Acuan: KepmenPANRB Nomor 674 Tahun 2026. (2) Langkah: 1) kelompokkan sore menurut cuaca; 2) bandingkan kedua variabel pada tiap kelompok; 3) gabungkan arah perubahan yang sama-sama konsisten. (3) Trik: bila dua variabel bergerak bersama secara berulang, generalisasi boleh memuat keduanya. (4) Jebakan: opsi E membahas pembatalan yang tidak dicatat dalam data.

Jebakan: Menyebut pembatalan pesanan yang tidak ada datanya.

## Soal 17 — TIU — Penalaran Induktif

Lima rukun tetangga (RT) berpenduduk mirip dicatat volume sampah residu yang diangkut petugas tiap pekan. RT A dan B yang memiliki bank sampah aktif menghasilkan residu 0,9 ton dan 1,0 ton per pekan. RT C dan D yang belum memiliki bank sampah menghasilkan 1,7 ton dan 1,8 ton. RT E yang bank sampahnya baru dibuka dua pekan menghasilkan 1,5 ton. Generalisasi yang paling didukung data tersebut adalah…

A. Keberadaan bank sampah mengindikasikan residu sampah warga yang berkurang bertahap
B. Bank sampah berpotensi meningkatkan residu sampah rumah tangga lingkungan warga
C. Residu sampah mengindikasikan kenaikan ketika warga menabung sampah terpilah rutin
D. Warga cenderung membuang residu lebih banyak setelah bank sampah dibuka
E. Pemilahan sampah berpotensi memperbesar volume residu yang diangkut petugas kebersihan

Kunci: A

Pembahasan: (1) Jawaban & alasan: A karena RT dengan bank sampah aktif menghasilkan residu 0,9–1,0 ton per pekan, lebih rendah daripada RT yang belum memilikinya (1,7–1,8 ton), sedangkan RT E yang baru membuka berada di tengah (1,5 ton). Acuan: KepmenPANRB Nomor 674 Tahun 2026. (2) Langkah: 1) kelompokkan RT menurut keberadaan bank sampah; 2) bandingkan volume residu; 3) tempatkan kasus transisi RT E sebagai penguat arah pola. (3) Trik: kasus peralihan yang berada di tengah sering menguatkan, bukan melemahkan, kecenderungan. (4) Jebakan: opsi lain membalik arah kaitan antara pemilahan dan residu.

Jebakan: Membalik arah kaitan bank sampah dan volume residu.

## Soal 18 — TIU — Penalaran Induktif

Sebuah sekolah mencatat kebiasaan sarapan dan skor kuis jam pertama 240 siswa selama satu semester. Kelompok 96 siswa yang sarapan hampir tiap hari meraih skor rata-rata 81. Kelompok 82 siswa yang sarapan sekitar tiga hari per pekan meraih rata-rata 76. Kelompok 62 siswa yang jarang sarapan meraih rata-rata 69. Ketiga kelompok memiliki rata-rata nilai semester sebelumnya yang mirip. Generalisasi yang paling didukung data tersebut adalah…

A. Sarapan pagi cenderung menurunkan skor kuis siswa pada jam pertama
B. Siswa berpotensi lebih mengantuk ketika menyantap sarapan sebelum berangkat sekolah
C. Skor kuis pagi mengindikasikan penurunan pada siswa yang sarapan teratur
D. Kebiasaan sarapan cenderung berkaitan dengan keterlambatan siswa tiba di sekolah
E. Sarapan pagi berpotensi berkaitan dengan skor kuis yang lebih baik

Kunci: E

Pembahasan: (1) Jawaban & alasan: E karena skor kuis rata-rata tersusun searah dengan frekuensi sarapan, yaitu 81 pada kelompok yang hampir tiap hari sarapan, 76 pada kelompok tiga hari per pekan, dan 69 pada kelompok yang jarang sarapan, dengan nilai semester sebelumnya yang mirip. Acuan: KepmenPANRB Nomor 674 Tahun 2026. (2) Langkah: 1) urutkan kelompok menurut frekuensi sarapan; 2) periksa arah skor pada tiap tingkat; 3) simpulkan sebagai kaitan moderat, bukan kepastian penyebab. (3) Trik: kemiripan nilai awal membuat perbandingan antarkelompok lebih layak. (4) Jebakan: opsi D melompat ke keterlambatan yang tidak dicatat sekolah.

Jebakan: Lompatan ke keterlambatan yang tidak diukur.

## Soal 19 — TIU — Penalaran Induktif

Empat kawasan pesisir dengan paparan gelombang yang mirip diukur laju abrasinya selama lima tahun. Kawasan bermangrove selebar 120 meter mengalami abrasi 0,4 meter per tahun dan kawasan bermangrove 90 meter mengalami 0,6 meter per tahun. Kawasan bermangrove 30 meter mengalami 1,8 meter per tahun dan kawasan berpantai terbuka mengalami 2,3 meter per tahun. Generalisasi yang paling didukung data tersebut adalah…

A. Mangrove lebat cenderung mempercepat abrasi pantai pada kawasan pesisir tersebut
B. Sabuk mangrove lebih lebar mengindikasikan laju abrasi pantai yang rendah
C. Abrasi pantai berpotensi melambat ketika sabuk mangrove ditebang warga pesisir
D. Lebar mangrove cenderung berkaitan dengan abrasi pantai yang semakin cepat
E. Pantai bermangrove berpotensi mengalami abrasi lebih besar daripada pantai terbuka

Kunci: B

Pembahasan: (1) Jawaban & alasan: B karena laju abrasi menurun seiring lebar sabuk mangrove, dari 2,3 meter per tahun pada pantai terbuka dan 1,8 pada mangrove 30 meter menjadi 0,6 dan 0,4 pada mangrove 90 dan 120 meter. Acuan: KepmenPANRB Nomor 674 Tahun 2026. (2) Langkah: 1) urutkan kawasan menurut lebar mangrove; 2) periksa arah laju abrasi pada tiap tingkat; 3) rumuskan kaitan terbalik secara moderat. (3) Trik: perhatikan arah hubungan, karena variabel yang naik dapat berpasangan dengan hasil yang turun. (4) Jebakan: opsi D memakai kata semakin tetapi arah kaitannya terbalik dari data.

Jebakan: Kata semakin dengan arah kaitan yang terbalik.

## Soal 20 — TIU — Penalaran Induktif

Enam warung kelontong seukuran di satu kecamatan dicatat transaksi hariannya selama dua bulan. Tiga warung yang menerima pembayaran QRIS mencatat rata-rata 214, 228, dan 205 transaksi per hari. Tiga warung yang menerima pembayaran tunai mencatat rata-rata 162, 158, dan 171 transaksi per hari. Harga barang dan jam buka keenam warung mirip. Generalisasi yang paling didukung data tersebut adalah…

A. Pembayaran QRIS cenderung memperpanjang antrean kasir warung pada jam sibuk
B. Pelanggan berpotensi bertransaksi lebih sedikit ketika warung menerima pembayaran QRIS
C. Penerimaan QRIS mengindikasikan penurunan jumlah transaksi harian warung kelontong tersebut
D. Penerimaan pembayaran QRIS cenderung berkaitan dengan transaksi warung yang meningkat
E. Antrean kasir berpotensi memanjang ketika pelanggan membayar memakai QRIS warung

Kunci: D

Pembahasan: (1) Jawaban & alasan: D karena warung penerima QRIS mencatat 205–228 transaksi per hari, melampaui warung penerima pembayaran tunai yang mencatat 158–171 transaksi, dengan harga dan jam buka yang mirip. Acuan: KepmenPANRB Nomor 674 Tahun 2026. (2) Langkah: 1) kelompokkan warung menurut cara pembayaran; 2) bandingkan rentang transaksi kedua kelompok; 3) rumuskan kaitan secara moderat. (3) Trik: rentang yang tidak tumpang tindih menandakan pola kelompok yang jelas. (4) Jebakan: opsi A dan E membahas antrean kasir yang tidak dicatat dalam data.

Jebakan: Membahas antrean kasir yang tidak diukur.

## Soal 21 — TIU — Penalaran Analitis

Tujuh orang mengantre di loket dari urutan pertama sampai ketujuh: Laras, Made, Nia, Oka, Putri, Rian, dan Sari. Nia tepat di depan Oka. Putri tepat di depan Sari. Laras di depan Made dan Made di depan Rian. Made di depan Nia. Oka di depan Putri. Rian tidak bersebelahan dengan Sari. Pernyataan yang pasti benar adalah…

A. Rian berada pada urutan ketiga
B. Nia berada pada urutan keempat
C. Oka berada pada urutan kelima
D. Putri berada pada urutan keenam
E. Made berada pada urutan ketiga

Kunci: D

Pembahasan: (1) Jawaban & alasan: D karena blok Putri–Sari selalu menempati dua urutan terakhir sehingga Putri keenam pada semua susunan yang memenuhi syarat. Acuan: KepmenPANRB Nomor 674 Tahun 2026. (2) Langkah: 1) Laras–Made harus mendahului blok Nia–Oka, dan blok itu mendahului blok Putri–Sari, jadi enam tempat pertama-terakhir terikat berurutan; 2) Rian sesudah Made dan tidak bersebelahan dengan Sari, sehingga Rian hanya dapat menyela di antara Oka dan Putri atau di antara Made dan Nia; 3) susunan yang tersisa hanya Laras–Made–Nia–Oka–Rian–Putri–Sari dan Laras–Made–Rian–Nia–Oka–Putri–Sari. (3) Trik: perlakukan pasangan tepat berurutan sebagai satu blok, lalu uji posisi penyela tunggalnya. (4) Jebakan: urutan Rian, Nia, dan Oka berubah antar-susunan, jadi ketiganya hanya mungkin benar, bukan pasti benar.

Jebakan: Menganggap satu susunan yang ditemukan sebagai satu-satunya susunan, padahal Rian masih dapat menyela pada dua tempat berbeda.

## Soal 22 — TIU — Penalaran Analitis

Enam orang duduk mengelilingi meja bundar: Tania, Umar, Vina, Wawan, Xena, dan Yusuf. Tania berhadapan dengan Wawan. Vina berhadapan dengan Yusuf. Umar bersebelahan dengan Vina. Xena bersebelahan dengan Yusuf. Umar tidak bersebelahan dengan Yusuf. Vina tidak bersebelahan dengan Xena. Pernyataan yang pasti benar adalah…

A. Umar berhadapan dengan Xena
B. Umar bersebelahan dengan Tania
C. Vina bersebelahan dengan Wawan
D. Yusuf bersebelahan dengan Tania
E. Vina bersebelahan dengan Tania

Kunci: A

Pembahasan: (1) Jawaban & alasan: A karena dua pasangan berhadapan sudah terkunci, yaitu Tania–Wawan dan Vina–Yusuf, sehingga dua orang yang tersisa, Umar dan Xena, pasti saling berhadapan. Acuan: KepmenPANRB Nomor 674 Tahun 2026. (2) Langkah: 1) pada meja enam kursi terdapat tepat tiga pasangan berhadapan; 2) dua pasangan disebut langsung pada soal; 3) syarat ketetanggaan menyisakan empat susunan melingkar (rotasi dianggap sama), dan pada keempatnya pasangan berhadapan selalu Tania–Wawan, Vina–Yusuf, serta Umar–Xena. (3) Trik: pada duduk melingkar genap, hitung pasangan berhadapan lebih dulu sebelum menata tetangga. (4) Jebakan: ketetanggaan Umar, Vina, dan Yusuf dengan Tania berubah menurut arah susunan, jadi tidak ada yang pasti.

Jebakan: Menata kursi satu per satu dari satu gambar bayangan lalu menganggap tetangga pada gambar itu berlaku untuk semua susunan.

## Soal 23 — TIU — Penalaran Analitis

Enam kegiatan dijadwalkan masing-masing satu hari dari Senin sampai Sabtu: Audit, Briefing, Coding, Desain, Evaluasi, dan Forum. Briefing sebelum Desain. Audit tepat sehari sebelum Evaluasi. Coding pada Selasa, Kamis, atau Sabtu. Forum setelah Desain. Coding dan Forum tidak berurutan hari. Pernyataan yang pasti benar adalah…

A. Audit dilaksanakan pada hari Senin
B. Coding dilaksanakan pada hari Kamis
C. Briefing dilaksanakan sebelum Coding
D. Forum dilaksanakan pada hari Sabtu
E. Desain dilaksanakan pada hari Jumat

Kunci: C

Pembahasan: (1) Jawaban & alasan: C karena pada seluruh jadwal yang memenuhi syarat, Briefing selalu mendahului Coding. Acuan: KepmenPANRB Nomor 674 Tahun 2026. (2) Langkah: 1) rantai Briefing–Desain–Forum dan blok Audit–Evaluasi harus berbagi enam hari dengan Coding pada hari genap; 2) Coding tidak berurutan hari dengan Forum mempersempit penempatan blok Audit–Evaluasi; 3) susunan yang tersisa enam: Audit–Evaluasi–Briefing–Coding–Desain–Forum; Briefing–Audit–Evaluasi–Coding–Desain–Forum; Briefing–Coding–Audit–Evaluasi–Desain–Forum; Briefing–Coding–Desain–Audit–Evaluasi–Forum; Briefing–Coding–Desain–Forum–Audit–Evaluasi; Briefing–Desain–Forum–Audit–Evaluasi–Coding. (3) Trik: uji hari genap Coding satu per satu, lalu periksa apakah blok dua hari masih muat. (4) Jebakan: Audit pada Senin, Coding pada Kamis, Forum pada Sabtu, dan Desain pada Jumat masing-masing hanya terjadi pada sebagian jadwal.

Jebakan: Berhenti pada jadwal pertama yang ketemu dan membaca harinya sebagai kepastian, padahal masih ada lima jadwal lain.

## Soal 24 — TIU — Penalaran Analitis

Enam peserta dibagi menjadi tiga pasangan presentasi: Andini, Bayu, Candra, Dewi, Erlangga, dan Fitri. Andini tidak berpasangan dengan Bayu, Candra, maupun Fitri. Bayu tidak berpasangan dengan Dewi maupun Candra. Dewi tidak berpasangan dengan Erlangga. Erlangga tidak berpasangan dengan Fitri. Candra tidak berpasangan dengan Fitri. Pernyataan yang pasti benar adalah…

A. Andini berpasangan dengan Dewi
B. Bayu berpasangan dengan Fitri
C. Candra berpasangan dengan Erlangga
D. Dewi berpasangan dengan Fitri
E. Andini berpasangan dengan Erlangga

Kunci: B

Pembahasan: (1) Jawaban & alasan: B karena Fitri hanya mungkin berpasangan dengan Bayu setelah semua larangan pasangan diterapkan. Acuan: KepmenPANRB Nomor 674 Tahun 2026. (2) Langkah: 1) calon pasangan Fitri terlarang bersama Andini, Erlangga, dan Candra, tersisa Bayu dan Dewi; 2) bila Fitri bersama Dewi, Bayu hanya tersisa bersama Andini atau Candra, dan keduanya terlarang; 3) susunan yang tersisa dua: Andini–Dewi, Bayu–Fitri, Candra–Erlangga dan Andini–Erlangga, Bayu–Fitri, Candra–Dewi. (3) Trik: mulai dari orang dengan larangan terbanyak, lalu uji calon pasangannya yang tersisa. (4) Jebakan: pasangan Andini dan Candra bertukar antar-susunan, sedangkan Dewi–Fitri justru mustahil.

Jebakan: Mengira Fitri masih bebas memilih Dewi, padahal pilihan itu membuat Bayu kehabisan pasangan yang sah.

## Soal 25 — TIU — Penalaran Analitis

Nilai enam peserta semuanya berbeda: Gilang, Hesti, Juwita, Irfan, Krisna, dan Marlina. Nilai Gilang lebih tinggi daripada Hesti, nilai Hesti lebih tinggi daripada Juwita, dan nilai Juwita lebih tinggi daripada Marlina. Nilai Irfan lebih tinggi daripada Juwita. Nilai Hesti lebih tinggi daripada Krisna dan nilai Krisna lebih tinggi daripada Marlina. Peringkat Gilang dan Irfan tidak berurutan. Pernyataan yang pasti benar adalah…

A. Irfan menempati peringkat ketiga
B. Juwita menempati peringkat keempat
C. Krisna menempati peringkat kelima
D. Hesti menempati peringkat ketiga
E. Marlina menempati peringkat terakhir

Kunci: E

Pembahasan: (1) Jawaban & alasan: E karena Marlina berada di bawah Juwita dan Krisna, sedangkan rantai di atasnya memaksa semua peserta lain berada di atas Marlina. Acuan: KepmenPANRB Nomor 674 Tahun 2026. (2) Langkah: 1) Gilang dan Irfan tidak berurutan memaksa Gilang peringkat pertama dan Hesti kedua; 2) Irfan, Juwita, dan Krisna mengisi peringkat ketiga sampai kelima dengan urutan yang masih dapat berubah; 3) susunan yang tersisa tiga, dari tertinggi: Gilang–Hesti–Irfan–Juwita–Krisna–Marlina; Gilang–Hesti–Irfan–Krisna–Juwita–Marlina; Gilang–Hesti–Krisna–Irfan–Juwita–Marlina. (3) Trik: gambar rantai pertidaksamaan, lalu cari peserta yang berada di bawah semua rantai. (4) Jebakan: peringkat Irfan, Juwita, dan Krisna bergeser antar-susunan dan Hesti selalu kedua, bukan ketiga.

Jebakan: Membaca rantai Gilang–Hesti–Juwita–Marlina sebagai urutan lengkap, padahal Irfan dan Krisna masih menyela di tengah.

## Soal 26 — TIU — Penalaran Analitis

Enam orang duduk pada dua baris berhadapan, masing-masing baris tiga kursi: Bagas, Citra, Dimas, Intan, Joko, dan Kartika. Bagas duduk di baris utara pada kursi ujung. Citra berhadapan dengan Bagas. Dimas bersebelahan dengan Intan. Joko berhadapan dengan Intan. Pernyataan yang pasti benar adalah…

A. Bagas bersebelahan dengan Dimas
B. Citra berhadapan dengan Intan
C. Joko bersebelahan dengan Bagas
D. Dimas berhadapan dengan Kartika
E. Citra bersebelahan dengan Joko

Kunci: D

Pembahasan: (1) Jawaban & alasan: D karena pasangan berhadapan Bagas–Citra dan Intan–Joko sudah terkunci, sehingga dua orang tersisa, Dimas dan Kartika, pasti saling berhadapan. Acuan: KepmenPANRB Nomor 674 Tahun 2026. (2) Langkah: 1) dua baris tiga kursi membentuk tepat tiga pasangan berhadapan menurut kolom; 2) syarat Dimas bersebelahan dengan Intan menempatkan kolom Dimas di samping kolom Intan; 3) susunan kursi yang tersisa delapan, dan pada semuanya pasangan berhadapan selalu Bagas–Citra, Intan–Joko, serta Dimas–Kartika. (3) Trik: pada dua baris berhadapan, kunci pasangan kolom lebih dulu, baru urus ketetanggaan dalam baris. (4) Jebakan: ketetanggaan Bagas, Citra, dan Joko berubah menurut ujung yang dipilih dan arah baris, sedangkan Citra sudah berhadapan dengan Bagas.

Jebakan: Menganggap Dimas yang bersebelahan dengan Intan juga berhadapan dengan Joko, padahal Joko sudah berhadapan dengan Intan.

## Soal 27 — TIU — Penalaran Analitis

Tujuh kelompok tampil berurutan dari urutan pertama sampai ketujuh, diwakili Ratna, Slamet, Tuti, Wahyu, Yanti, Zainal, dan Ani. Ratna tepat sebelum Slamet. Tuti tepat sebelum Wahyu. Yanti sebelum Zainal dan Zainal sebelum Ani. Slamet sebelum Tuti. Yanti setelah Slamet. Ani dan Wahyu tidak tampil berurutan. Pernyataan yang pasti benar adalah…

A. Yanti berada pada urutan ketiga
B. Tuti berada pada urutan ketiga
C. Ratna berada pada urutan pertama
D. Ani berada pada urutan ketujuh
E. Wahyu berada pada urutan kelima

Kunci: C

Pembahasan: (1) Jawaban & alasan: C karena blok Ratna–Slamet harus mendahului Tuti dan Yanti, dan tidak ada peserta yang dapat mendahului blok itu. Acuan: KepmenPANRB Nomor 674 Tahun 2026. (2) Langkah: 1) Slamet sebelum Tuti dan sebelum Yanti, sedangkan Zainal dan Ani sesudah Yanti; 2) blok Tuti–Wahyu dan rantai Yanti–Zainal–Ani berebut lima urutan sesudah Slamet, dengan Ani tidak berurutan dengan Wahyu; 3) susunan yang tersisa tiga: Ratna–Slamet–Tuti–Wahyu–Yanti–Zainal–Ani; Ratna–Slamet–Yanti–Tuti–Wahyu–Zainal–Ani; Ratna–Slamet–Yanti–Zainal–Ani–Tuti–Wahyu. (3) Trik: cari blok yang semua pesaingnya terikat sesudahnya; blok itu terpaksa membuka urutan. (4) Jebakan: urutan Yanti, Tuti, Wahyu, dan Ani berubah antar-susunan sehingga hanya tampak pasti pada satu susunan.

Jebakan: Menempatkan rantai Yanti–Zainal–Ani selalu di akhir, padahal rantai itu dapat mendahului blok Tuti–Wahyu.

## Soal 28 — TIU — Penalaran Analitis

Enam mata pelajaran dijadwalkan pada jam pertama sampai jam keenam: Matematika, Biologi, Kimia, Fisika, Sejarah, dan Geografi. Biologi sebelum Kimia dan Kimia sebelum Matematika. Fisika tepat sebelum Sejarah. Sejarah sebelum Kimia. Geografi pada jam ganjil. Matematika dan Geografi tidak berurutan jam. Pernyataan yang pasti benar adalah…

A. Biologi diajarkan pada jam kedua
B. Fisika diajarkan pada jam pertama
C. Geografi diajarkan pada jam ketiga
D. Sejarah diajarkan pada jam keempat
E. Matematika diajarkan pada jam terakhir

Kunci: E

Pembahasan: (1) Jawaban & alasan: E karena rantai Fisika–Sejarah–Kimia–Matematika dan Biologi sebelum Kimia memaksa Kimia jam kelima dan Matematika jam keenam. Acuan: KepmenPANRB Nomor 674 Tahun 2026. (2) Langkah: 1) empat mata pelajaran harus berurutan relatif Fisika, Sejarah, Kimia, Matematika, dengan Biologi menyela sebelum Kimia; 2) Geografi pada jam ganjil dan tidak berurutan jam dengan Matematika hanya menyisakan jam pertama atau ketiga bagi Geografi; 3) susunan yang tersisa tiga: Fisika–Sejarah–Geografi–Biologi–Kimia–Matematika; Geografi–Biologi–Fisika–Sejarah–Kimia–Matematika; Geografi–Fisika–Sejarah–Biologi–Kimia–Matematika. (3) Trik: hitung panjang rantai terpanjang; rantai lima mata pelajaran hampir mengunci dua jam terakhir. (4) Jebakan: jam Biologi, Fisika, Geografi, dan Sejarah bergeser antar-susunan, jadi masing-masing hanya mungkin benar.

Jebakan: Mengira Geografi harus jam ketiga karena jam ganjil, padahal jam pertama juga memenuhi semua syarat.

## Soal 29 — TIU — Penalaran Analitis

Delapan siswa dibagi menjadi dua kelompok yang masing-masing beranggotakan empat orang: Dedi, Euis, Fandi, Gita, Hadi, Ima, Jajang, dan Kiki. Dedi satu kelompok dengan Euis. Gita satu kelompok dengan Hadi. Jajang satu kelompok dengan Kiki. Dedi berbeda kelompok dengan Fandi. Gita berbeda kelompok dengan Ima. Euis berbeda kelompok dengan Jajang. Pernyataan yang pasti benar adalah…

A. Dedi satu kelompok dengan Gita
B. Fandi satu kelompok dengan Gita
C. Euis satu kelompok dengan Kiki
D. Hadi satu kelompok dengan Jajang
E. Ima satu kelompok dengan Dedi

Kunci: A

Pembahasan: (1) Jawaban & alasan: A karena pasangan Dedi–Euis hanya dapat dilengkapi menjadi empat orang oleh pasangan Gita–Hadi. Acuan: KepmenPANRB Nomor 674 Tahun 2026. (2) Langkah: 1) tiga pasangan terkunci Dedi–Euis, Gita–Hadi, dan Jajang–Kiki, tersisa Fandi dan Ima sebagai pengisi; 2) Euis berbeda kelompok dengan Jajang memisahkan pasangan Dedi–Euis dari pasangan Jajang–Kiki; 3) susunan yang tersisa tunggal: kelompok Dedi–Euis–Gita–Hadi dan kelompok Fandi–Ima–Jajang–Kiki. (3) Trik: perlakukan pasangan terkunci sebagai satu unit, lalu hitung cara unit dan pengisi membentuk kelompok empat orang. (4) Jebakan: Fandi dan Ima justru sekelompok dengan Jajang–Kiki, bukan dengan pasangan Dedi–Euis atau Gita–Hadi.

Jebakan: Mengisi kelompok Dedi–Euis dengan Fandi dan Ima, padahal Fandi terlarang bersama Dedi dan Ima terlarang bersama Gita pada susunan lain.

## Soal 30 — TIU — Penalaran Analitis

Berat enam atlet semuanya berbeda: Rudi, Sinta, Tono, Udin, Vera, dan Wati. Rudi lebih berat daripada Sinta. Sinta lebih berat daripada Udin dan Vera. Tono lebih berat daripada Udin. Udin lebih berat daripada Wati. Vera lebih berat daripada Wati. Peringkat berat Rudi dan Tono tidak berurutan. Pernyataan yang pasti benar adalah…

A. Tono adalah yang terberat ketiga
B. Sinta adalah yang terberat kedua
C. Udin adalah yang terberat keempat
D. Vera adalah yang terberat kelima
E. Wati adalah yang terberat kelima

Kunci: B

Pembahasan: (1) Jawaban & alasan: B karena Rudi terberat dan Sinta berada di atas Udin serta Vera, sedangkan Tono tidak dapat menyela di antara Rudi dan Sinta. Acuan: KepmenPANRB Nomor 674 Tahun 2026. (2) Langkah: 1) bila Tono berada di antara Rudi dan Sinta, peringkat Rudi dan Tono berurutan, bertentangan dengan syarat; 2) Tono, Udin, dan Vera mengisi peringkat ketiga sampai kelima dengan urutan yang masih dapat berubah, dan Wati terakhir; 3) susunan yang tersisa tiga, dari terberat: Rudi–Sinta–Tono–Udin–Vera–Wati; Rudi–Sinta–Tono–Vera–Udin–Wati; Rudi–Sinta–Vera–Tono–Udin–Wati. (3) Trik: pada perbandingan bertingkat, uji siapa yang mungkin menyela dua peringkat teratas. (4) Jebakan: peringkat Tono, Udin, dan Vera bergeser antar-susunan, sedangkan Wati selalu keenam.

Jebakan: Menempatkan Tono tepat di bawah Rudi karena Tono hanya dibandingkan dengan Udin, padahal syarat peringkat tidak berurutan melarangnya.
