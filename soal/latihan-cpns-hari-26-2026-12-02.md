# Latihan CPNS Hari 26 — Rabu, 2 Desember 2026
**Fokus: TIU Numerik — Deret, Perbandingan Kuantitatif, Analisis Tabel, Soal Cerita, Hitung Urutan & Hitung Rute · 30 soal BARU · 5 opsi (A–E) · Label: Tryout (Elo 1520) · Target: ≥24/30 benar (~120 poin TIU) · PG 80/175, aman 110/175 · Waktu soal: ~29 menit, total sesi ~2 jam termasuk pelajaran**

*Sesuai rotasi mingguan: Rabu = TIU numerik. Acuan: KepmenPANRB Nomor 674 Tahun 2026. Semua soal memakai 5 opsi (A–E) seperti CAT BKN asli (format baru sejak Hari 15). Semua 30 soal di bawah ini BARU — tidak satu pun mendaur ulang soal Hari 1–25, simulasi, maupun Bedah HOTS. Termasuk ~6 soal PERBANDINGAN KUANTITATIF (instruksi tambahan 25 Nov 2026 — setelah sesi ini selesai, jangan diulang). Soal dibuat berpola sama dengan SKD 2023–2024 (bukan soal resmi BKN — BKN tidak mempublikasikan soal SKD). Di aplikasi web, soal-soal ini dikerjakan dengan klik; file ini adalah arsip.*

## Pelajaran fundamental: perbandingan kuantitatif & jebakan domain

### 0. Pemanasan 60 detik — tiga jurus TIU numerik hari ini
- **Bagi dulu, baru kalikan.** Pecahan × bilangan besar: 360 ÷ 8 = 45 dulu, baru × 5. Yang mengalikan dulu membuang waktu dan rawan salah.
- **Jangan rata-ratakan rata-rata.** Rata-rata gabungan = total semua nilai ÷ jumlah semua data. Kata "tambahan" berarti jumlah datanya bertambah — ubah rata-rata jadi total dulu, jumlahkan, baru bagi.
- **Peubah tak bertanda = uji tiga skenario.** Bila soal tidak memberi syarat bilangan positif, uji bulat positif, negatif, dan pecahan 0–1. Bila arah perbandingan berubah antar skenario, jawabannya "tidak dapat ditentukan".

### 1. Perbandingan kuantitatif — dua data dan tiga data
1. **Dua data (P vs Q):** hitung nilai akhirnya sampai tuntas. Dua efek berlawanan (pecahan lebih besar tetapi bilangan lebih kecil) membuat estimasi kasar tidak bisa menentukan arah — yang mengalikan dulu kalah cepat, yang menebak dari pecahannya kalah benar.
2. **Tiga data (P, Q, R):** variasikan relasi hasil — tidak selalu Q = R > P. Campur representasi (persen istimewa, pecahan, desimal) dan waspadai nilai seri: dua kuantitas yang tampilannya berbeda bisa bernilai sama persis (5/8 × 200 = 125% × 100 = 125).
3. **Jebakan domain:** pertidaksamaan kuadrat dan kebalikan (a² > b², 1/a vs 1/b) tanpa syarat positif TIDAK boleh disederhanakan mentah-mentah. Kalibrasi patokan (a² > b² dan 1/a < 1/b) memaksa b > 0; ubah satu tanda saja dan kedua arah bisa sama-sama mungkin.
4. **Relasi operasi:** bila P + Q = 2R, R tepat berada di tengah P dan Q — cukup tentukan mana yang terbesar antara P dan Q, urutan ketiganya langsung terkunci.

### 2. Deret, tabel, cerita, urutan, rute
- **Deret:** bila selisih pertama belum beraturan, turun satu tingkat (selisih dari selisih). Bila suku tumbuh hampir dua kali lipat, uji operasi kali dengan koreksi kecil yang bergantian. Pada deret menurun, hitung besar penurunannya dulu. Bila selisih berulang 3, 3, 3, 5, 3, 7 — pisahkan posisi ganjil dan genap.
- **Analisis tabel:** "dari total" berarti pembaginya total keseluruhan, bukan rata-rata persen bulanan. Satu sel kosong + total diketahui = kurangkan, jangan tebak pola baris. Persen realisasi vs sisa nominal adalah dua hal berbeda — ubah ke rupiah dulu baru bandingkan.
- **Soal cerita:** terjemah dulu ke persamaan, baru hitung. Kerja bersama dijumlahkan lewat kebalikan waktu (1/t). Keterlambatan berangkat diubah dulu menjadi jarak yang sudah ditempuh. Persen kedua selalu dihitung dari hasil langkah pertama. Bunga 9 bulan = 3/4 tahun, bukan setahun penuh.
- **Hitung urutan:** jumlah orang = posisi dari depan + posisi dari belakang − 1 (yang ditanya terhitung dua kali). Perubahan di satu sisi tidak mengubah posisi dari sisi berlawanan.
- **Hitung rute:** semua rute = kombinasi C(n,k); rute lewat ruas tertutup = perkalian dua segmen; kurangkan. Syarat dua objek berurutan = gabungkan jadi satu blok, lalu faktorialkan.

### 3. Aturan main sesi ini
- Kerjakan di aplikasi (klik). Tandai soal yang ragu dan lewati — kembali di akhir. Jangan kosongkan soal.
- Soal yang salah masuk buku kesalahan (diulang 3 hari kemudian, Sabtu 5 Des 2026).

## Soal — Bagian A: Deret Angka (Soal 1–8)

**1.** Perhatikan deret bilangan berikut.

3, 7, 13, 27, 53, 107, ...

Bilangan selanjutnya adalah ....

A. 213
B. 211
C. 215
D. 209
E. 214

**Kunci: A — 213** (1) Jawaban & alasan: A. 213. Pola deret ini memakai dua operasi yang bergantian: dikali 2 lalu ditambah 1, kemudian dikali 2 lalu dikurangi 1, dan seterusnya. Suku terakhir 107 berada pada giliran operasi dikali 2 lalu dikurangi 1, sehingga 107 × 2 − 1 = 213. Acuan: KepmenPANRB Nomor 674 Tahun 2026. (2) Langkah: 1) Hitung selisih antar suku: 4, 6, 14, 26, 54 — selisihnya tidak beraturan, jadi bukan deret selisih tetap. 2) Uji operasi per suku: 3 × 2 + 1 = 7; 7 × 2 − 1 = 13; 13 × 2 + 1 = 27; 27 × 2 − 1 = 53; 53 × 2 + 1 = 107. 3) Pola +1 dan −1 bergantian terbukti konsisten pada lima langkah. 4) Lanjutkan satu langkah: 107 × 2 − 1 = 213. (3) Trik: bila selisih antar suku tidak beraturan tetapi suku-suku tumbuh hampir dua kali lipat, uji operasi kali 2 dengan koreksi kecil yang bergantian (+1, −1). (4) Jebakan: mengira polanya hanya dikali 2 lalu ditambah 1 terus-menerus sehingga menjawab 215, atau hanya melihat selisih yang membesar lalu menebak 211.

