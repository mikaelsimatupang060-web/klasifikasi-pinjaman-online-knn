# Artificial Intelligence Project

## Klasifikasi Kelayakan Pengajuan Pinjaman Online Menggunakan Algoritma KNN

### 1. Deskripsi Proyek

Proyek ini merupakan implementasi Artificial Intelligence (AI) menggunakan pendekatan Machine Learning dengan algoritma K-Nearest Neighbor (KNN).

Sistem ini dikembangkan untuk melakukan klasifikasi kelayakan pengajuan pinjaman online berdasarkan karakteristik pemohon, seperti usia, penghasilan bulanan, jumlah pinjaman, tenor, dan riwayat kredit.

Dataset yang digunakan terdiri dari 100 data simulasi untuk kebutuhan pembelajaran.

### 2. Tujuan Proyek

- Mempelajari penerapan algoritma KNN dalam Artificial Intelligence.
- Melakukan preprocessing dataset.
- Melakukan training dan testing model.
- Menentukan nilai K terbaik.
- Mengevaluasi performa model.
- Melakukan simulasi prediksi pemohon baru.

### 3. Dataset

Dataset memiliki enam atribut:

| Atribut | Keterangan |
|---|---|
| Usia | Umur pemohon |
| Penghasilan | Penghasilan bulanan |
| Jumlah_Pinjaman | Jumlah pinjaman |
| Tenor | Jangka waktu pinjaman |
| Riwayat_Kredit | Riwayat kredit |
| Status | Layak / Tidak Layak |

### 4. Metode yang Digunakan

Algoritma K-Nearest Neighbor (KNN) merupakan metode Supervised Learning yang melakukan klasifikasi berdasarkan kedekatan jarak antara data baru dan sejumlah tetangga terdekat.

Tahapan pengerjaan:

1. Pembuatan dataset.
2. Preprocessing data.
3. Encoding data kategorikal.
4. Pembagian data training dan testing.
5. Normalisasi menggunakan StandardScaler.
6. Implementasi algoritma KNN.
7. Pencarian nilai K terbaik.
8. Evaluasi model.
9. Pengujian prediksi data baru.

### 5. Tools dan Teknologi

- Python
- Google Colab
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Joblib

### 6. Evaluasi Model

Evaluasi dilakukan menggunakan beberapa metrik:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix

Hasil evaluasi akan didokumentasikan berdasarkan hasil pengujian aktual.

### Confusion Matrix

![Confusion Matrix KNN](images/confusion_matrix.png)

### Grafik Evaluasi Model KNN

![Grafik Evaluasi KNN](images/evaluasi_knn.png)



### 7. Struktur Proyek

```text
klasifikasi-pinjaman-online-knn/
├── Klasifikasi_Pinjaman_KNN.ipynb
├── dataset_pinjaman_online.csv
├── model_knn_pinjaman.pkl
├── README.md
├── requirements.txt
└── images/
```

### 8. Kesimpulan

Proyek ini merupakan penerapan algoritma K-Nearest Neighbor dalam bidang Artificial Intelligence untuk melakukan klasifikasi kelayakan pengajuan pinjaman online.

Dataset yang digunakan merupakan data simulasi dan model ini ditujukan untuk pembelajaran, bukan sebagai sistem penilaian kredit nyata.

## Author

**Michael Simatupang**

Artificial Intelligence Project

Computer Science Student
