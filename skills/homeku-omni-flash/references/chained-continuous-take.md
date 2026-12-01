# Menyambung klip menjadi satu perjalanan

Susun urutan edit dahulu. Untuk setiap klip catat durasi, mode, pola katalog, frame awal dan akhir saat generate, gambar penghubung, arah saat ditonton, dan pemakaian langsung atau reverse. Periksa tiap lintasan melalui [pemilihan kamera](camera-selection.md). Setelah disepakati, berikan satu prompt Inggris per klip dan satu urutan edit. Catatan reverse dan mute berada di luar prompt.

## Contoh tiny house

| Klip | Generate dan acuan | Pemakaian dan sambungan dalam urutan tayang |
| --- | --- | --- |
| Pembuka opsional · 4 detik | Dari foto eksterior, mundur sambil orbit kiri menuju wide. Exterior · `Dolly + Orbit`. | Reverse + Mute. Dari wide kamera mendekat menyusuri busur balik ke foto eksterior yang membuka klip pintu. |
| Melewati pintu · 4 detik | Foto eksterior → foto interior. Exterior–Entry–Living · `Dolly`. | Langsung. Kamera masuk sampai framing interior yang menjadi awal klip loft. |
| Naik ke loft lalu turun ke dapur · 6 detik | Dari foto interior. Living & Dining & Kitchen–Loft Bedroom · `Pedestal Up → Pedestal Down + Dolly → Dolly + Pan`. | Langsung. Mulai dari ruang tamu dan akhiri di area kompor. |

Menurut laporan pengguna, gabungan dua klip terakhir (4 + 6 detik, 720 × 1280, 24 FPS) diterima. Foto interior yang sama menjadi acuan di kedua ujung sambungan. Klip pembuka diterima secara individual; hasil gabungan tiga klip (4 + 4 + 6 detik) belum diaudit. [Contoh pintu](tested-prompts.md#exteriorinterior--dual-frame-continuous-take) · [Contoh loft](tested-prompts.md#interior--continuous-vertical-flight--kitchen-reveal) · [Contoh pembuka](tested-prompts.md#exterior--strong-orbit-left--dolly-out-with-visual-motion-anchoring)

## Periksa titik sambung

Bandingkan beberapa frame terakhir dan pertama sesudah reverse, menurut urutan tayang. Periksa komposisi, posisi dan bentuk arsitektur, arah serta momentum kamera, perubahan tinggi, perspektif lensa, exposure dan warna. Dengarkan peralihan ambience termasuk setelah klip yang di-mute. Jika gerak tersentak atau terhenti, periksa easing, kemungkinan frame duplikat, dan lonjakan kecepatan sebelum memilih titik potong. Nilai klip dan hasil gabungan secara terpisah.

Jika frame hasil sedikit meleset dari foto penghubung, mengambil frame terakhir aktual dalam urutan tayang sebagai awal klip berikutnya merupakan **usulan eksperimen lanjutan**. Teknik ini belum teruji dalam laporan.
