# Deteksi Fraud Transaksi Keuangan pada Dataset PaySim dengan Spark

Final Project Big Data & AI, Program Studi S1 Informatika, Fakultas Informatika, Universitas Telkom.
Kelas BS1IF-47-GAB01.

| Nama | NIM |
|---|---|
| Muhammad Azigha Azhar | 103012300143 |
| Jehezkiel Beny Brian | 103012300241 |

## Ringkasan

Proyek ini mendeteksi transaksi fraud pada dataset PaySim, sebuah simulasi transaksi mobile money dengan 6.362.620 baris. Data diproses dengan PySpark (mode lokal). Model dibangun dengan Spark MLlib dan dibandingkan pada data yang sangat tidak seimbang, karena fraud hanya sebagian kecil dari seluruh transaksi.

Studi kasus yang dipilih adalah Analisis Fraud pada Transaksi Keuangan. Hasil lengkap ada di laporan PDF.

## Dataset

| Item | Keterangan |
|---|---|
| Nama | Synthetic Financial Datasets For Fraud Detection (PaySim) |
| Sumber | Kaggle |
| Tautan | https://www.kaggle.com/datasets/ealaxi/paysim1 |
| Berkas | `PS_20174392719_1491204439457_log.csv` (6.362.620 baris, 11 kolom, sekitar 494 MB) |
| Data pribadi | Tidak ada. Data bersifat sintetis. |

### Cara memperoleh data

Data tidak disertakan di repositori karena berukuran besar. Ada dua cara:

1. Unduh manual dari tautan Kaggle di atas, ekstrak, lalu taruh CSV di folder `data/`.
2. Dengan Kaggle CLI (butuh akun dan API token Kaggle):

```bash
pip install kaggle
kaggle datasets download -d ealaxi/paysim1 -p data/ --unzip
```

Pastikan hasil akhirnya `data/PS_20174392719_1491204439457_log.csv`.

## Struktur folder

```
fraud-detection-paysim-spark/
├── notebooks/
│   └── 01_deteksi_fraud_paysim.ipynb   # notebook utama
├── reports/
│   └── figures/                        # grafik hasil notebook (PNG)
├── data/                               # tidak di-commit, diisi manual
├── requirements.txt
└── README.md
```

Bagian lingkungan, cara menjalankan, dan isi notebook akan dilengkapi setelah notebook selesai.
