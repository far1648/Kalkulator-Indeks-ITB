# Kalkulator ITB

Dua kalkulator akademik dalam satu situs, dengan menu untuk berpindah di antaranya:

- **Kalkulator Nilai**: masukkan nilai komponen yang sudah ada, lalu hitung nilai yang dibutuhkan untuk mengejar indeks target (A, AB, B, BC, C).
- **Kalkulator IP TPB**: pilih fakultas, masukkan indeks tiap mata kuliah, lalu lihat IP semester dan peluang penjurusan.

Situs: https://far1648.github.io/kalkulator-itb/

Semua perhitungan berjalan di browser. Nilai tidak dikirim ke server.

## Sumber

Kalkulator-kalkulator ini dibuat oleh GuildMedal:

- [Kalkulator-Index-Nilai-Akhir](https://github.com/GuildMedal/Kalkulator-Index-Nilai-Akhir)
- [Kalkulator-IP-TPB-dan-Penjurusan](https://github.com/GuildMedal/Kalkulator-IP-TPB-dan-Penjurusan)

## Perubahan di versi ini

- Menu untuk berpindah antara kedua kalkulator.
- Mata kuliah Bahasa Indonesia dan Sustainability di Kalkulator Nilai.

## Cara mengubah data

- Mata kuliah, bobot, dan ambang indeks ada di objek `SUBJECTS` di dalam `index.html`.
- Mata kuliah, SKS, dan data penjurusan ada di bagian konfigurasi `ip-tpb.html`.