**Jebakan:** Pola kali 2 tambah 1 yang tampak pada dua langkah awal menggoda untuk diteruskan tanpa memeriksa bahwa koreksinya bergantian menjadi kurang 1.

**2.** Perhatikan deret bilangan berikut.

2, 12, 36, 80, 150, ...

Bilangan selanjutnya adalah ....

A. 240
B. 252
C. 256
D. 246
E. 260

**Kunci: B — 252** (1) Jawaban & alasan: B. 252. Setiap suku mengikuti rumus n² + n³ dengan n = 1, 2, 3, 4, 5, 6: 1 + 1 = 2; 4 + 8 = 12; 9 + 27 = 36; 16 + 64 = 80; 25 + 125 = 150; maka suku keenam adalah 36 + 216 = 252. Acuan: KepmenPANRB Nomor 674 Tahun 2026. (2) Langkah: 1) Selisih antar suku adalah 10, 24, 44, 70 — selisih keduanya 14, 20, 26, naik 6 tiap langkah, menandakan gabungan pangkat. 2) Uji n² + n³ untuk n = 1 sampai 5 dan semuanya cocok. 3) Hitung suku keenam: 6² + 6³ = 36 + 216 = 252. (3) Trik: bila selisih kedua deret naik secara tetap, curigai gabungan kuadrat dan kubik, lalu uji rumus n² + n³ secara langsung. (4) Jebakan: mengira deret ini hanya kubik (1, 8, 27, 64, 125) lalu menjawab 216, atau meneruskan selisih dengan pola yang keliru sehingga mendapat 240.

**Jebakan:** Kubik murni tampak menggoda karena suku-sukunya dekat dengan bilangan kubik, padahal tiap suku masih ditambah kuadratnya.

**3.** Perhatikan deret bilangan berikut.

4, 9, 18, 33, 56, ...

Bilangan selanjutnya adalah ....

A. 85
B. 90
C. 89
D. 87
E. 92

**Kunci: C — 89** (1) Jawaban & alasan: C. 89. Selisih antar suku adalah 5, 9, 15, 23, dan selisih dari selisih itu adalah 4, 6, 8 — naik 2 tiap langkah — sehingga selisih berikutnya adalah 23 + 10 = 33 dan suku berikutnya 56 + 33 = 89. Acuan: KepmenPANRB Nomor 674 Tahun 2026. (2) Langkah: 1) Hitung selisih tingkat pertama: 9 − 4 = 5; 18 − 9 = 9; 33 − 18 = 15; 56 − 33 = 23. 2) Hitung selisih tingkat kedua: 9 − 5 = 4; 15 − 9 = 6; 23 − 15 = 8. 3) Selisih tingkat kedua naik 2 tiap langkah, jadi berikutnya 10. 4) Selisih tingkat pertama berikutnya: 23 + 10 = 33, sehingga suku berikutnya 56 + 33 = 89. (3) Trik: bila selisih pertama belum beraturan, turun satu tingkat lagi — selisih dari selisih sering membentuk barisan aritmetika sederhana. (4) Jebakan: berhenti di selisih pertama yang tampak naik lalu menebak selisih berikutnya 29 atau 31 sehingga menjawab 85 atau 87.

**Jebakan:** Selisih pertama yang membesar menggoda untuk ditebak langsung, padahal polanya baru terlihat setelah menghitung selisih tingkat kedua.

**4.** Perhatikan deret bilangan berikut.

2, 5, 10, 18, 31, 52, ...

Bilangan selanjutnya adalah ....

A. 83
B. 84
C. 88
D. 86
E. 90

**Kunci: D — 86** (1) Jawaban & alasan: D. 86. Setiap suku mulai suku ketiga adalah jumlah dua suku sebelumnya ditambah 3: 2 + 5 + 3 = 10; 5 + 10 + 3 = 18; 10 + 18 + 3 = 31; 18 + 31 + 3 = 52; maka suku berikutnya adalah 31 + 52 + 3 = 86. Acuan: KepmenPANRB Nomor 674 Tahun 2026. (2) Langkah: 1) Selisih antar suku 3, 5, 8, 13, 21 — selisih itu sendiri membentuk deret yang tiap sukunya adalah jumlah dua selisih sebelumnya. 2) Uji rekurensi dua suku: 10 = 2 + 5 + 3; 18 = 5 + 10 + 3; 31 = 10 + 18 + 3; 52 = 18 + 31 + 3 — semuanya cocok. 3) Lanjutkan: 31 + 52 + 3 = 86. (3) Trik: bila selisih antar suku membentuk deret Fibonacci, uji rekurensi dua suku — suku berikutnya sama dengan jumlah dua suku sebelumnya ditambah konstanta tetap. (4) Jebakan: mengira ini deret Fibonacci murni tanpa konstanta (2 + 5 = 7, bukan 10) lalu menjawab 83, atau hanya meneruskan selisih Fibonacci sehingga mendapat 84.

**Jebakan:** Selisih yang membentuk deret Fibonacci menggoda untuk dipakai langsung, padahal rekurensi sebenarnya bekerja pada suku-sukunya dengan tambahan konstanta 3.

**5.** Perhatikan deret bilangan berikut.

4, 11, 31, 65, 193, ...

Bilangan selanjutnya adalah ....

A. 385
B. 391
C. 387
D. 393
E. 389

**Kunci: E — 389** (1) Jawaban & alasan: E. 389. Operasi bergantian: dikali 2 lalu ditambah 3, kemudian dikali 3 lalu dikurangi 2, dan seterusnya. Suku terakhir 193 berada pada giliran dikali 2 lalu ditambah 3, sehingga 193 × 2 + 3 = 389. Acuan: KepmenPANRB Nomor 674 Tahun 2026. (2) Langkah: 1) Uji pengali 2: 4 × 2 + 3 = 11; 11 × 3 − 2 = 31; 31 × 2 + 3 = 65; 65 × 3 − 2 = 193 — pengali 2 dan 3 bergantian dengan koreksi +3 dan −2. 2) Tentukan giliran berikutnya: setelah ×3 − 2, giliran ×2 + 3. 3) Hitung: 193 × 2 + 3 = 389. (3) Trik: bila suku tumbuh kira-kira dua sampai tiga kali lipat secara bergantian, uji dua pengali yang berbeda dengan koreksi tetap pada tiap giliran. (4) Jebakan: memakai satu pengali saja (misalnya selalu dikali 3 lalu dikurangi 2) sehingga menjawab 577, atau tertukar giliran pengali sehingga menjawab 385.

**Jebakan:** Pengali 3 yang muncul di langkah kedua menggoda untuk dipakai terus, padahal pengali 2 dan 3 bergantian dengan koreksinya masing-masing.

**6.** Perhatikan deret bilangan berikut.

200, 199, 195, 186, 170, 145, ...

Bilangan selanjutnya adalah ....

A. 109
B. 111
C. 108
D. 110
E. 112

