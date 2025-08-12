Adi Subhandi Subiyono 227006516087
UAS Machine Learning R.01 - Wholesale Customers Dataset

Deskripsi
Proyek ini adalah tugas Ujian Akhir Semester untuk mata kuliah Machine Learning, menggunakan **Wholesale Customers Dataset** dari UCI Machine Learning Repository. Analisis dilakukan untuk mengelompokkan pelanggan berdasarkan pola pengeluaran tahunan pada berbagai kategori produk.

Dataset sumber: [Wholesale Customers Data - UCI](https://archive.ics.uci.edu/dataset/292/wholesale+customers)

## 1. Tujuan
- Mengidentifikasi pola pembelian pelanggan.
- Mengelompokkan pelanggan ke dalam beberapa segmen menggunakan algoritma clustering.
- Memberikan wawasan yang dapat digunakan untuk strategi pemasaran dan penjualan.

---

## 2. Algoritma
**K-Means Clustering**  
- **Alasan Pemilihan:**  
  - Dataset tidak memiliki label → termasuk *unsupervised learning*.  
  - K-Means cocok untuk data numerik dan memiliki waktu komputasi yang cepat.  
  - Memudahkan visualisasi hasil clustering.

---

## 3. Struktur Dataset
| Kolom            | Deskripsi                                           |
|------------------|-----------------------------------------------------|
| Channel          | Tipe saluran penjualan (Horeca/Retail)               |
| Region           | Wilayah pelanggan                                   |
| Fresh            | Pengeluaran tahunan untuk produk segar              |
| Milk             | Pengeluaran tahunan untuk susu                      |
| Grocery          | Pengeluaran tahunan untuk sembako                   |
| Frozen           | Pengeluaran tahunan untuk produk beku               |
| Detergents_Paper | Pengeluaran tahunan untuk deterjen & kertas         |
| Delicassen       | Pengeluaran tahunan untuk produk delicatessen       |

---

## 4. Langkah Analisis
1. Upload dataset ke Google Colab.
2. Lakukan eksplorasi data (EDA) & pengecekan *missing values*.
3. Standarisasi data menggunakan **StandardScaler**.
4. Tentukan jumlah cluster optimal menggunakan **Metode Elbow**.
5. Terapkan **K-Means Clustering** dengan jumlah cluster optimal.
6. Visualisasi hasil clustering.
7. Simpan hasil ke file `.csv`.

---

## 5. File di Repository
- `Adi_Subhandi_227006516087_UAS_MACHINE...ipynb` → Notebook analisis di Google Colab.
- `Wholesale customers data.csv` → Dataset asli.
- `Wholesale_customers_clustered.csv` → Dataset dengan label cluster hasil analisis.

---

## 6. Output
- Grafik Metode Elbow.
- Scatter plot visualisasi cluster.
- File CSV hasil clustering.

---

**Dibuat oleh:** Adi Subhandi Subiyono  227006516087
**Tahun Ajaran:** 2024/2025
