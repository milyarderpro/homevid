# Audit hasil generate

## Cara memeriksa

Gunakan klip generate mentah, gambar acuan sesuai mode, prompt yang benar-benar digunakan, dan rencana yang disetujui jika tersedia. Bedakan klip mentah dengan klip yang sudah di-reverse sebelum menilai arah atau tempo.

Pada mode dua shot, bandingkan frame pertama dengan gambar 1 dan frame terakhir dengan gambar 2 untuk komposisi, perspektif, dan identitas. Periksa frame asli di kedua sisi cut. Nilai kriteria berikut secara terpisah.

- **Ketepatan waktu cut.** Catat jumlah cut, waktu target, dan waktu aktual dari frame pertama Shot 2 jika timestamp tersedia. Hitung selisih frame jika laju frame mendukung.
- **Identitas ruang pada cut.** Cocokkan ruang sebelum cut dengan Start Frame dan ruang segera setelah cut dengan End Frame. Periksa apakah objek atau struktur khas ruang pertama muncul setelah cut, dengan memperhitungkan elemen yang memang dimiliki kedua ruang.
- **Kontinuitas arsitektur.** Ikuti bentuk dinding, posisi bukaan, material, dan hubungan struktur dari frame pertama OUT sampai End Frame. Periksa juga saat struktur mulai masuk frame untuk membedakan pengungkapan melalui gerak kamera dari transformasi struktur.
- **Gerak kamera dan audio.** Periksa skala untuk dolly, perspektif dan paralaks relatif terhadap jangkar untuk orbit, serta putaran arah pandang untuk pan. Catat arah dan waktu mulai komponen simultan. Periksa audio bila diminta dan laporkan batas pemeriksaannya.

Laporkan target, hasil, dan status per kriteria sebagai **sesuai**, **meleset**, atau **belum terverifikasi**. Kaitkan hasil dengan prompt, gambar, dan setelan yang diketahui. Catat penerimaan visual pengguna secara terpisah dari ketepatan identitas ruang, gerak, waktu, dan kontinuitas arsitektur. Simpan deviasi yang diamati meskipun pengguna menerima hasilnya. Arahkan revisi pada bagian yang masih memerlukan perbaikan. Gunakan jumlah frame yang benar-benar diperiksa saat menjelaskan metode audit.

Untuk memeriksa gerakan, gunakan contact sheet sekitar 6–12 frame per shot sebagai gambaran lintasan, lalu periksa interval atau frame tambahan pada bagian yang dicurigai. Jangan menyimpulkan seluruh lintasan dari dua gambar saja.

Bedakan orbit, pan, dan truck melalui perubahan perspektif, occlusion, posisi subjek, serta hubungan foreground/background. Bila alat dan bahan memungkinkan, tambahkan pengukuran per interval sekitar 0,5 detik: skala objek yang sama, perpindahan horizontal/vertikal, dan selisih paralaks relatif `Δparallax = fg_dx − bg_dx`. Catat objek acuan dan metode bila melaporkan angka.

Pengukuran membantu pemeriksaan visual; satu angka optical flow global atau skala tidak cukup untuk memastikan jenis gerakan. Tafsirkan besaran pengukuran berdasarkan adegan dan rentang frame yang diperiksa. Jangan mengklaim telah menghitung metrik tanpa benar-benar melakukannya.

Pisahkan laporan menjadi:

- **Gejala terlihat:** apa yang benar-benar tampak, beserta waktu jika dapat diperiksa.
- **Temuan bahan:** frasa prompt, objek gambar, atau setting yang benar-benar tersedia.
- **Dugaan penyebab:** hubungan yang masih perlu dibedakan dari fakta pengamatan.
- **Perbaikan:** bagian instruksi paling relevan untuk diubah.

Jika timestamp tidak dapat diperiksa, gunakan penanda awal/setelah orbit/menjelang akhir. Jangan mengarang waktu, sudut aktual, hasil pemeriksaan frame, atau kualitas audio yang belum didengarkan.

## Satu take dengan dua frame dan hasil sambungan