**Kunci: A — 109** (1) Jawaban & alasan: A. 109. Deret ini turun dengan pengurang kuadrat berurutan: 200 − 1 = 199; 199 − 4 = 195; 195 − 9 = 186; 186 − 16 = 170; 170 − 25 = 145; maka langkah berikutnya mengurangi 36 sehingga 145 − 36 = 109. Acuan: KepmenPANRB Nomor 674 Tahun 2026. (2) Langkah: 1) Hitung besar penurunan tiap langkah: 1, 4, 9, 16, 25 — semuanya bilangan kuadrat 1², 2², 3², 4², 5². 2) Pengurang berikutnya adalah 6² = 36. 3) Hitung: 145 − 36 = 109. (3) Trik: pada deret menurun, hitung besar penurunannya dulu — bila penurunannya 1, 4, 9, 16, 25, itu kuadrat berurutan. (4) Jebakan: mengira penurunannya membentuk selisih tetap lalu menjawab 111, atau memakai kubik sebagai pengurang sehingga mendapat 108.

**Jebakan:** Penurunan yang membesar menggoda untuk ditebak sebagai selisih tetap, padahal besar penurunannya sendiri adalah barisan kuadrat.

**7.** Perhatikan deret bilangan berikut.

5, 8, 11, 14, 19, 22, 29, 32, ...

Bilangan selanjutnya adalah ....

A. 40
B. 41
C. 44
D. 42
E. 39

**Kunci: B — 41** (1) Jawaban & alasan: B. 41. Deret ini adalah dua barisan yang diselang-seling: suku ganjil 5, 11, 19, 29 dengan selisih 6, 8, 10, dan suku genap 8, 14, 22, 32 dengan selisih 6, 8, 10. Suku berikutnya adalah suku ganjil kelima: 29 + 12 = 41. Acuan: KepmenPANRB Nomor 674 Tahun 2026. (2) Langkah: 1) Pisahkan posisi ganjil: 5, 11, 19, 29 — selisihnya 6, 8, 10, naik 2 tiap langkah. 2) Pisahkan posisi genap: 8, 14, 22, 32 — selisihnya 6, 8, 10, sama persis. 3) Suku kesembilan adalah suku ganjil kelima, selisih berikutnya 12. 4) Hitung: 29 + 12 = 41. (3) Trik: bila selisih keseluruhan berulang 3, 3, 3, 5, 3, 7, 3, pisahkan posisi ganjil dan genap — masing-masing sering membentuk deretnya sendiri. (4) Jebakan: meneruskan barisan genap (32 + 12 = 44) padahal giliran berikutnya adalah barisan ganjil, atau mengira selisih keseluruhan tetap 3 lalu menjawab 35.

**Jebakan:** Selisih 3 yang muncul berulang menggoda untuk diteruskan begitu saja, padahal deret ini terdiri dari dua barisan selang-seling dengan selisih yang membesar.

**8.** Perhatikan deret bilangan berikut.

6, 14, 21, 59, 66, 194, 201, ...

Bilangan selanjutnya adalah ....

A. 603
B. 596
C. 599
D. 597
E. 601

**Kunci: C — 599** (1) Jawaban & alasan: C. 599. Operasi bergantian: dikali 3 lalu dikurangi 4, kemudian ditambah 7, dan seterusnya. Suku terakhir 201 berada pada giliran dikali 3 lalu dikurangi 4, sehingga 201 × 3 − 4 = 599. Acuan: KepmenPANRB Nomor 674 Tahun 2026. (2) Langkah: 1) Uji operasi per suku: 6 × 3 − 4 = 14; 14 + 7 = 21; 21 × 3 − 4 = 59; 59 + 7 = 66; 66 × 3 − 4 = 194; 194 + 7 = 201 — pola ×3 − 4 lalu +7 terbukti pada enam langkah. 2) Giliran berikutnya adalah ×3 − 4. 3) Hitung: 201 × 3 − 4 = 603 − 4 = 599. (3) Trik: bila deret melonjak lalu naik sedikit secara bergantian, uji pasangan operasi kali besar dengan koreksi dan tambah kecil — lonjakan menandai giliran perkaliannya. (4) Jebakan: lupa mengurangi 4 setelah mengalikan 3 sehingga menjawab 603, atau memakai tambah 7 sekali lagi sehingga menjawab 208.

**Jebakan:** Hasil 201 × 3 = 603 menggoda sebagai jawaban karena pengali 3-nya sudah benar, padahal tiap giliran perkalian selalu diikuti pengurangan 4.

## Soal — Bagian B: Perbandingan Kuantitatif (Soal 9–14)

**9.** Diketahui P = 5/8 × 360 dan Q = 3/4 × 240, dengan semua bilangan bulat positif. Manakah hubungan yang benar antara kuantitas P dan Q?

A. P < Q
B. P = Q
C. P = 2Q
D. P > Q
E. Hubungan P dan Q tidak dapat ditentukan

**Kunci: D — P > Q** (1) Jawaban & alasan: D. P = 225 dan Q = 180, sehingga P > Q. Pecahan P memang lebih kecil dari pecahan Q, tetapi bilangan yang dikalikan P jauh lebih besar, dan efek bilangan itu menang. (2) Langkah: 1) Hitung P dengan membagi dulu: 360 ÷ 8 = 45, lalu 5 × 45 = 225. 2) Hitung Q dengan membagi dulu: 240 ÷ 4 = 60, lalu 3 × 60 = 180. 3) Bandingkan: 225 > 180, jadi P > Q; periksa pengecoh: 2Q = 360, bukan 225. (3) Trik: bagi dulu baru kalikan — 360 ÷ 8 dan 240 ÷ 4 menghasilkan bilangan bulat kecil sehingga hitungan selesai dalam hitungan detik. (4) Jebakan: menebak P < Q hanya karena 5/8 < 3/4, padahal bilangan 360 jauh lebih besar dari 240 dan membalikkan arah perbandingan.

**Jebakan:** Menebak P < Q hanya karena 5/8 < 3/4, padahal bilangan 360 jauh lebih besar dari 240 dan membalikkan arah perbandingan.

**10.** Diketahui a adalah bilangan real tak nol. P = 45% dari 2a dan Q = 3/5 dari a. Manakah hubungan yang benar antara kuantitas P dan Q?

A. P > Q
B. P < Q
C. P = Q
D. P = 2Q
E. Hubungan P dan Q tidak dapat ditentukan

**Kunci: E — Hubungan P dan Q tidak dapat ditentukan** (1) Jawaban & alasan: E. P = 0,9a dan Q = 0,6a, tetapi tanda a tidak diketahui, sehingga arah perbandingan ikut berubah bersama tanda a dan hubungan P dan Q tidak dapat ditentukan. (2) Langkah: 1) Ubah ke desimal: P = 45% × 2a = 0,45 × 2a = 0,9a; Q = 3/5 × a = 0,6a. 2) Uji a positif, misal a = 10: P = 9 dan Q = 6, jadi P > Q. 3) Uji a negatif, misal a = -10: P = -9 dan Q = -6, jadi P < Q. 4) Karena dua skenario memberi arah berlawanan, tidak ada hubungan tetap antara P dan Q; periksa pengecoh: P = 2Q hanya bila a = 0, padahal a tak nol. (3) Trik: saat peubah tak bertanda muncul, jangan membandingkan koefisien saja — uji satu nilai positif dan satu nilai negatif untuk melihat apakah arahnya bertahan. (4) Jebakan: membandingkan 0,9 dengan 0,6 lalu menyimpulkan P > Q, padahal perkalian dengan bilangan negatif membalik tanda pertidaksamaan.

