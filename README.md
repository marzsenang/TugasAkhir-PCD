# Klasifikasi Kerusakan Permukaan Jalan/Trotoar Kampus UB
Proyek akhir Pengolahan Citra Digital dan Visi Komputer, Kelompok 3.
Tiga kelas: Berlubang, Normal, Retak. Perbandingan: A (PCD + ML), B (Raw + DL), C (PCD + DL).

## Anggota dan kontribusi
| Nama | NIM | Kontribusi |
|---|---|---|
| Muhammad Faiz Nadhif Rahmansyah | 245150201111044 | Akuisisi data, EDA, preprocessing, PCD |
| Daud Fathin Averroes | 245150200111054 | Ekstraksi fitur, SVM/KNN |
| Muhammad Azza Arsyada Roziqi | 245150200111062 | MobileNetV2 (B dan C), Grad-CAM, demo |

## Dataset
Data primer, diambil di lingkungan UB. Terkumpul 345 foto mentah (112 Berlubang, 129 Normal, 104 Retak).
Setelah cleaning (duplikat, foto mirip, dan sampel tidak sesuai kelas dibuang secara semi-manual) tersisa
**131 foto**: 39 Berlubang, 43 Normal, 49 Retak. Semua foto diseragamkan menjadi 512 × 512 piksel.

Pembagian data: foto yang diambil berdekatan waktu (jeda ≤ 60 detik) dianggap satu titik lokasi (38 grup),
dan satu grup tidak dipecah antara data latih dan uji. Hold-out uji 20% (22 foto, 9 grup) + 5-fold CV
berstrata-grup pada 109 foto sisanya. Pembagian yang sama dipakai untuk A, B, dan C (seed 175).

Dataset: https://drive.google.com/drive/folders/1y2MFhuOEa8whWu65Re3W26M69U5TQhw6

## Cara menjalankan
1. Buka link dataset di atas, klik kanan folder → Atur → Tambahkan pintasan → pilih Drive Saya.
2. Buka notebook di Colab: <link Open in Colab>
3. Isi `BASE_DIR` di bagian 0 (misalnya `/content/drive/MyDrive/Dataset`). Folder `RAW` dan `Cleaned`
   harus ada di dalamnya.
4. Jalankan sel berurutan. Bagian 6 (MobileNetV2) sebaiknya memakai GPU; di CPU pelatihan sangat lambat.

## Hasil utama (data uji 22 foto, acak ≈ 0,333)
| Eksperimen | Model | Akurasi | F1 macro uji | F1 macro CV |
|---|---|---|---|---|
| A (PCD + ML) | SVM | 0,364 | 0,373 | 0,387 |
| A (PCD + ML) | KNN | 0,455 | 0,444 | 0,425 |
| A tanpa PCD (pembanding) | SVM | 0,500 | 0,503 | 0,403 |
| A tanpa PCD (pembanding) | KNN | 0,455 | 0,401 | 0,382 |
| B (Raw + MobileNetV2) | MobileNetV2 | 0,742 ± 0,139 | 0,735 ± 0,147 | 0,693 |
| C (PCD + MobileNetV2) | MobileNetV2 | 0,591 ± 0,045 | 0,570 ± 0,046 | 0,718 |

DL: rata-rata ± simpangan baku dari 3 seed. Inferensi MobileNetV2 sekitar 18 ms/citra di CPU
(belum termasuk waktu PCD).

Catatan membaca hasil:
- Data uji hanya 22 foto, sehingga skor sangat sensitif terhadap satu-dua foto dan antar-seed.
- Di data uji, B lebih baik daripada C, tetapi di CV selisihnya kecil (C − B = +0,025 dengan
  simpangan baku 0,088), sehingga belum bisa disimpulkan ada perbedaan nyata.
- PCD tidak memberi peningkatan yang konsisten pada ML klasik (SVM turun, KNN naik tipis).
- Pada C, kelas Retak paling sulit (akurasi uji 0,375 vs 0,792 pada B).

## Demo
Sel 6.7 membuka antarmuka Gradio (unggah foto, lihat prediksi dan Grad-CAM). Model demo adalah
B (Raw + MobileNetV2, `DEMO_COND = 'B_raw'`). Tautan Gradio bersifat sementara (sekitar 1 minggu).