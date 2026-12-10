# Deteksi Fraud Transaksi Keuangan pada Dataset PaySim dengan Spark

Final Project Big Data & AI, Program Studi S1 Informatika, Fakultas Informatika, Universitas Telkom.
Kelas BS1IF-47-GAB01.

| Nama | NIM |
|---|---|
| Muhammad Azigha Azhar | 103012300143 |
| Jehezkiel Beny Brian | 103012300241 |

## Ringkasan

Proyek ini mendeteksi transaksi fraud pada dataset PaySim, sebuah simulasi transaksi mobile money dengan 6.362.620 baris. Data diproses dengan PySpark (mode lokal) dan model dibangun dengan Spark MLlib. Fraud hanya 0,13% dari seluruh transaksi, sehingga ketidakseimbangan kelas ditangani dengan class weighting dan dinilai dengan AUC-PR.

Pembuat dataset menyatakan bahwa kolom saldo (`oldbalanceOrg`, `newbalanceOrig`, `oldbalanceDest`, `newbalanceDest`) tidak boleh dipakai untuk deteksi fraud. Karena itu ada empat skenario fitur:

| Skenario | Fitur | Peran |
|---|---|---|
| A1 dasar | tipe transaksi, nominal, jam | Pembanding |
| A2 riwayat | A1 ditambah riwayat akun tujuan | Skenario utama |
| C saldo awal | A2 ditambah saldo sebelum transaksi | Pembanding, dilarang pembuat dataset |
| B saldo | C ditambah saldo sesudah transaksi | Pembanding, bocor |

Tiga algoritma dibandingkan pada setiap skenario: Logistic Regression, Random Forest, dan Gradient-Boosted Trees (GBT).

## Hasil utama

Metrik pada data test (15% data, 1.219 fraud). Model dan threshold dipilih di data validation.

| Skenario | Model | AUC-PR | AUC-ROC | Precision | Recall | F1 |
|---|---|---|---|---|---|---|
| A2 riwayat | GBT | 0,449 | 0,927 | 0,503 | 0,422 | 0,459 |
| A2 riwayat | Random Forest | 0,386 | 0,941 | 0,389 | 0,399 | 0,394 |
| A2 riwayat | Logistic Regression | 0,099 | 0,861 | 0,203 | 0,213 | 0,208 |
| A1 dasar | GBT | 0,344 | 0,888 | 0,429 | 0,346 | 0,383 |
| C saldo awal | Random Forest | 0,998 | 0,999 | 0,999 | 0,997 | 0,998 |
| B saldo | Random Forest | 0,998 | 0,999 | 1,000 | 0,997 | 0,998 |

GBT adalah model terbaik pada skenario utama. Riwayat akun tujuan menaikkan AUC-PR GBT dari 0,34 menjadi 0,45. Skenario C dan B hampir sempurna. Pembuat dataset melarang kolom saldo dipakai karena transaksi fraud dibatalkan, dan sebaran saldo pada data normal tampak tidak wajar. Karena itu C dan B hanya pembanding untuk menunjukkan efek kolom saldo, bukan hasil utama. Tebakan acak memiliki AUC-PR sekitar 0,003. Hasil lengkap ada di notebook dan laporan PDF.

## Dataset

| Item | Keterangan |
|---|---|
| Nama | Synthetic Financial Datasets For Fraud Detection (PaySim) |
| Sumber | Kaggle |
| Tautan | https://www.kaggle.com/datasets/ealaxi/paysim1 |
| Pembuat | Edgar Lopez-Rojas |
| Lisensi | CC BY-SA 4.0 |
| Berkas | `PS_20174392719_1491204439457_log.csv` (6.362.620 baris, 11 kolom, sekitar 494 MB) |
| Data pribadi | Tidak ada. Data bersifat sintetis. |

