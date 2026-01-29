# Analisis dan Prediksi Penyakit Kesehatan

## Deskripsi Proyek

Proyek ini bertujuan untuk melakukan analisis data kesehatan secara komprehensif guna mengidentifikasi pola, tren, serta hubungan antara berbagai indikator kesehatan dengan diagnosis penyakit. Proses analisis mencakup tahap pembersihan data, rekayasa fitur, eksplorasi data (EDA), pengujian statistik, hingga pembangunan model pembelajaran mesin awal untuk prediksi penyakit.

Proyek ini dirancang sebagai studi eksploratif dan prediktif untuk memahami faktor-faktor kesehatan yang berkontribusi terhadap penyakit tertentu.

---

## Persiapan Lingkungan

Untuk menjalankan notebook ini, pastikan Anda telah menginstal pustaka Python berikut:

```bash
pip install pandas numpy matplotlib seaborn scipy scikit-learn imblearn
```

Notebook direkomendasikan untuk dijalankan menggunakan **Google Colab** agar integrasi dengan Google Drive lebih mudah.

---

## Dataset

Dataset yang digunakan adalah:

* **Nama file**: `kesehatan.csv`
* **Lokasi**: `/content/drive/MyDrive/Ambasuki_sbydev/kesehatan.csv`

Pastikan dataset telah terpasang (mounted) dengan benar dari Google Drive sebelum menjalankan notebook.

---

## Cara Menggunakan Notebook

1. Buka notebook ini menggunakan Google Colab.
2. Hubungkan dan pasang Google Drive.
3. Pastikan file `kesehatan.csv` berada pada direktori yang telah ditentukan.
4. Jalankan seluruh sel notebook secara berurutan dari atas ke bawah.

---

## Alur dan Tahapan Analisis

Notebook ini disusun dengan alur analisis sebagai berikut:

### 1. Pemuatan Data & Inspeksi Awal

* Memuat dataset
* Pemeriksaan nilai hilang dan data duplikat
* Identifikasi tipe data setiap fitur

### 2. Pembersihan Data

* Menangani nilai yang hilang
* Menghapus data duplikat
* Menstandarisasi nilai pada fitur kategorikal

### 3. Rekayasa Fitur

* Perhitungan **Body Mass Index (BMI)**
* Pembuatan **Kategori BMI**
* Pembuatan **Kategori Tekanan Darah**

### 4. Analisis Data Eksplorasi (EDA)

* Visualisasi distribusi fitur numerik dan kategorikal
* Analisis tren data
* Distribusi usia berdasarkan jenis penyakit

### 5. Analisis Statistik

* Uji **Chi-Square** untuk mengidentifikasi hubungan antara variabel kategorikal dan diagnosis penyakit
* Variabel yang diuji meliputi:

  * Merokok
  * Diabetes
  * Kolesterol
  * Riwayat Penyakit Keluarga
  * Kategori BMI
  * Kategori Tekanan Darah
  * Aktivitas Fisik

### 6. Pra-pemrosesan untuk Pemodelan

* Pemilihan fitur relevan
* Penskalaan fitur numerik
* Pengkodean fitur kategorikal

### 7. Pelatihan Model

* Penanganan ketidakseimbangan kelas menggunakan **SMOTE**
* Pelatihan model **Regresi Logistik**

### 8. Evaluasi Model

* Evaluasi performa model menggunakan metrik akurasi

---

## Hasil dan Wawasan Utama

Beberapa temuan penting dari analisis ini antara lain:

* **Diabetes** menunjukkan hubungan yang signifikan secara statistik dengan `Diagnosa_Penyakit`.
* **BMI**, khususnya kategori **Obesitas**, memiliki hubungan yang signifikan dengan Diabetes.
* **Aktivitas fisik rendah** dikaitkan dengan peningkatan kasus diabetes, hipertensi, penyakit jantung, dan kolesterol tinggi, terutama pada individu dengan obesitas.
* Variabel berikut tidak menunjukkan hubungan yang signifikan secara statistik dengan `Diagnosa_Penyakit` dalam dataset ini:

  * Merokok
  * Kolesterol
  * Riwayat Penyakit Keluarga
  * Kategori Tekanan Darah
  * Jenis Kelamin

Meskipun demikian, beberapa tren visual tetap teramati, seperti rendahnya aktivitas fisik yang berkorelasi dengan peningkatan risiko kolesterol tinggi.

---

## Catatan

Proyek ini bersifat eksploratif dan hasil model prediksi masih dapat ditingkatkan dengan:

* Penambahan data
* Eksplorasi algoritma lain
* Optimasi hyperparameter

Proyek ini dapat menjadi dasar untuk pengembangan sistem analitik kesehatan yang lebih lanjut.