Bandingkan frame pertama dan terakhir masing-masing dengan gambar acuan. Nilai tinggi, perspektif, skala, dan identitas ruang. Periksa beberapa frame saat mendekati, melewati, dan meninggalkan pintu untuk mengenali cut, kusen yang berubah bentuk, atau ruang yang tiba-tiba berganti. Laporkan kecocokan awal, kecocokan akhir, dan kontinuitas secara terpisah. Pertahankan gerak yang berhasil bila hanya endpoint meleset.

Untuk dugaan orbit terbalik, periksa klip mentah. Ikuti perpindahan kamera terhadap jangkar, bagian fasad yang menyempit atau tersingkap, dan paralaks. Betulkan petunjuk arah yang meleset dan sebut sudut aktual hanya bila terukur. Untuk beberapa klip, periksa juga [sambungan dalam urutan edit](chained-continuous-take.md#periksa-titik-sambung).

## Matriks revisi bersyarat

Gunakan tabel hanya ketika gejalanya muncul. Jangan menerapkannya sebagai daftar larangan untuk mengubah baseline yang sudah berhasil.

| Gejala | Yang diperiksa | Revisi minimum yang relevan |
| :--- | :--- | :--- |
| Perangkat muncul di dalam shot | Periksa frame yang menampilkan perangkat serta cara subjek gerak disebut dalam prompt. | Untuk interior, nyatakan gerak fisik sudut pandang dan bahwa peralatan tetap di luar frame. Pertahankan jalur dan framing yang disetujui. |
| Naik-turun sulit terbaca | Bandingkan awal, puncak, dan akhir penurunan. Ikuti pagar loft terhadap latar serta permukaan furnitur yang tersingkap. Pergeseran vertikal di layar saja juga bisa terjadi akibat tilt. Periksa perubahan perspektif dan apakah penanda tinggi benar-benar tercapai. | Perjelas penanda ketinggian, alokasi waktu untuk naik, dan tinggi awal fase turun sambil maju. Untuk pedestal murni, tegaskan posisi horizontal dan panjang fokus tetap. |
| Hard cut tak terencana atau lompatan perspektif di dalam shot | Ikuti urutan pemeriksaan setelah tabel untuk melacak letak cut, format naratif, dan sambungan gerak. | Perbaiki sambungan fisik pada fase yang terdampak. Pertahankan mekanisme yang sudah sesuai serta batas cut yang direncanakan pada mode dua shot.  |
| Mode dua shot · cut hilang atau berubah menjadi transisi bertahap | Frame di batas shot, peran kedua gambar, dan kejelasan framing terakhir shot 1 serta pembuka shot 2. | Tempatkan satu hard cut pada waktu yang disepakati. Nyatakan komposisi akhir area pertama dan komposisi dekat area kedua di kedua sisi cut. Ikat deskripsi ruang pada gambar acuan masing-masing. |
| Mode dua shot · pencampuran identitas ruang (Cross-Room Contamination) | Cocokkan frame terakhir IN dan frame pertama OUT dengan gambar masing-masing. Telusuri elemen khas ruang pertama yang muncul di OUT, perubahan bentuk, material, atau fungsinya, dan konsistensi struktur hingga End Frame. Periksa kecukupan acuan pembuka ruang kedua. | Tegaskan hard cut langsung ke ruang kedua sesuai [panduan IN–OUT](in-out.md). Gunakan acuan khas ruang kedua sejak pembuka. Jika elemen khas ruang pertama terbawa, tulis secara spesifik bahwa elemen itu hanya berada di Shot 1. Bila strukturnya juga berubah selama OUT, terapkan pengungkapan dan geometri tetap pada baris arsitektur. Pertahankan redaksi shot yang diterima serta mekanisme, arah, sudut, tempo, dan lensa yang sudah sesuai. |
| Mode dua shot · pan OUT meleset atau terlambat mulai | Bandingkan arah pandang di frame pertama setelah cut dengan End Frame. Cek kapan dolly dan pan mulai dan gunakan perspektif bidang ruang untuk menilai putaran. | Perjelas objek yang dihadapi segera setelah cut dan tujuan arah pandang. Gunakan arah pan yang didukung kedua sudut. Jika pilihan yang disetujui perlu arah lain, ajukan framing pembuka yang sesuai. Nyatakan mulai bersama sejak frame pertama shot jika itulah gerak yang dipilih. |
| Mode dua shot · skala framing meleset | Bandingkan ukuran tampak bagian objek yang sama di awal dan akhir interval. Periksa apakah prompt merujuk pada ukuran di frame atau jarak fisik. | Jelaskan target skala lewat objek, ukuran tampak, dan interval pembanding. Pertahankan arah gerak dan tempo sesuai pilihan. |
| Mode dua shot · salah satu frame ujung meleset | Penempatan kedua gambar di kontrol Frames to Video, urutan input, dan arah menuju framing akhir. | Betulkan pengikatan Start/End dan tegaskan framing yang sesuai pada ujung klip. |
| Mode dua shot · OUT bergerak maju atau berhenti sebelum wide | Orientasi framing dekat setelah cut, perubahan skala subjek, dan jalur ke gambar kedua. | Tulis gerak mundur langsung dari fokus dekat sampai gambar 2. Sebut penanda visual yang terbuka ketika kamera menjauh. |
| Jalur/karpet duplikat setelah orbit | Apakah prompt meminta mengikuti jalur yang tidak lagi cocok dari posisi kamera. | Jika masalahnya cocok, ubah klausa jalur menjadi maju di atas area menuju target; tambahkan larangan struktur baru bila diperlukan. Biarkan baseline yang tidak mengalami masalah tetap utuh. |
| Terlalu lambat atau muncul langkah kaki | Profil tempo yang diminta, panjang lintasan, dan audio. | Perbaiki klausa tempo/audio terkait. Jangan menyalahkan kata smoothly saja karena baseline Shot 04 berhasil memakainya. |
| Pan hilang atau kamera terus ke tengah | Kesesuaian target samping, pusat komposisi, dan ruang lintasan. | Tegaskan tujuan samping atau petunjuk melewati pusat seperti pola Shot 03/04 bila sesuai. |
| Orbit pembuka nyaris diam, tipis, atau terbaca sebagai pan | Periksa apakah perspektif fasad berubah dan objek depan bergeser terhadap subjek sepanjang fase pembuka. Jika pembuka berupa orbit murni, cek apakah skala subjek relatif tetap sebelum pendekatan dimulai. | Nyatakan perpindahan lateral sejak frame pertama, arah busur, dan jangkar orbit. Pilih penanda visual dari setup aktual, seperti fasad yang berangsur lebih frontal dan foreground yang bergeser terhadapnya. Untuk orbit murni, pertahankan jarak hingga busur awal selesai, lalu teruskan ke fase yang disetujui. Jika klip sudah kontinu dalam satu paragraf, pertahankan format itu. Bila perlu, sebut durasi pembuka dalam kalimat biasa dan lanjutkan fase berikutnya dari keadaan kamera yang sama. |
| Mendekat kurang jauh | Framing akhir yang diminta, pendekatan, dan geometri. | Perjelas tujuan akhir atau sesuaikan angka pendekatan seperlunya. Jangan mengubah semua tempo sekaligus. |
| Gerakan mundur yang tidak direncanakan | Interval ketika objek acuan mengecil, perubahan perspektif, fase transisi, serta apakah klip sudah dibalik. | Verifikasi kesan mundur dengan frame sekitar interval itu. Bandingkan dengan prompt berhasil dan pulihkan klausa gerak yang sebelumnya diubah sebelum menambah instruksi baru. |
| Arah salah | Acuan kamera, posisi objek, jenis gerak, dan status mentah/reverse. | Perbaiki komponen yang keliru. Pertukaran arah merupakan adaptasi yang perlu alasan, bukan penggantian semua left/right secara otomatis. |
| Dinding, bukaan, atau material berubah saat OUT mengungkap ruang | Bandingkan acuan arsitektur di pembuka dengan End Frame dan periksa apakah lintasan kamera dapat mengungkap struktur secara bertahap. Tinjau bentuk dan posisi struktur di sepanjang shot. | Awali dengan bagian struktur yang terlihat, jelaskan pengungkapan lewat perpindahan kamera, dan tetapkan bentuk, posisi, material, serta hubungan antarstruktur sepanjang take. Pertahankan mekanisme, sudut, tempo, dan lensa apabila sudah sesuai.  |
| Morphing atau furnitur berubah | Objek yang tidak ada, lintasan menembus benda, framing yang tidak didukung, dan konsistensi gambar. | Hapus detail rekaan, perbaiki lintasan atau gambar, dan pertahankan klausa preservasi yang relevan. Untuk Out periksa kembali frame wide dan lintasan generate sesuai [panduan satu take](single-shot.md). |
| Hasil reverse terlihat janggal | Apakah yang bermasalah gerakan kamera, easing, atau elemen dinamis seperti api. | Nilai hasil yang benar-benar tersedia. Ubah bagian bermasalah saja; jangan menimpa seluruh pola teruji dengan profil kecepatan baru. |

**Urutan pemeriksaan hard cut tak terencana**

1. Lihat frame tepat sebelum dan sesudah cut. Cocokkan waktu aktual dengan batas fase yang direncanakan.
2. Periksa format prompt yang dipakai. Untuk A naratif, padukan klausa gerak dalam satu paragraf sesuai [format satu take](single-shot.md). Jika A bertimecode memang dipilih, cek batas dan sambungan antar fase.
3. Periksa apakah posisi, tinggi, arah pandang, dan gerak diteruskan setelah batas fase. Cari penjelasan fisik tentang bagaimana lintasan berubah bentuk.
4. Cocokkan jangkar, target, dan penanda visual tiap fase. Pastikan ada perubahan perspektif atau skala yang menandai kapan gerakan berikutnya dimulai.
5. Revisi kelompok klausa yang terkait dengan gejala. Tulis sambungan lintasan secara positif. Bila perlu, tambahkan batas kontinuitas yang spesifik, seperti menjaga satu jalur fisik tanpa lompatan posisi. Untuk dua shot, batasi koreksi pada take yang terdampak dan pertahankan hard cut antartake sesuai rencana.

Pencampuran identitas ruang diperiksa pada perpindahan antarshot. Morphing arsitektur diperiksa sepanjang satu take. Jika keduanya muncul, telusuri asal elemen yang terbawa dan perubahan bentuknya sebagai dua gejala yang saling terkait.

Jika prompt merupakan adaptasi dari baseline, bandingkan teksnya dengan baseline sebelum menyimpulkan aturan baru. Jika beberapa variabel berubah sekaligus, jangan mengklaim tahu satu penyebab pasti tanpa bukti pembanding.

Keberhasilan satu konfigurasi tidak membuktikan bahwa suatu frasa selalu aman pada semua gambar. Kegagalan satu konfigurasi juga tidak cukup untuk melarang frasa itu di seluruh pustaka.

## Bentuk jawaban revisi

Jika bahan cukup, tampilkan:

1. **Audit ringkas:** gejala, temuan/dugaan penyebab, dan perubahan yang ditargetkan.
2. **Satu prompt revisi lengkap.** Tulis seluruh teks prompt bahasa Inggris dari awal hingga penutup dalam satu blok siap salin. Pada mode dua shot, sertakan kedua shot dan batas cut dalam blok yang sama meskipun revisi hanya menyasar satu shot. Sertakan metadata pemakaian di luar blok.

Jika gambar atau posisi target belum dapat dipastikan dan memengaruhi revisi, minta bahan yang menentukan itu sebelum mengarang prompt baru.

Jika revisi memerlukan penggantian pola, kembali ke [pemilihan kamera](camera-selection.md) dan periksa tabel area sebelum mengusulkannya. Ubah satu bagian atau kelompok klausa yang berkaitan dengan gejala, sambil mempertahankan bagian yang sudah berhasil. Jangan menawarkan banyak varian atau pengujian berulang secara otomatis. Percobaan tambahan hanya dilakukan untuk masalah yang belum terselesaikan atau atas permintaan pengguna.
