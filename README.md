# Klastering Playlist Spotify Pribadi dengan K-Means (`k = 5`)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/nizhamnizu/Tugas-Besar-AI-Klastering-Playlist-KMeans/blob/master/klastering_playlist_spotify_pribadi.ipynb)

Tugas Besar mata kuliah **Kecerdasan Buatan** — topik **Pengenalan Pola (K-Means Clustering)**.

Proyek ini mengelompokkan **3.606 lagu unik dari playlist Spotify pribadi 3 anggota kelompok** (`nizham`, `tio`, `adit` — hasil ekspor **Exportify**) ke dalam **5 playlist otomatis berbasis suasana audio** — *Fokus/Instrumental*, *Galau/Balada Akustik*, *Santai/Mid-Tempo*, *Ceria/Groovy*, dan *Semangat/Tempo Tinggi* — menggunakan **6 fitur audio** (`Valence`, `Energy`, `Tempo`, `Acousticness`, `Danceability`, `Instrumentalness`) dan algoritma **K-Means** dari `scikit-learn`.

> **Catatan Data:** Dataset [dataset_playlist_pribadi.csv](dataset_playlist_pribadi.csv) berisi **3.606 lagu asli** yang digabung dan dideduplikasi dari seluruh CSV Exportify anggota kelompok (bukan data dummy/simulasi).

## Hasil (`k = 5`)

![Scatter plot Valence vs Energy sebelum dan sesudah klastering](assets/02_scatter_valence_energy.png)

| Playlist (`k = 5`) | Jumlah lagu | Valence | Energy | Tempo (BPM) | Acousticness | Danceability | Instrumentalness |
|---|---:|---:|---:|---:|---:|---:|---:|
| Fokus/Instrumental | 498 | 0,226 | 0,169 | 111,778 | 0,894 | 0,440 | 0,850 |
| Galau/Balada Akustik | 658 | 0,312 | 0,345 | 114,402 | 0,750 | 0,506 | 0,031 |
| Santai/Mid-Tempo | 693 | 0,391 | 0,706 | 101,740 | 0,131 | 0,547 | 0,049 |
| Ceria/Groovy | 981 | 0,758 | 0,753 | 124,427 | 0,215 | 0,689 | 0,033 |
| Semangat/Tempo Tinggi | 776 | 0,476 | 0,814 | 163,468 | 0,091 | 0,468 | 0,035 |

Evaluasi pada 3.606 lagu (`n_init = 10`, `random_state = 42`): **Silhouette Score = 0,252**, **Davies-Bouldin Index = 1,314**, dan **Calinski-Harabasz Index = 1431,71** (`Inertia = 8352,55`). Kelima klaster memiliki profil audio yang kontras untuk pemisahan suasana playlist.

| Elbow & Silhouette (`k = 1..8`) | Proyeksi PCA 2D |
|---|---|
| ![Elbow dan Silhouette](assets/01_elbow_silhouette.png) | ![PCA 2D](assets/03_pca_2d.png) |

![Heatmap profil 5 playlist](assets/04_profil_klaster_heatmap.png)

## Alur Notebook (`klastering_playlist_spotify_pribadi.ipynb`)

1. Import library & konfigurasi global (`k = 5`, 6 fitur audio, palet 5 warna)
2. Memuat `dataset_playlist_pribadi.csv` (otomatis mengunduh dari GitHub bila belum ada di Colab) atau menggabungkan CSV Exportify dari `playlist_anggota/`
3. Eksplorasi data (EDA): missing values, statistik deskriptif, korelasi Pearson, komposisi 3 anggota & 10 genre terbanyak
4. Preprocessing: standardisasi 6 fitur audio (`StandardScaler`)
5. Evaluasi kandidat jumlah klaster `k = 1..8` (Elbow Method & Silhouette Score)
6. Melatih model K-Means (`k = 5`, `init="k-means++"`, `n_init=10`, `random_state=42`)
7. Penamaan 5 klaster otomatis berdasarkan profil *z-score* centroid
8. Evaluasi kualitas klaster (Silhouette, Davies-Bouldin Index, Calinski-Harabasz Index, & rata-rata Silhouette per klaster)
9. Pembentukan 5 playlist otomatis + penentuan batas *outlier* (persentil ke-95 jarak centroid)
10. Visualisasi 5 klaster (Scatter plot `Valence` vs `Energy`, Proyeksi PCA 2D, dan Heatmap profil)
11. Menyimpan hasil (5 CSV playlist, ringkasan profil, & model `.joblib`)
12. Demo prediksi lagu baru ke salah satu dari 5 playlist + deteksi *outlier*
13. Mengunduh semua hasil sebagai ZIP (opsional, untuk Google Colab)

## Cara Menjalankan

**Google Colab (langsung jalan):**
1. Klik tombol **Open in Colab** di atas (membuka `klastering_playlist_spotify_pribadi.ipynb`).
2. Jalankan `Runtime → Run all` — bila `dataset_playlist_pribadi.csv` belum ada di Colab, notebook otomatis mengunduhnya langsung dari repositori GitHub ini.

**Lokal:**

```bash
pip install -r requirements.txt
jupyter notebook klastering_playlist_spotify_pribadi.ipynb
```

## Struktur Repo

```text
.
├── klastering_playlist_spotify_pribadi.ipynb  # notebook utama (k = 5, 3.606 lagu)
├── dataset_playlist_pribadi.csv               # dataset bersih siap pakai (3.606 lagu, 3 anggota)
├── requirements.txt                           # dependensi Python
├── assets/                                    # grafik hasil klastering k = 5
└── README.md
```

## Teknologi

Python · pandas · NumPy · scikit-learn · matplotlib · seaborn · joblib