**Jebakan:** Membandingkan 0,9 dengan 0,6 lalu menyimpulkan P > Q, padahal perkalian dengan bilangan negatif membalik tanda pertidaksamaan.

**11.** Diketahui a dan b adalah bilangan real tak nol yang memenuhi a² > b² dan 1/a > 1/b. Jika P = a dan Q = b, manakah hubungan yang benar antara kuantitas P dan Q?

A. Hubungan P dan Q tidak dapat ditentukan
B. P > Q
C. P < Q
D. P = Q
E. P = 2Q

**Kunci: A — Hubungan P dan Q tidak dapat ditentukan** (1) Jawaban & alasan: A. Kedua syarat tidak memaksa satu arah perbandingan: ada pasangan (a, b) yang memenuhi kedua syarat dengan a > b, ada pula yang memenuhi keduanya dengan a < b, sehingga hubungan P dan Q tidak dapat ditentukan. (2) Langkah: 1) Uji skenario bulat positif dan negatif: a = 3 dan b = -2 memenuhi a² = 9 > 4 = b² dan 1/3 > -1/2, dengan a > b. 2) Uji skenario negatif semua: a = -3 dan b = -2 memenuhi a² = 9 > 4 = b² dan -1/3 > -1/2, dengan a < b. 3) Uji skenario pecahan 0–1: a = -0,5 dan b = -0,4 memenuhi a² = 0,25 > 0,16 = b² dan -2 > -2,5, dengan a < b; sedangkan a = 0,5 dan b = -0,4 memenuhi kedua syarat dengan a > b. 4) Karena arah perbandingan berubah antar skenario yang sah, tidak ada hubungan tetap antara P dan Q. (3) Trik: soal pertidaksamaan kuadrat dan kebalikan tanpa syarat positif wajib diuji dengan tiga skenario — bulat positif, negatif, dan pecahan 0–1 — sebelum menyimpulkan apa pun. (4) Jebakan: menyederhanakan 1/a > 1/b menjadi a < b atau menebak E secara refleks; di sini pembuktiannya justru menunjukkan kedua arah sama-sama mungkin.

**Jebakan:** Menyederhanakan 1/a > 1/b menjadi a < b tanpa memeriksa tanda, padahal kedua arah perbandingan sama-sama mungkin di bawah kedua syarat itu.

**12.** Diketahui P = 7/10 × 130, Q = 64% dari 150, dan R = 13/20 × 150, dengan semua bilangan bulat positif. Manakah hubungan yang benar antara kuantitas P, Q, dan R?

A. P > Q > R
B. R > Q > P
C. P = Q = R
D. Q > P > R
E. Hubungan ketiganya tidak dapat ditentukan

**Kunci: B — R > Q > P** (1) Jawaban & alasan: B. P = 91, Q = 96, dan R = 97,5, sehingga R > Q > P; ketiga nilai berbeda tetapi berdekatan, jadi urutan hanya terlihat setelah dihitung satu per satu. (2) Langkah: 1) Hitung P: 130 ÷ 10 = 13, lalu 7 × 13 = 91. 2) Hitung Q: 64% × 150 = 64 × 1,5 = 96. 3) Hitung R: 150 ÷ 20 = 7,5, lalu 13 × 7,5 = 97,5. 4) Urutkan: 97,5 > 96 > 91, jadi R > Q > P. (3) Trik: hitung nilai akhirnya sampai tuntas — selisih antar nilai hanya 1,5 sampai 5,5, sehingga pembulatan kasar atau estimasi pecahan akan mengacaukan urutan. (4) Jebakan: mengira Q dan R sama karena 64% dan 13/20 sama-sama dekat 2/3, padahal 13/20 = 65% dan bilangan dasarnya sama sehingga R unggul tipis atas Q.

**Jebakan:** Mengira Q dan R sama karena 64% dan 13/20 sama-sama dekat 2/3, padahal 13/20 = 65% sehingga R unggul tipis atas Q.

**13.** Diketahui P = 70% dari 120, Q = 3/5 × 100, dan R = 0,6 × 120, dengan semua bilangan bulat positif. Hitung P, Q, dan R, lalu bandingkan P + Q dengan 2R sebagai pemeriksaan. Manakah hubungan yang benar antara kuantitas P, Q, dan R?

A. P > Q > R
B. Q > R > P
C. P > R > Q
D. R > P > Q
E. Hubungan ketiganya tidak dapat ditentukan

**Kunci: C — P > R > Q** (1) Jawaban & alasan: C. P = 84, Q = 60, dan R = 72, sehingga P > R > Q; pemeriksaan operasi menguatkannya karena P + Q = 144 sama dengan 2R = 144, artinya R tepat berada di tengah P dan Q. (2) Langkah: 1) Hitung P: 70% × 120 = 0,7 × 120 = 84. 2) Hitung Q: 100 ÷ 5 = 20, lalu 3 × 20 = 60. 3) Hitung R: 0,6 × 120 = 72. 4) Periksa: P + Q = 84 + 60 = 144 dan 2R = 2 × 72 = 144, jadi R adalah rata-rata P dan Q. 5) Urutkan: 84 > 72 > 60, jadi P > R > Q. (3) Trik: bila P + Q = 2R, R pasti terletak di antara P dan Q — cukup tentukan mana yang terbesar antara P dan Q, urutan ketiganya langsung terkunci. (4) Jebakan: mengira R paling kecil karena 0,6 tampak lebih kecil dari 70%, padahal bilangan dasar R (120) lebih besar dari bilangan dasar Q (100) sehingga R = 72 mengungguli Q = 60.

**Jebakan:** Mengira R paling kecil karena 0,6 tampak lebih kecil dari 70%, padahal bilangan dasar R (120) lebih besar dari bilangan dasar Q (100) sehingga R mengungguli Q.

**14.** Diketahui P = 5/8 × 200, Q = 125% dari 100, dan R = 0,6 × 200, dengan semua bilangan bulat positif. Manakah hubungan yang benar antara kuantitas P, Q, dan R?

A. P > Q > R
B. Q > R > P
C. P = Q = R
D. P = Q > R
E. Hubungan ketiganya tidak dapat ditentukan