Sitasi yang diminta pembuat dataset: E. A. Lopez-Rojas, A. Elmir, dan S. Axelsson, "PaySim: A financial mobile money simulator for fraud detection", The 28th European Modeling and Simulation Symposium (EMSS), Larnaca, Cyprus, 2016.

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
│   └── 01_deteksi_fraud_paysim.ipynb   # notebook utama (tahap 1 sampai 10)
├── reports/
│   └── figures/                        # 10 grafik hasil notebook (PNG)
├── data/                               # tidak di-commit, diisi manual
│   ├── PS_20174392719_1491204439457_log.csv
│   ├── paysim_parquet/                 # dibuat otomatis oleh notebook
│   └── fitur_parquet/                  # dibuat otomatis oleh notebook
├── requirements.txt
└── README.md
```

## Lingkungan

Versi yang dipakai saat notebook dijalankan:

| Komponen | Versi |
|---|---|
| Python | 3.14.6 |
| PySpark | 4.3.0 |
| Java | 25.0.3 |
| pandas | 2.3.3 |
| numpy | 2.5.5 |
| pyarrow | 26.0.1 |
| matplotlib | 3.11.2 |
| seaborn | 0.13.2 |
| Sistem | macOS, satu laptop dengan RAM 8 GB |

Konfigurasi Spark: `local[*]` (semua core), `spark.driver.memory = 3g`, `spark.sql.shuffle.partitions = 16`.

## Cara menjalankan

1. Pasang Java (JDK) dan pastikan `java -version` berjalan.
2. Buat virtual environment dan pasang dependensi:

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

3. Siapkan data di folder `data/` (lihat bagian Cara memperoleh data).
4. Jalankan notebook dari folder `notebooks/`:

```bash
cd notebooks
jupyter lab
```

5. Buka `01_deteksi_fraud_paysim.ipynb`, lalu pilih **Restart Kernel and Run All Cells**.

Seluruh notebook selesai dalam sekitar 20 menit pada laptop dengan RAM 8 GB, dan bagian paling lama adalah tuning dan pelatihan Random Forest serta GBT. Sebaiknya tutup aplikasi lain selama notebook berjalan. Path data memakai `../data/` sehingga notebook harus dijalankan dari folder `notebooks/`. Mode `overwrite` dipakai saat menulis Parquet, jadi notebook aman dijalankan berulang.

## Isi notebook

| Tahap | Isi |
|---|---|
| 1. Setup | Import, SparkSession, pencatatan versi |
| 2. Ingestion dan Parquet | Skema eksplisit, konversi CSV ke Parquet, perbandingan ukuran dan waktu |
| 3. Kualitas data | Null, duplikat, nilai tidak wajar, Spark SQL |
| 4. EDA dan visualisasi | Distribusi kelas, fraud per tipe, nominal, pola jam, aturan `isFlaggedFraud`, pola saldo |
| 5. Preprocessing dan fitur | Filter TRANSFER dan CASH_OUT, transformasi log, fitur jam, riwayat akun dengan window function, fitur saldo untuk skenario C dan B |
| 6. Pembagian data | Split acak berstrata 70/15/15 dengan class weighting |
| 7. Pemodelan dan tuning | Logistic Regression, Random Forest, GBT, tuning grid kecil dengan AUC-PR di validation, empat skenario fitur |
| 8. Evaluasi | Pemilihan threshold di validation, evaluasi di test, confusion matrix, kurva Precision-Recall, feature importance |
| 9. Uji skalabilitas | Pelatihan GBT dengan 1, 2, 4, dan 8 core |
| 10. Kesimpulan | Temuan, keterbatasan, dan rekomendasi |

Grafik disimpan otomatis ke `reports/figures/`.

## Reproducibility

- Seed 42 dipakai untuk `randomSplit` dan semua model.
- Pembagian data dilakukan terpisah untuk fraud dan normal (berstrata), dan hasilnya sama pada dua kali eksekusi.
- Riwayat akun dihitung hanya dari step sebelumnya, sehingga tidak memakai informasi masa depan.
- Data mentah tidak diubah. Hasil olahan ditulis ke `data/paysim_parquet/` dan `data/fitur_parquet/`.

## Keterbatasan reproduksi

- Spark berjalan di mode lokal pada satu laptop. Waktu eksekusi (misalnya CSV vs Parquet dan waktu pelatihan) bergantung pada hardware, cache sistem operasi, dan I/O disk, sehingga angkanya bisa berbeda di mesin lain.
- Hasil `randomSplit` dan model bisa sedikit bergeser bila jumlah core atau partisi berbeda, sehingga metrik bisa berubah tipis.
- Dataset bersifat sintetis, sehingga hasil tidak otomatis berlaku pada transaksi nyata.
- Pembagian data acak berstrata tidak menguji pergeseran pola dari waktu ke waktu.
- `requirements.txt` dibuat dari satu lingkungan macOS. Versi paket mungkin perlu disesuaikan bila pemasangan gagal di sistem lain.
- Java harus terpasang terlebih dahulu. Versi yang diuji adalah Java 25.

## Penggunaan AI generatif

Claude (Anthropic) dipakai sebagai alat bantu diskusi, peninjauan, dan penulisan kode. Seluruh kode dijalankan dan hasilnya diverifikasi oleh penulis.
