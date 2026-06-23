# 📊 Customer Churn Analytics Dashboard

Aplikasi antarmuka web berbasis **Streamlit** yang berfungsi untuk memprediksi probabilitas resiko *customer churn* (pelanggan berhenti berlangganan) secara *real-time*. Proyek ini dikembangkan sebagai bagian dari pemenuhan tugas akhir **Bengkel Koding Universitas Dian Nuswantoro (UDINUS)**.

Sistem kecerdasan buatan ini menggunakan algoritma **Random Forest Classifier** yang telah melewati fase kalibrasi optimal melalui proses *hyperparameter tuning* (50 estimator, min_samples_split=5).

---

## 🚀 Fitur Utama Dashboard

1. **Form Entri Karakteristik Profil Pelanggan**:
   * **Atribut Finansial & Metrik**: Input variabel numerik (Usia, Total Kunjungan, Durasi Sesi, Frekuensi Belanja) yang sudah disesuaikan ke dalam skala global standar industri (**US Dollar**).
   * **Teks Panduan Permanen**: Setiap kolom dilengkapi dengan keterangan takar satuan dan rentang angka logis untuk meminimalkan kesalahan input data (*human error*).
2. **Conditional Dropdown Geografis**:
   * Sistem dropdown dinamis terikat, di mana pilihan **Kota Domisili (City)** akan otomatis menyaring diri secara *live* hanya menampilkan kota yang valid berdasarkan **Negara Asal (Country)** terpilih (USA, UK, Germany, India, Bangladesh).
3. **Intelijen Probabilitas & Visualisasi**:
   * Menampilkan hasil vonis akhir (`LOYAL` atau `CHURN`) lengkap dengan visualisasi grafik batang interaktif (*live bar chart*) yang menggambarkan perbandingan persentase nilai keyakinan (*confidence rate*) model terhadap keputusan tersebut.
4. **Audit Trail Pipeline Data (Behind the Scenes)**:
   * Fitur inspeksi transparansi data untuk kebutuhan akademik/audit program. Membongkar bagaimana data teks dan angka mentah diubah menjadi matriks biner bervariasi (`StandardScaler` & `OneHotEncoder`) hingga membentuk array final 51 dimensi kolom sebelum disorongkan ke model mesin pintar.

---

## 📝 Catatan Kritis & Disclaimer Akademik

Model final Random Forest ini menghasilkan performa akurasi total yang cukup tinggi (berada di kisaran **84%**). Namun, angka akurasi ini dikategorikan sebagai **Pseudo Accuracy (Akurasi Semu)** yang dipicu oleh kondisi ketidakseimbangan kelas target (*imbalanced data*) yang sangat ekstrem pada dataset pelatihan awal (di mana kelompok pelanggan setia mendominasi lebih dari 85% dari total keseluruhan data).

Ketimpangan ini terlihat dari nilai *recall* kelompok kelas churn yang hanya menyentuh angka **0.2457** (model baru mampu menangkap sekitar 24% dari total pelanggan nyata yang berpotensi kabur). Intervensi penyeimbangan data seperti metode **SMOTE** (*Synthetic Minority Over-sampling Technique*) sengaja tidak diimplementasikan pada fase akhir ini demi menjaga konsistensi dimensi data dengan skenario awal lembar modul kerja Bengkel Koding UDINUS. Dokumentasi keterbatasan model ini diakui secara ilmiah dan proses deployment tetap dilanjutkan murni untuk memenuhi kompetensi teknis pembuatan antarmuka aplikasi berbasis *cloud execution*.

---

## 🛠️ Spesifikasi Teknologi & Library

* **Bahasa Pemrograman**: Python 3.12+
* **Framework Interface**: Streamlit
* **Library Analisis & Data Science**: Scikit-Learn, Pandas, NumPy
* **Metode Serialisasi**: Pickle Binary Object

---

## 💻 Panduan Instalasi dan Pengoperasian Lokal

Bagi pengguna klien atau penguji yang ingin menjalankan aplikasi ini secara lokal di komputer pribadi tanpa melalui server Streamlit Cloud, ikuti instruksi teknis berikut:

### 1. Persiapan Folder & Environment
Pastikan folder proyek telah diunduh sepenuhnya dan buka terminal pada direktori kerja tersebut, kemudian buat ruang isolasi environment baru:
```bash
# Membuat virtual environment baru
python -m venv .venv

# Mengaktifkan virtual environment (Windows)
.venv\Scripts\activate

# Mengaktifkan virtual environment (Mac/Linux)
source .venv/bin/activate