**Kunci: D — P = Q > R** (1) Jawaban & alasan: D. P = 125, Q = 125, dan R = 120, sehingga P = Q > R; dua representasi yang tampak berbeda ternyata bernilai sama persis. (2) Langkah: 1) Hitung P: 200 ÷ 8 = 25, lalu 5 × 25 = 125. 2) Hitung Q: 125% × 100 = 1,25 × 100 = 125. 3) Hitung R: 0,6 × 200 = 120. 4) Bandingkan: 125 = 125 > 120, jadi P = Q > R. (3) Trik: ubah semua representasi ke nilai yang sama — 5/8 = 0,625 = 62,5% dan 125% dari 100 sama dengan 125 — lalu bandingkan bilangannya, bukan tampilannya. (4) Jebakan: estimasi kasar menyesatkan dua arah — 5/8 dibulatkan ke 60% sehingga P dikira lebih kecil dari Q, dan 125% dikira jauh lebih besar dari 5/8, padahal keduanya tepat 125.

**Jebakan:** Estimasi kasar menyesatkan dua arah — 5/8 dibulatkan ke 60% sehingga P dikira lebih kecil dari Q, padahal keduanya tepat 125.

## Soal — Bagian C: Analisis Tabel (Soal 15–18)

**15.** Tabel berikut menunjukkan penjualan (dalam unit) empat cabang toko selama tiga bulan.

Cabang | September | Oktober | November
Utara | 150 | 180 | 210
Selatan | 160 | 200 | 280
Timur | 90 | 120 | 150
Barat | 130 | 150 | 180

Total penjualan Cabang Selatan selama tiga bulan adalah berapa persen dari total penjualan keempat cabang selama tiga bulan?

A. 24%
B. 26%
C. 30%
D. 31%
E. 32%

**Kunci: E — 32%** (1) Jawaban & alasan: E — 32%. Total penjualan Selatan selama tiga bulan dibagi total penjualan keempat cabang, bukan rata-rata persentase bulanannya. (2) Langkah: 1) Total Selatan = 160 + 200 + 280 = 640. 2) Total Utara = 150 + 180 + 210 = 540; total Timur = 90 + 120 + 150 = 360; total Barat = 130 + 150 + 180 = 460. 3) Total seluruh cabang = 540 + 640 + 360 + 460 = 2.000. 4) 640 ÷ 2.000 × 100% = 32%. (3) Trik: jumlahkan dulu per cabang dan total keseluruhan, baru bagi — persentase "dari total" selalu memakai total sebagai pembagi. (4) Jebakan: merata-ratakan persentase bulanan Selatan (30,2% + 30,8% + 34,1%) ÷ 3 ≈ 31,7% — salah, karena tiap bulan totalnya berbeda sehingga bobotnya tidak sama.

**Jebakan:** Jangan merata-ratakan persentase bulanan — jumlahkan dulu total Selatan (640) dan total seluruh cabang (2.000), baru bagi.

**16.** Tabel berikut menunjukkan nilai ujian lima siswa pada tiga mata pelajaran.

Siswa | Matematika | Bahasa Indonesia | IPA
Andi | 80 | 70 | 90
Budi | 70 | 80 | 85
Citra | 90 | 85 | 80
Dewi | 75 | 90 | 95
Eko | 85 | 75 | 70

Seorang siswa tambahan, Fajar, bergabung dengan nilai Matematika 88, Bahasa Indonesia 76, dan IPA 92. Berapa rata-rata gabungan keenam siswa pada ketiga mata pelajaran itu?

A. 82
B. 82,5
C. 83
D. 81,5
E. 81

**Kunci: A — 82** (1) Jawaban & alasan: A — 82. Rata-rata gabungan memakai total nilai semua siswa dibagi jumlah seluruh nilai, dengan Fajar ikut dihitung. (2) Langkah: 1) Total lima siswa: Andi 80 + 70 + 90 = 240; Budi 70 + 80 + 85 = 235; Citra 90 + 85 + 80 = 255; Dewi 75 + 90 + 95 = 260; Eko 85 + 75 + 70 = 230; jumlahnya 1.220 untuk 15 nilai. 2) Total Fajar = 88 + 76 + 92 = 256. 3) Total gabungan = 1.220 + 256 = 1.476; jumlah nilai = 15 + 3 = 18. 4) 1.476 ÷ 18 = 82. (3) Trik: ubah setiap rata-rata menjadi total dulu (rata-rata × jumlah), jumlahkan totalnya, baru bagi dengan jumlah data yang baru. (4) Jebakan: merata-ratakan rata-rata lama (81,33) dengan rata-rata Fajar (85,33) menjadi 83,33 — salah, karena kelompoknya tidak sama besar; kata "tambahan" berarti jumlah datanya bertambah, bukan sekadar menambah satu rata-rata.

**Jebakan:** Jangan merata-ratakan dua rata-rata — Fajar menambah 3 nilai baru, jadi jumlahkan totalnya (1.476) lalu bagi 18.

**17.** Tabel berikut menunjukkan produksi tiga mesin (dalam unit) selama empat hari. Satu sel masih kosong. Total produksi ketiga mesin selama empat hari adalah 730 unit.

Mesin | Senin | Selasa | Rabu | Kamis
A | 40 | 50 | 60 | 70
B | 50 | 65 | ? | 90
C | 45 | 55 | 65 | 75

Berapakah produksi Mesin B pada hari Rabu?

A. 60 unit
B. 65 unit
C. 70 unit
D. 80 unit
E. 85 unit

**Kunci: B — 65 unit** (1) Jawaban & alasan: B — 65 unit. Sel yang kosong dihitung dari total keseluruhan, bukan ditebak dari pola baris. (2) Langkah: 1) Total Mesin A = 40 + 50 + 60 + 70 = 220. 2) Total Mesin C = 45 + 55 + 65 + 75 = 240. 3) Sel Mesin B yang diketahui = 50 + 65 + 90 = 205. 4) Sel kosong = 730 − (220 + 240 + 205) = 730 − 665 = 65. (3) Trik: bila satu sel kosong dan totalnya diketahui, jumlahkan semua sel yang diketahui lalu kurangkan dari total — jangan menebak pola. (4) Jebakan: melanjutkan pola +15 pada Mesin B (50, 65, 80, 95) lalu menjawab 80 — pola itu runtuh karena hari Kamis Mesin B justru 90, bukan 95; begitu juga tebakan +10 yang menghasilkan 60.

**Jebakan:** Jangan menebak sel kosong dari pola baris — hitung dari total keseluruhan (730) dikurangi semua sel yang diketahui.

**18.** Tabel berikut menunjukkan anggaran (dalam juta rupiah) dan realisasi anggaran empat divisi sebuah kantor.

Divisi | Anggaran | Realisasi
Operasional | 500 | 80%
Pemasaran | 400 | 75%
SDM | 300 | 60%
Teknologi | 200 | 90%

Divisi manakah yang memiliki sisa anggaran TERBESAR?

A. Divisi Operasional
B. Divisi Pemasaran
C. Divisi SDM
D. Divisi Teknologi
E. Divisi Operasional dan Divisi Pemasaran sama-sama terbesar

