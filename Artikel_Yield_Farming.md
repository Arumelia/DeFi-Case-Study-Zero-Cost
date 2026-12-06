**Yield Farming Explained: Economic Revenue vs Token Incentives**
## Memahami Sumber Imbal Hasil dan Risiko dalam Decentralized Finance

**Mini Project Kelompok 1 | Tugas 8 Teknologi Blockchain | Kelas 7E**

### 1. Pendahuluan

Perkembangan Decentralized Finance (DeFi) menghadirkan berbagai layanan keuangan yang berjalan menggunakan teknologi blockchain dan smart contract. Salah satu aktivitas yang dikenal dalam ekosistem tersebut adalah *yield farming*. Aktivitas ini memungkinkan pengguna menyediakan likuiditas pada protokol DeFi untuk memperoleh imbal hasil berupa biaya transaksi maupun token reward.

Namun, angka imbal hasil yang ditampilkan oleh suatu protokol tidak selalu mencerminkan pendapatan ekonomi yang benar-benar dihasilkan dari aktivitas pengguna. Sebagian imbal hasil dapat berasal dari token insentif yang dibagikan oleh protokol. Kondisi tersebut membuat angka Annual Percentage Yield (APY) yang tinggi belum tentu menunjukkan keuntungan yang kuat dan berkelanjutan.

Oleh karena itu, pembahasan yield farming perlu memperhatikan sumber imbal hasil, perubahan harga token reward, serta risiko yang mungkin timbul. Artikel ini membahas ketiga aspek tersebut melalui simulasi Python menggunakan parameter virtual, tanpa melakukan transaksi atau investasi menggunakan aset kripto nyata.

### 2. Memahami Mekanisme Yield Farming

Yield farming merupakan aktivitas penyediaan likuiditas atau penempatan aset pada protokol DeFi untuk memperoleh imbal hasil sesuai mekanisme yang diterapkan protokol tersebut.

Salah satu bentuk penerapannya terdapat pada *liquidity pool*, yaitu kumpulan aset kripto yang tersedia dalam suatu smart contract untuk mendukung aktivitas seperti pertukaran token. Pengguna yang menyediakan aset disebut *liquidity provider* (LP). Sebagai imbalan atas kontribusinya, LP dapat memperoleh bagian dari biaya transaksi dan, pada protokol tertentu, token insentif.

Dalam mekanisme tertentu, penyedia likuiditas juga menerima *LP token* sebagai representasi kepemilikan atau bagian kontribusinya terhadap pool. LP token dapat digunakan sesuai ketentuan protokol untuk membuktikan posisi likuiditas atau mengakses mekanisme reward.

Meskipun demikian, penyediaan likuiditas tidak bebas risiko. Perubahan harga aset, penurunan likuiditas, biaya transaksi, dan kerentanan smart contract dapat memengaruhi hasil yang diterima pengguna.

### 3. Dari Mana Imbal Hasil Berasal?

Dalam studi kasus ini, sumber return dibedakan menjadi tiga komponen.

| Komponen | Pengertian | Contoh | Karakteristik |
|---|---|---|---|
| Economic revenue | Pendapatan yang berasal dari aktivitas ekonomi pengguna protokol | Trading fee dan bunga peminjam | Bergantung pada aktivitas serta permintaan nyata |
| Token incentives | Token yang dialokasikan atau diterbitkan untuk mendorong partisipasi pengguna | Reward token bagi liquidity provider | Dapat bersifat sementara dan menimbulkan dilusi |
| Speculative price appreciation | Perubahan nilai reward akibat pergerakan harga token di pasar | Harga token reward meningkat atau menurun | Tidak dapat diandalkan karena harga dapat berubah |

Ketiga komponen tersebut memiliki karakteristik berbeda. *Economic revenue* berasal dari aktivitas ekonomi yang menggunakan layanan protokol. Sebaliknya, *token incentives* merupakan pemberian token untuk mendorong partisipasi. Sementara itu, *speculative price appreciation* menggambarkan perubahan nilai token akibat pergerakan harga pasar.

Dengan demikian, token reward yang diterima pengguna tidak otomatis menjadi pendapatan tunai yang stabil. Nilainya tetap dipengaruhi oleh harga pasar, likuiditas, serta kemampuan pengguna untuk menukarkannya.

### 4. Metode dan Parameter Simulasi

Untuk memahami perbedaan sumber imbal hasil, kelompok melakukan simulasi menggunakan Python dengan bantuan pustaka Pandas dan Matplotlib. Simulasi ini menggunakan modal virtual sebesar USD 1.000 dan tidak melibatkan aset kripto nyata.

