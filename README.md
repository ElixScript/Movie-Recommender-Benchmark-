# Sistem Rekomendasi Film

Proyek ini membandingkan beberapa pendekatan sistem rekomendasi menggunakan dataset MovieLens. Notebook mencakup pemeriksaan dan eksplorasi data, persiapan fitur, pemodelan, evaluasi, serta contoh rekomendasi untuk seorang pengguna.

## Dataset

Dataset yang digunakan adalah [MovieLens `ml-latest-small`](https://grouplens.org/datasets/movielens/) dari GroupLens. Data yang digunakan dalam notebook terdiri dari:

- **100.836 rating** dari **610 pengguna** untuk **9.724 film** yang memiliki rating.
- **9.742 film** dalam katalog, lengkap dengan judul dan genre.
- **3.683 tag** yang diberikan pengguna.

Rating berada pada skala 0,5–5,0. Data interaksi mencakup tahun 1996–2018. Matriks pengguna dan film hanya terisi 1,70%, sehingga sebagian besar pasangan pengguna dan film tidak memiliki rating yang tercatat.

Notebook membaca dataset dari `data/ml-latest-small/`. Jika folder tersebut belum tersedia, notebook akan mengunduh dan mengekstrak dataset secara otomatis.

## Alur analisis

1. Memeriksa ukuran, nilai kosong, dan duplikasi data.
2. Mengeksplorasi distribusi rating, aktivitas pengguna, popularitas film, genre, dan kepadatan matriks interaksi.
3. Membuat fitur TF-IDF dari genre dan tag.
4. Menyaring film dengan kurang dari 10 rating, lalu membagi rating setiap pengguna menjadi data latih dan data uji secara acak.
5. Membangun dan mengevaluasi model, kemudian menampilkan contoh rekomendasi.

Setelah penyaringan, data pemodelan mencakup **610 pengguna**, **2.269 film**, dan **81.116 rating**. Data tersebut dibagi menjadi **64.889 rating latih** dan **16.227 rating uji**. Hasil evaluasi dan coverage berikut mengacu pada kelompok film yang lolos penyaringan.

## Model

- **Popularity:** memberi skor berdasarkan rating tertimbang yang dihitung dari data latih.
- **Content-based:** membentuk profil pengguna dari genre dan tag film, lalu menghitung kemiripan konten.
- **Collaborative filtering:** menggunakan kemiripan antarfilm atau antarpengguna berdasarkan pola rating.
- **SVD:** menerapkan faktorisasi pada selisih antara rating dan prediksi dasar yang memperhitungkan bias pengguna serta film.
- **Hybrid:** menggabungkan skor user-based collaborative filtering, SVD, dan content-based dengan bobot masing-masing 0,50, 0,35, dan 0,15.

## Hasil evaluasi

### Prediksi rating

RMSE dan MAE mengukur kesalahan prediksi terhadap rating pada data uji. Nilai yang lebih kecil menunjukkan kesalahan yang lebih rendah.

| Model | RMSE | MAE |
|---|---:|---:|
| SVD | **0,8314** | **0,6416** |
| Baseline (bias) | 0,8404 | 0,6497 |
| User-based CF | 0,8687 | 0,6614 |
| Item-based CF | 0,8847 | 0,6606 |

SVD menghasilkan kesalahan prediksi rating terkecil dari model yang dibandingkan.

### Peringkat 10 rekomendasi

Film pada data uji dengan rating minimal 4 dianggap relevan. Metrik peringkat dihitung untuk **603 pengguna** yang memiliki setidaknya satu film relevan pada data uji. Coverage menunjukkan proporsi film dalam katalog hasil penyaringan yang muncul dalam daftar rekomendasi.

| Model | Precision@10 | Recall@10 | NDCG@10 | Coverage |
|---|---:|---:|---:|---:|
| User-based CF | **0,1534** | **0,1424** | **0,2075** | 0,1296 |
| Hybrid | 0,1415 | 0,1255 | 0,1920 | 0,1327 |
| Item-based CF | 0,1340 | 0,1240 | 0,1826 | **0,5289** |
| Popularity | 0,1136 | 0,0993 | 0,1447 | 0,0207 |
| SVD | 0,0965 | 0,0804 | 0,1265 | 0,0780 |
| Content-based | 0,0144 | 0,0113 | 0,0173 | 0,4910 |

User-based CF memperoleh NDCG@10 tertinggi, sementara Item-based CF menjangkau proporsi katalog terbesar. Hasil ini menunjukkan bahwa model dengan kesalahan prediksi rating terkecil belum tentu menghasilkan peringkat rekomendasi terbaik.

## Menjalankan proyek

Gunakan Python 3.10 atau lebih baru, lalu pasang dependensi dan buka notebook:

```bash
pip install -r requirements.txt
jupyter lab movie_recommendation_system.ipynb
```

Jalankan seluruh sel secara berurutan. Pengunduhan dataset pertama kali memerlukan koneksi internet.

Setelah seluruh sel dijalankan, fungsi berikut dapat digunakan untuk menampilkan rekomendasi:

```python
recommend(user_id=1, n=10, model="hybrid")
```

Pilihan model adalah `popularity`, `content`, `itemcf`, `usercf`, `svd`, dan `hybrid`. ID pengguna harus ada dalam data pemodelan. Hasil mengecualikan film dalam riwayat **latih** pengguna; film yang berada dalam data uji masih dapat muncul. Skor digunakan untuk mengurutkan film dan skalanya dapat berbeda antarjenis model.

## Struktur proyek

```text
.
├── movie_recommendation_system.ipynb
├── requirements.txt
├── README.md
├── .gitignore
└── data/
    └── ml-latest-small/
```

Folder `data/` diabaikan oleh Git dan dapat dibuat melalui pengunduhan otomatis saat notebook dijalankan.

## Keterbatasan

Dataset ini berukuran kecil dan hasilnya merupakan evaluasi offline. Pembagian data dilakukan secara acak, sedangkan tag dan penyaringan film menggunakan seluruh dataset; hal ini dapat membuat hasil terlalu optimistis. Film tanpa rating dalam data uji juga diperlakukan sebagai tidak relevan saat menghitung metrik peringkat, meskipun preferensi pengguna terhadap film tersebut tidak diketahui.

Pengembangan berikutnya dapat menggunakan pembagian berdasarkan waktu, membatasi fitur dan penyaringan pada informasi yang tersedia saat pelatihan, serta menguji rekomendasi bersama pengguna nyata.

## Referensi dataset

F. Maxwell Harper dan Joseph A. Konstan. 2015. *The MovieLens Datasets: History and Context*. ACM Transactions on Interactive Intelligent Systems. [DOI: 10.1145/2827872](https://doi.org/10.1145/2827872).
