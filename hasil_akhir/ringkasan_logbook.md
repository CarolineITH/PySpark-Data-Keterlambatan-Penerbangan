# RINGKASAN HASIL PROYEK BIG DATA

Perancangan Batch ETL Pipeline dan Analisis Performa Format Penyimpanan CSV vs Parquet Menggunakan PySpark pada Data Keterlambatan Penerbangan

## 1. Informasi Dataset
- Mode: FULL
- Versi Spark: 4.2.1
- Tahun dataset: [1987, 1988, 1989, 1990, 1991, 1992, 1993, 1994, 1995, 1996, 1997, 1998, 1999, 2000, 2001, 2002, 2003, 2004, 2005, 2006, 2007, 2008]
- Jumlah file: 22
- Jumlah baris awal: 118,914,458
- Jumlah kolom awal: 29

## 2. Hasil ETL
- Data tidak valid: 0
- Duplikasi dihapus: 167
- Data setelah cleaning: 118,914,291
- Data setelah join: 118,914,291
- Jumlah kolom setelah join: 45

## 3. Perbandingan Penyimpanan
- Ukuran CSV: 28849.89 MB
- Ukuran Parquet: 3790.97 MB
- Waktu tulis CSV: 2720.54 detik
- Waktu tulis Parquet: 1658.94 detik
- Penghematan penyimpanan: 86.86%

## 4. Benchmark Enam Query
- Q1 - Count: CSV 157.13 detik; Parquet 1.18 detik; Hasil sama: True
- Q2 - Filter: CSV 4.60 detik; Parquet 0.47 detik; Hasil sama: True
- Q3 - Average: CSV 271.63 detik; Parquet 10.37 detik; Hasil sama: True
- Q4 - GroupBy Carrier: CSV 253.29 detik; Parquet 8.98 detik; Hasil sama: True
- Q5 - Top Routes: CSV 291.63 detik; Parquet 13.30 detik; Hasil sama: True
- Q6 - Monthly Aggregation: CSV 245.40 detik; Parquet 6.95 detik; Hasil sama: True

## 5. Eksperimen Shuffle Partitions
- 16 partisi: 44.33 detik
- 64 partisi: 43.40 detik
- 128 partisi: 42.78 detik
- Partisi tercepat: 128

## 6. Pandas vs PySpark
- Pandas: 4.21 detik
- PySpark: 10.06 detik
- Kesamaan hasil: True

## 7. Waktu Pemrosesan
- extract_detik: 95.24 detik
- cleaning_detik: 2432.63 detik
- transform_preview_detik: 1.48 detik
- join_count_detik: 40.47 detik
- agregasi_preview_detik: 201.04 detik
- write_csv_detik: 2720.54 detik
- write_parquet_detik: 1658.94 detik

## 8. Kesimpulan
Parquet menggunakan penyimpanan 86.86% lebih kecil daripada CSV pada konfigurasi pengujian ini.
Parquet lebih cepat pada 6 dari 6 jenis query.

## 9. Keterbatasan Pengujian
- Pengujian partisi serta Pandas vs PySpark dijalankan pada sesi terpisah dari benchmark query (server sempat direset).
- Waktu pengujian dipengaruhi sumber daya Google Colab.
- CSV tidak dikompresi, sedangkan Parquet menggunakan Snappy.