# Segmentasi Pola Transaksi dan Deteksi Anomali Penjualan Japangfood Fresh

Proyek ini merupakan tugas akhir mata kuliah **Data Mining** yang menganalisis transaksi penjualan UMKM Japangfood Fresh selama **1–31 Agustus 2026**.

Analisis dilakukan untuk memahami karakteristik transaksi, mengelompokkan transaksi berdasarkan karakteristik pembelian produk timbang, mengidentifikasi transaksi yang memiliki karakteristik tidak biasa, serta menyajikan hasil yang dapat menjadi bahan evaluasi usaha.

## Dataset

Dataset yang digunakan adalah:

`Japangfood Agustus.xlsx`

Dataset berisi **9.353 transaksi** dan **21 variabel**. Setiap baris merepresentasikan satu transaksi penjualan.

## Metode Analisis

### 1. Data preparation
- Pemeriksaan kualitas data dan duplikasi.
- Parsing daftar produk dan kuantitas.
- Feature engineering untuk merangkum karakteristik pembelian.
- Analisis deskriptif transaksi.
- Stratified sampling berdasarkan tanggal.
- Transformasi dan standardisasi fitur.

### 2. Clustering
Tiga algoritma dibandingkan:
- K-Means
- Agglomerative Hierarchical Clustering dengan Ward linkage
- DBSCAN

Clustering menggunakan dua fitur:
- `Jumlah_Jenis_Produk_Timbang`
- `Total_Qty_Timbang_Tercatat`

### 3. Anomaly detection
Dua metode utama yang digunakan:
- Local Outlier Factor (LOF)
- Isolation Forest

Noise dari DBSCAN juga digunakan sebagai indikasi tambahan transaksi yang perlu ditinjau. Hasil deteksi merupakan kandidat untuk pemeriksaan lebih lanjut, bukan bukti bahwa transaksi pasti salah.

### 4. Evaluasi dan analisis
Evaluasi clustering mencakup Silhouette Score, proporsi Silhouette positif, Davies-Bouldin Index, Calinski-Harabasz Index, cakupan, dan Adjusted Rand Index (ARI). Analisis juga mencakup profil cluster, ringkasan keuangan, serta pemeriksaan transaksi.

## Struktur Repository

```text
Analisis-Transaksi-Japangfood-Fresh/
├── README.md
├── .gitignore
├── DM_Clustering_Anomaly_Detection_Japangfood_Fresh.ipynb
├── requirements.txt
├── Japangfood Agustus.xlsx
├── Hasil_Analisis_Data_Mining_Japangfood_Agustus_2026.xlsx
├── gambar_laporan/
└── gambar_laporan.zip
```

File output Excel dan folder/arsip visualisasi dihasilkan oleh notebook setelah seluruh cell dijalankan. Jika file-file output tersebut belum tersedia, jalankan notebook sampai cell terakhir.

## Cara Menjalankan

### Menggunakan Google Colab
1. Unduh atau clone repository ini.
2. Buka file `DM_Clustering_Anomaly_Detection_Japangfood_Fresh.ipynb` di Google Colab.
3. Unggah `Japangfood Agustus.xlsx` ketika diminta oleh notebook, atau letakkan file pada lokasi kerja yang sesuai.
4. Jalankan seluruh cell secara berurutan dari awal sampai akhir.
5. Notebook akan menghasilkan:
   - `Hasil_Analisis_Data_Mining_Japangfood_Agustus_2026.xlsx`
   - Folder `gambar_laporan/`
   - Arsip `gambar_laporan.zip`

### Menginstal dependensi secara lokal

Pastikan Python dan pip sudah terpasang, kemudian jalankan:

```bash
pip install -r requirements.txt
```

Letakkan file dataset pada direktori kerja notebook. Jika nama atau lokasi file berbeda, sesuaikan nilai `FILE_PATH` pada bagian konfigurasi notebook.

## Tools dan Library

- Python
- Google Colab / Jupyter Notebook
- NumPy
- Pandas
- Matplotlib
- scikit-learn
- SciPy
- openpyxl

## Anggota Kelompok 4

1. Aulia Syadira
2. Harliani Fitriasari
3. Meysawalia Sabina Ready
4. Salwa Fazila Hamdi
5. Tengku Alfaisal Hardian

Program Studi S-1 Statistika  
Fakultas Matematika dan Ilmu Pengetahuan Alam  
Universitas Riau  
Tahun Akademik 2026/2027