**Kunci: C — Divisi SDM** (1) Jawaban & alasan: C — Divisi SDM. Sisa anggaran dihitung dari nominal (anggaran × persen sisa), bukan dari persen realisasinya saja. (2) Langkah: 1) Operasional: 500 × (100% − 80%) = 500 × 20% = 100. 2) Pemasaran: 400 × (100% − 75%) = 400 × 25% = 100. 3) SDM: 300 × (100% − 60%) = 300 × 40% = 120. 4) Teknologi: 200 × (100% − 90%) = 200 × 10% = 20. Sisa terbesar = SDM, Rp120 juta. (3) Trik: ubah persen menjadi rupiah dulu untuk tiap divisi, baru bandingkan — persen yang besar belum tentu nominalnya besar. (4) Jebakan: memilih Teknologi karena realisasinya 90% (tertinggi) — padahal sisa nominalnya justru paling kecil, Rp20 juta; atau memilih Operasional karena anggarannya terbesar, padahal sisanya sama dengan Pemasaran (Rp100 juta).

**Jebakan:** Jangan membandingkan persen realisasi — ubah dulu menjadi sisa nominal tiap divisi, karena persen terbesar belum tentu sisa terbesar.

## Soal — Bagian D: Soal Cerita (Soal 19–26)

**19.** Tiga pekerja dapat menyelesaikan sebuah pekerjaan sendiri-sendiri dalam waktu berbeda. Pekerja A selesai dalam 10 hari, pekerja B selesai dalam 15 hari, dan pekerja C selesai dalam 30 hari. Jika ketiganya bekerja bersama-sama dengan laju tiap pekerja tetap, dalam berapa hari pekerjaan itu selesai?

A. 3 hari
B. 4 hari
C. 6 hari
D. 5 hari
E. 7 hari

**Kunci: D — 5 hari** (1) Jawaban & alasan: 5 hari, karena laju gabungan adalah jumlah kebalikan waktu tiap pekerja, yaitu 1/10 + 1/15 + 1/30 = 1/5 pekerjaan per hari, sehingga waktu bersama = 5 hari. (2) Langkah: 1) Terjemahkan ke persamaan laju: laju A = 1/10, laju B = 1/15, laju C = 1/30 pekerjaan per hari. 2) Jumlahkan: 1/10 + 1/15 + 1/30 = 3/30 + 2/30 + 1/30 = 6/30 = 1/5. 3) Waktu bersama = 1 : 1/5 = 5 hari. (3) Trik: kerja bersama selalu dijumlahkan lewat kebalikan waktu (1/t), bukan dengan menjumlah atau merata-rata waktu langsung; samakan penyebut dulu (KPK 30). (4) Jebakan: menjumlah waktu langsung (10 + 15 + 30) atau merata-ratakannya menghasilkan angka yang jauh dari jawaban dan mengabaikan bahwa laju, bukan waktu, yang dijumlahkan.

**Jebakan:** Menjumlah waktu tiap pekerja secara langsung atau merata-ratakannya, padahal yang dijumlahkan adalah laju (kebalikan waktu).

**20.** Jarak kota P ke kota Q adalah 300 km. Sebuah mobil berangkat dari P menuju Q pukul 08.00 dengan kecepatan konstan 60 km/jam. Sebuah mobil lain berangkat dari Q menuju P pukul 08.20 dengan kecepatan konstan 80 km/jam. Pukul berapa kedua mobil itu bertemu?

A. 09.40
B. 10.00
C. 10.05
D. 10.15
E. 10.20

**Kunci: E — 10.20** (1) Jawaban & alasan: pukul 10.20, karena mobil pertama sudah menempuh 20 km saat mobil kedua berangkat, sisa jarak 280 km ditempuh bersama dengan kecepatan gabungan 140 km/jam selama 2 jam. (2) Langkah: 1) Terjemahkan ke persamaan jarak: mobil pertama berangkat 20 menit lebih awal, yaitu 1/3 jam × 60 km/jam = 20 km. 2) Sisa jarak saat mobil kedua berangkat = 300 − 20 = 280 km. 3) Kecepatan bertemu = 60 + 80 = 140 km/jam, waktu = 280 : 140 = 2 jam. 4) Waktu bertemu = 08.20 + 2 jam = 10.20. (3) Trik: ubah dulu keterlambatan 20 menit menjadi jarak yang sudah ditempuh (20 km), baru hitung waktu bertemu dari sisa jarak dengan kecepatan gabungan. (4) Jebakan: mengabaikan keberangkatan yang terlambat 20 menit dan langsung membagi 300 km dengan 140 km/jam, atau lupa mengubah menit menjadi jam sehingga jarak awal salah hitung.

**Jebakan:** Mengabaikan keterlambatan 20 menit dan langsung membagi jarak penuh dengan kecepatan gabungan.

**21.** Harga sebuah jam tangan adalah Rp500.000,00. Harga itu naik 20%, kemudian turun 20% dari harga setelah kenaikan. Berapa harga akhir jam tangan tersebut?

A. Rp480.000,00
B. Rp500.000,00
C. Rp520.000,00
D. Rp600.000,00
E. Rp400.000,00

**Kunci: A — Rp480.000,00** (1) Jawaban & alasan: Rp480.000,00, karena kenaikan 20% dihitung dari Rp500.000,00 menjadi Rp600.000,00, sedangkan penurunan 20% dihitung dari Rp600.000,00 yang lebih besar, sehingga potongannya Rp120.000,00. (2) Langkah: 1) Terjemahkan ke persamaan: harga setelah naik = 500.000 × (1 + 20%) = 500.000 × 1,2 = 600.000. 2) Harga setelah turun = 600.000 × (1 − 20%) = 600.000 × 0,8 = 480.000. (3) Trik: persen kedua selalu dihitung dari bilangan hasil langkah pertama, bukan dari harga awal; naik lalu turun dengan persen yang sama tidak pernah kembali ke harga awal. (4) Jebakan: mengira naik 20% lalu turun 20% saling meniadakan sehingga harga kembali ke Rp500.000,00, atau hanya menghitung satu langkah saja (Rp600.000,00).

**Jebakan:** Mengira kenaikan dan penurunan dengan persen yang sama saling meniadakan sehingga harga kembali ke harga awal.

**22.** Seseorang menabung Rp2.400.000,00 di bank dengan bunga sederhana 12% per tahun. Berapa jumlah tabungannya setelah 9 bulan?

A. Rp2.592.000,00
B. Rp2.616.000,00
C. Rp2.688.000,00
D. Rp2.400.000,00
E. Rp2.880.000,00

**Kunci: B — Rp2.616.000,00** (1) Jawaban & alasan: Rp2.616.000,00, karena bunga 9 bulan adalah 12% × 9/12 dari modal, yaitu Rp216.000,00, sehingga total tabungan = Rp2.400.000,00 + Rp216.000,00. (2) Langkah: 1) Terjemahkan ke persamaan: bunga = modal × suku bunga × waktu = 2.400.000 × 12% × 9/12. 2) Hitung: 12% × 9/12 = 9%, dan 2.400.000 × 9% = 216.000. 3) Jumlah tabungan = 2.400.000 + 216.000 = 2.616.000. (3) Trik: ubah 9 bulan menjadi pecahan tahun (9/12 = 3/4) sebelum mengalikan; 12% × 3/4 = 9% sehingga hitungannya menjadi perkalian sederhana. (4) Jebakan: memakai bunga setahun penuh (12%) karena lupa mengubah 9 bulan menjadi 3/4 tahun, atau memakai 8 bulan sehingga bunga hanya Rp192.000,00.

