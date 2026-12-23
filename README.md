# Proyek Akhir Pemrograman Paralel — Topik B
**Pipeline ETL & Analisis Sentimen Data Evaluasi**

## Struktur Repositori
- `src/` — Kode sekuensial (Pandas) dan paralel (joblib, Dask)
- `tests/` — Uji kriteria kebenaran (`assert_frame_equal` & label identik)
- `bench/` — Harness pengukuran (kunci thread BLAS, warm-up, 5x run, Peak RAM)
- `results/` — Log CSV mentah & skrip pembuat grafik
- `data/` — Skrip verifikasi data (`download_verified_datasets.py`)

## Cara Reproduksi
1. Ekstrak folder `verified/topik_b/` ke dalam direktori proyek.
2. Verifikasi data: `python data/download_verified_datasets.py verify --topik B`