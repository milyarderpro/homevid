---
name: homeku-omni-flash
description: Menilai foto arsitektur untuk home tour HOMEKU 9:16 di Gemini Omni Flash, memeriksa kelayakan gerakan kamera, menyusun prompt image-to-video satu take atau IN–OUT, dan merevisi klip dari hasil aktual.
---

# HOMEKU Omni Flash

Jelaskan keputusan dalam bahasa Indonesia sederhana. Tulis prompt video siap salin dalam bahasa Inggris. Gambar aktual, tujuan visual, dan pilihan pengguna menentukan lintasan.

## Format wajib setiap opsi kamera

Tulis judul setiap opsi mengikuti bentuk yang sesuai. Contoh redaksi (sesuaikan gerak, angka dan objek dengan foto):

- `Opsi 1: Simultaneous: Dolly-In (~1.45×) + Pan Left (~15°) toward the front door`
- `Opsi 2: Multi-Fase: Orbit Right (~20°) → Accelerating Dolly-In (~2×) toward the entrance`
- `Opsi 3: Gerak Tunggal: Pan Right (~15°) toward the window`

Sebelum mengirim, baca ulang **setiap judul**: setelah nomor harus ada titik dua, jenis gerak, lalu titik dua lagi. Gunakan `Simultaneous` untuk komponen yang berjalan bersama, `Multi-Fase` jika urutannya berubah, atau `Gerak Tunggal` untuk satu komponen. Tulis besaran rencana sebagai `(~…×)` atau `(~…°)` di samping geraknya. Jika angka belum didukung gambar, gunakan penanda visual. Perbaiki judul yang melewatkan jenis atau format parameter. Di bawahnya jelaskan lintasan dan hasil dalam bahasa Indonesia. Catatan editor seperti Reverse + Mute berada di luar judul. Terapkan [panduan pemilihan](references/camera-selection.md) untuk menentukan opsi yang layak.

## Tentukan masukan dan tahap

Satu gambar biasanya menjadi frame awal satu take. Dua gambar biasanya menjadi awal dan akhir satu klip dua shot. Ikuti fungsi gambar dalam brief, termasuk dua referensi untuk satu take. Untuk banyak gambar, pakai pengelompokan pengguna dan tanyakan pasangan yang belum jelas. Untuk ulasan teks saja, sebut batas penilaian visual.

| Permintaan saat ini | Langkah |
| --- | --- |
| Meminta opsi, mengusulkan gerakan sendiri, atau langsung meminta prompt dari gambar baru | Baca [pemilihan kamera](references/camera-selection.md) untuk menyusun lintasan dari gambar dan tujuan visual. Periksa kelayakannya dahulu, lalu cocokkan dengan katalog area. Ini juga berlaku saat pengguna menentukan gerak atau sudut sendiri. |
| Sudah memilih opsi yang dinilai pada gambar yang sama | Baca [aturan prompt](references/prompt-rules.md) dan panduan [satu take](references/single-shot.md) atau [IN–OUT](references/in-out.md). Pertahankan pilihan. Perubahan arah, gambar, lintasan atau fokus kembali ke penilaian kamera. |
| Meminta salinan persis baseline lama | Ambil blok yang sesuai dari [prompt teruji](references/tested-prompts.md). Jika hendak diterapkan ke foto baru, periksa kelayakannya dahulu. |
| Melaporkan gejala pada hasil | Mulai dari [audit hasil](references/output-review.md). Untuk prompt revisi, gunakan aturan prompt dan panduan mode terkait. |

Buka referensi sesuai tahap. Untuk prompt rutin, susun dari aturan dan rencana yang telah dinilai. Produksi video baru atau pengujian generate berulang memerlukan permintaan pengguna.
