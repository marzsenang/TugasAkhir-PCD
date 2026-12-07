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
Data primer, 194 foto setelah cleaning (64 Berlubang, 66 Normal, 64 Retak), diambil di lingkungan UB.
Link dataset dan dokumentasi: <isi link Drive publik>

## Cara menjalankan
1. Buka notebook di Colab: <link Open in Colab>
2. Salin dataset ke Drive dan isi `BASE_DIR` di bagian 0.
3. Jalankan sel berurutan (butuh GPU untuk bagian 6).

## Hasil utama (data uji 36 foto)
| Eksperimen | F1 macro uji |
|---|---|
| A (PCD + SVM/KNN) | 0,213 / 0,301 |
| B (Raw + MobileNetV2) | 0,519 |
| C (PCD + MobileNetV2) | 0,346 |

## Demo
Sel 6.7 membuka antarmuka Gradio (unggah foto, lihat prediksi dan Grad-CAM).