Parameter yang digunakan adalah sebagai berikut.

| Parameter | Nilai |
|---|---:|
| Modal virtual | USD 1.000 |
| APR economic revenue | 4% |
| APR token incentives | 25% |
| Skenario perubahan harga token | -70%, -30%, 0%, +50% |
| Modal nyata | Rp0 |

Perhitungan dilakukan melalui beberapa rumus berikut.

**Economic revenue**

Economic revenue = Modal virtual × APR economic

**Nilai awal token incentives**

Nilai awal insentif = Modal virtual × APR insentif

**Perubahan nilai token reward**

Perubahan nilai = Nilai awal insentif × Persentase perubahan harga

**Total return simulasi**

Total return = Economic revenue + Nilai awal insentif + Perubahan nilai token reward

Parameter tersebut digunakan untuk melihat seberapa besar perubahan harga token reward memengaruhi total return dalam beberapa kondisi pasar.

### 5. Hasil Simulasi dan Pembahasan

Berdasarkan parameter yang digunakan, economic revenue menghasilkan USD 40, sedangkan nilai awal token incentives mencapai USD 250. Selanjutnya, perubahan harga token reward diuji melalui empat skenario.

| Skenario | Economic revenue | Nilai awal insentif | Perubahan harga | Total return | Return (%) |
|---|---:|---:|---:|---:|---:|
| Bear (-70%) | USD 40 | USD 250 | -USD 175 | USD 115 | 11,5% |
| Turun (-30%) | USD 40 | USD 250 | -USD 75 | USD 215 | 21,5% |
| Datar (0%) | USD 40 | USD 250 | USD 0 | USD 290 | 29,0% |
| Naik (+50%) | USD 40 | USD 250 | USD 125 | USD 415 | 41,5% |

Hasil simulasi memperlihatkan bahwa perubahan harga token reward memiliki pengaruh terhadap total return. Pada skenario Bear (-70%), nilai awal insentif sebesar USD 250 mengalami penurunan sebesar USD 175. Nilai insentif yang tersisa menjadi USD 75. Setelah ditambahkan economic revenue sebesar USD 40, total return simulasi menjadi USD 115 atau 11,5%.

Sebaliknya, ketika harga token reward meningkat sebesar 50%, perubahan nilai insentif menghasilkan tambahan USD 125. Total return pada skenario tersebut mencapai USD 415 atau 41,5%.

Hal ini menunjukkan bahwa kenaikan maupun penurunan harga token dapat memengaruhi nilai akhir reward. Oleh karena itu, tingginya imbal hasil nominal perlu dianalisis lebih lanjut dengan memperhatikan komponen yang membentuknya.

### 6. Seberapa Besar Porsi Economic Revenue?

Berdasarkan parameter simulasi, APR economic revenue sebesar 4% dan APR token incentives sebesar 25%. Dengan demikian, total yield nominal sebelum perubahan harga token adalah 29%.

Perhitungan porsi economic revenue dilakukan menggunakan rumus:

\[
\frac{4}{4+25}\times100\%=13{,}79\%
\]

Hasil tersebut menunjukkan bahwa economic revenue hanya menyumbang sekitar 13,79% dari yield nominal. Sementara itu, sekitar 86,21% berasal dari token incentives.

Komposisi ini memperlihatkan bahwa return pada parameter simulasi lebih banyak bergantung pada insentif token dibandingkan pendapatan ekonomi dari aktivitas pengguna. Ketergantungan tersebut perlu diperhatikan karena insentif dapat berubah, dikurangi, atau dihentikan oleh protokol.

Apabila token incentives dihentikan, komponen yang tersisa dalam simulasi hanya economic revenue sebesar 4%, yaitu USD 40 dari modal virtual USD 1.000. Nilai tersebut belum memperhitungkan biaya transaksi dan risiko lainnya.

### 7. Risiko dalam Yield Farming

Yield farming memiliki sejumlah risiko yang perlu dipahami sebelum pengguna menyediakan likuiditas pada suatu protokol.

