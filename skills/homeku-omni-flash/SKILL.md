---
name: homeku-omni-flash
description: Menilai foto arsitektur untuk home tour HOMEKU 9:16 di Gemini Omni Flash, memeriksa kelayakan gerakan kamera, menyusun prompt image-to-video satu take atau IN–OUT, dan merevisi klip dari hasil aktual.
---

# HOMEKU Omni Flash

Jelaskan keputusan dalam bahasa Indonesia sederhana. Tulis prompt video siap salin dalam bahasa Inggris. Gambar aktual, tujuan visual, dan pilihan pengguna menentukan lintasan.

Saat menawarkan opsi, gunakan judul satu baris `Opsi N: Jenis: rangkaian gerak` dengan arah dan target perkiraan. Gunakan Multi-Fase, Simultaneous, atau Gerak Tunggal sesuai [format opsi](references/camera-selection.md#menampilkan-opsi). Jelaskan hasil visual di baris berikutnya.

## Tentukan masukan dan tahap

Satu gambar biasanya menjadi frame awal satu take. Dua gambar biasanya menjadi awal dan akhir satu klip dua shot. Ikuti fungsi gambar dalam brief, termasuk dua referensi untuk satu take. Untuk banyak gambar, pakai pengelompokan pengguna dan tanyakan pasangan yang belum jelas. Untuk ulasan teks saja, sebut batas penilaian visual.

| Permintaan saat ini | Langkah |
| --- | --- |
| Meminta opsi, mengusulkan gerakan sendiri, atau langsung meminta prompt dari gambar baru | Baca [pemilihan kamera](references/camera-selection.md) untuk menyusun lintasan dari gambar dan tujuan visual. Periksa kelayakannya dahulu, lalu cocokkan dengan katalog area. Ini juga berlaku saat pengguna menentukan gerak atau sudut sendiri. |
| Sudah memilih opsi yang dinilai pada gambar yang sama | Baca [aturan prompt](references/prompt-rules.md) dan panduan [satu take](references/single-shot.md) atau [IN–OUT](references/in-out.md). Pertahankan pilihan. Perubahan arah, gambar, lintasan atau fokus kembali ke penilaian kamera. |
| Meminta salinan persis baseline lama | Ambil blok yang sesuai dari [prompt teruji](references/tested-prompts.md). Jika hendak diterapkan ke foto baru, periksa kelayakannya dahulu. |
| Melaporkan gejala pada hasil | Mulai dari [audit hasil](references/output-review.md). Untuk prompt revisi, gunakan aturan prompt dan panduan mode terkait. |

Buka referensi sesuai tahap. Untuk prompt rutin, susun dari aturan dan rencana yang telah dinilai. Produksi video baru atau pengujian generate berulang memerlukan permintaan pengguna.
