# Klasifikasi Gambar Cats and Dogs dengan TensorFlow CNN

## Deskripsi
Proyek latihan ini membuat model klasifikasi gambar untuk membedakan dua kelas, yaitu kucing (`cat`) dan anjing (`dog`), menggunakan TensorFlow/Keras dan Convolutional Neural Network (CNN).

Notebook telah dilengkapi penjelasan sebelum setiap bagian dan komentar pada kode penting agar alur program lebih mudah dipahami.

## Dataset yang digunakan
Dataset berasal dari arsip ZIP yang diberikan untuk pengerjaan ini. Hasil pemeriksaan isi arsip menunjukkan:

| Pembagian | Cat | Dog | Total |
|---|---:|---:|---:|
| Training | 95 | 180 | 275 |
| Validasi | 24 | 46 | 70 |
| **Total** | **119** | **226** | **345** |

Struktur folder:
```text
train/
  cat/
  dog/
val/
  cat/
  dog/
```

**Sumber Kaggle:** tautan Kaggle tidak tercantum di dalam arsip yang diunggah. Tambahkan URL halaman Kaggle yang benar jika dosen meminta pencantuman sumber. Jangan menuliskan tautan yang belum dipastikan.

## Teknologi
- Python
- TensorFlow / Keras
- CNN
- NumPy
- Matplotlib
- Scikit-learn
- Google Colab

## Cara menjalankan
1. Download repository ini atau clone ke komputer.
2. Buka [Google Colab](https://colab.research.google.com/).
3. Upload notebook `notebooks/Klasifikasi_Cats_Dogs_CNN_Dengan_Penjelasan.ipynb`.
4. Jalankan cell secara berurutan dari atas ke bawah.
5. Saat diminta, unggah ZIP dataset Cats and Dogs.
6. Tunggu proses training dan evaluasi selesai.
7. Pada bagian pengujian, unggah gambar kucing atau anjing.
8. Simpan hasil evaluasi, grafik, confusion matrix, dan file model jika diminta.

## Tahapan program
1. Import library.
2. Upload dan ekstrak dataset.
3. Membaca gambar dari folder training dan validasi.
4. Menampilkan contoh gambar.
5. Menghitung `class_weight` karena jumlah kelas tidak seimbang.
6. Membuat arsitektur CNN.
7. Melatih model menggunakan EarlyStopping.
8. Menampilkan grafik akurasi dan loss.
9. Mengevaluasi model dengan accuracy, precision, recall, dan confusion matrix.
10. Mencoba prediksi gambar baru.
11. Menyimpan model dalam format `.keras`.

## Struktur repository
```text
cats-dogs-tensorflow/
├── README.md
├── requirements.txt
└── notebooks/
    └── Klasifikasi_Cats_Dogs_CNN_Dengan_Penjelasan.ipynb
```

## Hasil eksperimen
Hasil akurasi dan metrik belum dicantumkan karena notebook perlu dijalankan terlebih dahulu. Setelah training selesai, masukkan hasil aktual ke bagian ini. Jangan menggunakan angka perkiraan.

## Catatan
Dataset berukuran relatif kecil dan distribusi kelas tidak seimbang. Model ini dibuat untuk latihan pembelajaran, sehingga hasil prediksi belum tentu akurat untuk semua jenis gambar.