**Jebakan:** Memakai bunga setahun penuh karena lupa mengubah 9 bulan menjadi 3/4 tahun.

**23.** Sebuah wadah berisi 40 liter larutan garam berkonsentrasi 10%. Berapa liter larutan garam berkonsentrasi 40% yang harus ditambahkan agar konsentrasi campuran menjadi 25%?

A. 20 liter
B. 30 liter
C. 40 liter
D. 50 liter
E. 60 liter

**Kunci: C — 40 liter** (1) Jawaban & alasan: 40 liter, karena jumlah garam setelah pencampuran harus 25% dari volume total, dan persamaan aligasi menghasilkan volume larutan 40% sebesar 40 liter. (2) Langkah: 1) Terjemahkan ke persamaan: misalkan volume larutan 40% = x liter; garam awal = 40 × 10% = 4 liter. 2) Garam total = 4 + 0,4x; volume total = 40 + x; konsentrasi 25% berarti (4 + 0,4x) : (40 + x) = 0,25. 3) Selesaikan: 4 + 0,4x = 10 + 0,25x, sehingga 0,15x = 6 dan x = 40. 4) Uji balik: (4 + 16) : 80 = 20 : 80 = 25%. (3) Trik: tulis persamaan dari jumlah zat terlarut (garam), bukan dari persennya saja; uji balik dengan menghitung konsentrasi campuran dari jawaban. (4) Jebakan: merata-rata persen secara langsung (10% + 40%) : 2 = 25% lalu menyimpulkan volumenya harus sama tanpa persamaan, atau lupa bahwa volume total ikut bertambah.

**Jebakan:** Merata-rata persen secara langsung tanpa persamaan jumlah zat terlarut, atau lupa bahwa volume total ikut bertambah.

**24.** Jumlah umur tiga bersaudara, Andi, Budi, dan Candra, adalah 62 tahun. Budi 4 tahun lebih tua dari Andi, sedangkan Candra 6 tahun lebih tua dari Budi. Berapa umur Candra?

A. 20 tahun
B. 22 tahun
C. 24 tahun
D. 26 tahun
E. 28 tahun

**Kunci: D — 26 tahun** (1) Jawaban & alasan: 26 tahun, karena dengan memisalkan umur Andi = x, diperoleh Budi = x + 4 dan Candra = x + 10, sehingga 3x + 14 = 62 dan x = 16, jadi umur Candra = 26 tahun. (2) Langkah: 1) Terjemahkan ke persamaan: Andi = x, Budi = x + 4, Candra = (x + 4) + 6 = x + 10. 2) Jumlah: x + (x + 4) + (x + 10) = 62, sehingga 3x + 14 = 62. 3) Selesaikan: 3x = 48, x = 16. 4) Umur Candra = 16 + 10 = 26 tahun. 5) Uji balik: 16 + 20 + 26 = 62. (3) Trik: nyatakan semua umur dalam satu variabel (umur yang termuda) agar terbentuk satu persamaan linear; uji balik dengan menjumlahkan ketiga umur. (4) Jebakan: menghitung selisih Candra terhadap Andi sebagai 6 tahun (bukan 10 tahun), atau menjawab umur Budi (20 tahun) karena berhenti di tengah perhitungan.

**Jebakan:** Menghitung selisih Candra terhadap Andi sebagai 6 tahun, padahal selisih bertingkatnya 4 + 6 = 10 tahun.

**25.** Pada sebuah peta berskala 1 : 250.000, jarak dua kota adalah 12 cm. Berapa jarak sebenarnya kedua kota itu?

A. 12 km
B. 18 km
C. 24 km
D. 25 km
E. 30 km

**Kunci: E — 30 km** (1) Jawaban & alasan: 30 km, karena jarak sebenarnya = 12 cm × 250.000 = 3.000.000 cm, dan 3.000.000 cm = 30 km. (2) Langkah: 1) Terjemahkan ke persamaan: jarak sebenarnya = jarak pada peta × penyebut skala = 12 × 250.000 cm. 2) Hitung: 12 × 250.000 = 3.000.000 cm. 3) Konversi satuan: 1 km = 100.000 cm, sehingga 3.000.000 : 100.000 = 30 km. (3) Trik: kalikan dulu dalam cm, baru ubah ke km dengan membagi 100.000 (lima nol); menghafal 1 km = 100.000 cm mempercepat konversi. (4) Jebakan: lupa mengonversi cm ke km sehingga menjawab 3.000.000, atau salah membagi dengan 1.000 (meter) sehingga memperoleh 3.000 km.

**Jebakan:** Lupa mengonversi cm ke km, atau salah membagi dengan 1.000 sehingga satuan meter tertukar dengan kilometer.

**26.** Seorang pedagang membeli 40 kg beras dengan harga Rp8.000,00 per kg dan membayar ongkos angkut tambahan Rp80.000,00. Seluruh beras itu dijual dengan harga Rp12.500,00 per kg. Berapa persen keuntungan pedagang itu terhadap modal totalnya?

A. 25%
B. 20%
C. 31,25%
D. 56,25%
E. 12,5%

**Kunci: A — 25%** (1) Jawaban & alasan: 25%, karena modal total = Rp320.000,00 + Rp80.000,00 = Rp400.000,00, hasil penjualan = Rp500.000,00, untung = Rp100.000,00, dan 100.000 : 400.000 = 25%. (2) Langkah: 1) Terjemahkan ke persamaan: harga beli = 40 × 8.000 = 320.000; modal total = 320.000 + 80.000 = 400.000. 2) Hasil penjualan = 40 × 12.500 = 500.000. 3) Untung = 500.000 − 400.000 = 100.000. 4) Persen untung = 100.000 : 400.000 × 100% = 25%. (3) Trik: kata 'tambahan' menandakan ongkos angkut wajib masuk ke modal total sebelum menghitung persen; persen untung selalu dibandingkan dengan modal, bukan dengan harga jual. (4) Jebakan: menghitung persen terhadap harga beli saja (Rp320.000,00) sehingga memperoleh 31,25%, atau mengabaikan ongkos angkut sehingga untung dihitung Rp180.000,00 (56,25%).

**Jebakan:** Mengabaikan ongkos angkut tambahan sehingga modal dihitung hanya Rp320.000,00 dan persen untung menjadi salah.

## Soal — Bagian E: Hitung Urutan (Soal 27–28)

**27.** Di sebuah antrean loket, Andi berada di urutan ke-12 dari depan dan ke-15 dari belakang. Tiga orang yang berada di depan Andi keluar dari antrean, lalu dua orang baru masuk antrean di belakang Andi. Berapa banyak orang dalam antrean itu sekarang?

A. 23 orang
B. 25 orang
C. 26 orang
D. 27 orang
E. 28 orang

