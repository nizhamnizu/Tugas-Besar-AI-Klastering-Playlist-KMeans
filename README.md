# Klastering Playlist Lagu Otomatis dengan K-Means

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/nizhamnizu/Tugas-Besar-AI-Klastering-Playlist-KMeans/blob/main/klastering_playlist_kmeans.ipynb)

Tugas Besar mata kuliah **Kecerdasan Buatan** — topik **Pengenalan Pola (K-Means Clustering)**.

Proyek ini mengelompokkan **100 lagu pop/indie** ke dalam **3 playlist otomatis** — *Fokus/Tenang*, *Santai*, dan *Semangat* — berdasarkan metrik emosi audio **Valence**, **Energy**, **Tempo**, dan **Acousticness** menggunakan algoritma **K-Means** dari scikit-learn.

> **Catatan:** nilai audio pada dataset adalah **data dummy hasil simulasi**, bukan data asli Spotify. Judul lagu bertanda "Referensi" hanyalah contoh lagu pop/indie populer sebagai konteks.

## Hasil

![Scatter plot Valence vs Energy sebelum dan sesudah klastering](assets/02_scatter_valence_energy.png)

| Playlist | Jumlah lagu | Valence | Energy | Tempo (BPM) | Acousticness |
|---|---|---|---|---|---|
| Fokus/Tenang | 33 | 0,262 | 0,250 | 79,99 | 0,797 |
| Santai | 34 | 0,640 | 0,484 | 101,95 | 0,521 |
| Semangat | 33 | 0,806 | 0,829 | 129,97 | 0,111 |

Evaluasi: **Silhouette Score = 0,611** dan **Davies-Bouldin Index = 0,555**. Elbow Method dan Silhouette Score sama-sama mendukung pemilihan **k = 3**.

| Elbow & Silhouette | Proyeksi PCA 2D |
|---|---|
| ![Elbow dan Silhouette](assets/01_elbow_silhouette.png) | ![PCA 2D](assets/03_pca_2d.png) |

![Heatmap profil playlist](assets/04_profil_klaster_heatmap.png)

## Alur Notebook

1. Import library & konfigurasi
2. Membuat dataset dummy (tepat 100 lagu pop/indie)
3. Eksplorasi data (EDA)
4. Preprocessing: standardisasi fitur (`StandardScaler`)
5. Menentukan jumlah klaster (Elbow & Silhouette)
6. Melatih model K-Means (k = 3)
7. Menamai klaster berdasarkan centroid
8. Evaluasi hasil klastering
9. Membentuk playlist otomatis
10. Visualisasi (scatter plot, PCA, heatmap)
11. Menyimpan hasil (CSV)
12. Demo: memasukkan lagu baru ke playlist yang sesuai
13. Mengunduh semua hasil (opsional, untuk Google Colab)

## Cara Menjalankan

**Google Colab (disarankan):** klik tombol **Open in Colab** di atas, lalu pilih `Runtime → Run all`. Semua library sudah tersedia di Colab.

**Lokal:**

```bash
pip install -r requirements.txt
jupyter notebook klastering_playlist_kmeans.ipynb
```

## Struktur Repo

```
.
├── klastering_playlist_kmeans.ipynb   # notebook utama (Google Colab)
├── requirements.txt
├── assets/                            # gambar hasil untuk README
└── README.md
```

## Teknologi

Python · pandas · NumPy · scikit-learn · matplotlib · seaborn