| Risiko | Penjelasan | Mitigasi |
|---|---|---|
| Volatilitas token reward | Penurunan harga dapat mengurangi nilai insentif yang diterima | Jangan menilai protokol hanya dari APY nominal |
| Inflasi dan dilusi token | Emisi token yang tinggi dapat meningkatkan pasokan dan menekan nilai token | Periksa tokenomics dan jadwal distribusi token |
| Impermanent loss | Perubahan rasio harga aset dalam liquidity pool dapat membuat nilai posisi LP lebih rendah dibandingkan strategi HODL | Pelajari dan simulasikan perubahan harga sebelum menyediakan likuiditas |
| Bug smart contract | Kesalahan kode atau eksploitasi dapat menyebabkan aset hilang atau terkunci | Periksa audit dan riwayat keamanan protokol |
| Phishing dan wallet drain | Situs atau transaksi palsu dapat digunakan untuk mencuri akses maupun aset wallet | Verifikasi domain dan jangan menyetujui transaksi yang tidak dipahami |
| Depeg dan likuiditas rendah | Penurunan kestabilan harga aset atau rendahnya likuiditas dapat menyulitkan pengguna keluar dari posisi | Periksa mekanisme aset dan kondisi likuiditas |

Pemeriksaan keamanan tetap diperlukan meskipun suatu protokol telah menjalani audit. Audit bukan jaminan bahwa smart contract sepenuhnya bebas dari kerentanan. Pengguna juga perlu memahami biaya jaringan, mekanisme penarikan, serta persyaratan transaksi sebelum berinteraksi dengan protokol.

### 8. Hubungan dengan Peluang Blockchain Tanpa Modal

Selain mempelajari yield farming, kelompok juga mengidentifikasi peluang pengembangan keterampilan blockchain yang dapat dilakukan tanpa menggunakan modal nyata.

Beberapa bentuk kegiatan yang relevan antara lain mengikuti materi pembelajaran gratis, membaca laporan audit smart contract, serta berkontribusi pada dokumentasi open-source.

Contohnya adalah Cyfrin Updraft untuk mempelajari dasar blockchain dan Solidity, Code4rena untuk membaca laporan audit publik, serta Ethereum.org untuk mempelajari dan berkontribusi pada dokumentasi ekosistem Ethereum.

Peluang tersebut memiliki karakteristik yang berbeda dengan yield farming. Hasil yang diperoleh tidak selalu berupa uang. Manfaatnya dapat berupa peningkatan keterampilan, pengalaman, dokumentasi hasil belajar, dan portofolio. Apabila suatu program menawarkan hadiah, peserta tetap harus memeriksa persyaratan, kelayakan, dan ketentuan pembayarannya. Reward tidak dapat dianggap sebagai pendapatan yang pasti.

### 9. Kesimpulan

Berdasarkan simulasi yang dilakukan, yield farming tidak cukup dinilai hanya melalui angka APY atau return nominal. Sumber imbal hasil perlu dipisahkan untuk mengetahui bagian yang berasal dari aktivitas ekonomi pengguna, token insentif, dan perubahan harga token reward.

Pada parameter simulasi kelompok, economic revenue hanya menyumbang sekitar 13,79% dari yield nominal, sedangkan token incentives menyumbang sekitar 86,21%. Ketika harga token reward turun sebesar 70%, total return simulasi menjadi USD 115 atau 11,5%. Jika insentif token dihentikan, return yang tersisa hanya sebesar 4% sebelum memperhitungkan biaya dan risiko.

Dengan demikian, keberlanjutan yield farming perlu dianalisis melalui sumber pendapatan, tokenomics, volatilitas harga, impermanent loss, likuiditas, biaya transaksi, dan keamanan smart contract. Simulasi ini memberikan gambaran bahwa angka imbal hasil yang tinggi belum tentu berasal dari pendapatan ekonomi yang kuat.

### 10. Keterbatasan Simulasi

Simulasi ini menggunakan parameter virtual yang ditentukan untuk kebutuhan pembelajaran, bukan data transaksi dari protokol DeFi tertentu. Perhitungan juga belum memasukkan gas fee, slippage, pajak, impermanent loss, kerugian modal, perubahan volume transaksi, maupun eksploitasi smart contract.

Oleh sebab itu, hasil simulasi tidak dapat digunakan sebagai prediksi keuntungan atau rekomendasi investasi. Hasilnya hanya menggambarkan hubungan antara economic revenue, token incentives, dan perubahan harga token berdasarkan asumsi yang telah ditentukan.

### Referensi dan Sumber Pembelajaran

1. Cyfrin Updraft. Materi pembelajaran Blockchain dan Solidity. https://updraft.cyfrin.io/courses
2. Code4rena. Dokumentasi kompetisi dan laporan audit smart contract. https://docs.code4rena.com/competitions
3. Ethereum.org. Dokumentasi dan kontribusi open-source Ethereum. https://github.com/ethereum/ethereum-org-website/contribute

---

**Catatan publikasi:** Artikel ini disusun berdasarkan simulasi virtual kelompok. Sebelum dipublikasikan, lengkapi identitas anggota, periksa kembali tautan sumber, dan sesuaikan isi dengan hasil akhir notebook kelompok.