**Kunci: B — 25 orang** (1) Jawaban & alasan: B — 25 orang, karena jumlah awal 26 orang berkurang 3 lalu bertambah 2. (2) Langkah: 1) Jumlah awal = 12 + 15 − 1 = 26 orang; angka 1 dikurangkan karena Andi terhitung dua kali, sekali dari depan dan sekali dari belakang. 2) Tiga orang di depan Andi keluar: 26 − 3 = 23 orang; Andi kini urutan ke-9 dari depan dan tetap ke-15 dari belakang. 3) Dua orang baru masuk di belakang Andi: 23 + 2 = 25 orang; posisi Andi dari depan tetap ke-9, dari belakang menjadi ke-17. (3) Trik: jumlah orang dalam antrean = posisi dari depan + posisi dari belakang − 1; perubahan di depan Andi tidak mengubah posisinya dari belakang, dan sebaliknya. (4) Jebakan: menjumlah 12 + 15 = 27 tanpa mengurangkan Andi yang terhitung dua kali, atau menghitung orang yang keluar dari kedua arah sekaligus.

**Jebakan:** Menjumlah 12 + 15 = 27 tanpa mengurangkan Andi yang terhitung dua kali dari depan dan dari belakang.

**28.** Sinta duduk di sebuah deretan kursi rapat. Kursi Sinta adalah kursi nomor 8 dari kiri dan nomor 11 dari kanan. Empat kursi di ujung kanan deretan itu kemudian dicopot dan dikeluarkan dari ruangan sehingga tidak lagi dihitung sebagai kursi. Berapa nomor kursi Sinta dari kanan sekarang?

A. 5
B. 6
C. 7
D. 8
E. 11

**Kunci: C — 7** (1) Jawaban & alasan: C — kursi Sinta kini nomor 7 dari kanan, karena empat kursi di kanannya dicopot. (2) Langkah: 1) Jumlah kursi semula = 8 + 11 − 1 = 18 kursi; angka 1 dikurangkan karena kursi Sinta terhitung dua kali. 2) Empat kursi ujung kanan dicopot dan tidak dihitung lagi: tersisa 18 − 4 = 14 kursi. 3) Posisi Sinta dari kanan berkurang sebanyak kursi yang dicopot di kanannya: 11 − 4 = 7; posisinya dari kiri tetap nomor 8. (3) Trik: bila kursi dicopot di satu sisi, posisi dari sisi itu berkurang sebanyak kursi yang dicopot, sedangkan posisi dari sisi berlawanan tidak berubah. (4) Jebakan: menjawab 11 karena memakai posisi awal tanpa mengurangkan kursi yang dicopot, atau menjawab 8 karena tertukar dengan posisi dari kiri.

**Jebakan:** Menjawab 11 karena memakai posisi awal dari kanan tanpa mengurangkan empat kursi yang dicopot.

## Soal — Bagian F: Hitung Rute (Soal 29–30)

**29.** Sebuah denah jalan berbentuk petak dengan 4 langkah ke kanan dan 3 langkah ke bawah dari titik A di sudut kiri atas ke titik B di sudut kanan bawah. Setiap perjalanan dari A ke B hanya boleh bergerak ke kanan atau ke bawah. Satu ruas jalan mendatar ditutup untuk perbaikan: ruas pada garis persimpangan kedua dari atas, antara garis tegak ketiga dan keempat dari kiri. Berapa banyak rute berbeda dari A ke B yang tidak melewati ruas yang ditutup itu?

A. 20 rute
B. 23 rute
C. 24 rute
D. 26 rute
E. 35 rute

**Kunci: D — 26 rute** (1) Jawaban & alasan: D — 26 rute, yaitu 35 rute tanpa penutupan dikurangi 9 rute yang melewati ruas tertutup. (2) Langkah: 1) Tanpa penutupan, perjalanan dari A ke B terdiri atas 7 langkah (4 ke kanan, 3 ke bawah); banyak rutenya = C(7,3) = 35. 2) Beri koordinat pada persimpangan, A = (0,0) dan B = (4,3); ruas yang ditutup menghubungkan (2,1) ke (3,1). 3) Rute dari A ke (2,1) memakai 2 langkah ke kanan dan 1 ke bawah: C(3,1) = 3 rute. 4) Rute dari (3,1) ke B memakai 1 langkah ke kanan dan 2 ke bawah: C(3,1) = 3 rute; jadi rute yang melewati ruas tertutup = 3 × 3 = 9 rute. 5) Rute yang sah = 35 − 9 = 26 rute. (3) Trik: hitung semua rute dengan kombinasi, lalu kurangkan rute yang melewati ruas tertutup yang dihitung sebagai perkalian dua segmen perjalanan. (4) Jebakan: menjawab 35 karena mengabaikan ruas yang ditutup, atau menghitung rute lewat ruas tertutup sebagai rute yang sah.

**Jebakan:** Menjawab 35 karena menghitung semua rute dari A ke B tanpa mengurangkan rute yang melewati ruas jalan yang ditutup.

**30.** Seorang kurir harus mengunjungi lima kota — K, L, M, N, dan O — masing-masing tepat satu kali dalam satu perjalanan. Kota M harus dikunjungi tepat sebelum kota N, tanpa kota lain di antaranya. Berapa banyak urutan kunjungan berbeda yang mungkin?

A. 10 urutan
B. 12 urutan
C. 20 urutan
D. 60 urutan
E. 24 urutan

**Kunci: E — 24 urutan** (1) Jawaban & alasan: E — 24 urutan, karena pasangan M–N yang berurutan dihitung sebagai satu blok sehingga tersisa 4 satuan yang disusun. (2) Langkah: 1) Satukan M dan N menjadi satu blok (M–N) karena M harus tepat sebelum N tanpa kota lain di antaranya; satuan yang disusun kini adalah blok M–N, K, L, dan O, yaitu 4 satuan. 2) Banyak susunan 4 satuan = 4! = 4 × 3 × 2 × 1 = 24. 3) Di dalam blok tidak ada variasi tambahan karena urutan M lalu N sudah ditetapkan, sehingga totalnya tetap 24 urutan. (3) Trik: syarat dua objek berurutan selalu diselesaikan dengan cara blok: gabungkan keduanya menjadi satu satuan, lalu faktorialkan banyak satuan. (4) Jebakan: menjawab 60 karena menghitung semua susunan dengan syarat M sebelum N di mana saja (5! ÷ 2), padahal syaratnya M tepat sebelum N tanpa jeda.

**Jebakan:** Menjawab 60 karena memakai syarat M sebelum N di mana saja (5! ÷ 2), padahal M harus tepat sebelum N tanpa kota lain di antaranya.

## Distribusi kunci (terverifikasi sebelum diterbitkan)
A6/B6/C6/D6/E6 (tiap huruf 20%); maks 0 soal berurutan dengan kunci sama (urutan kunci A–E berulang). Audit kunci buta Mommy 30/30: semua cocok langsung, 0 selisih.

## Setelah mengerjakan
Kirim jawaban lewat aplikasi (klik). Soal yang salah diulang Sabtu, 5 Des 2026.