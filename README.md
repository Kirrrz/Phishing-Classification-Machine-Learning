# 🛡️ Replikasi AI: Klasifikasi Web Phishing Menggunakan Machine Learning

> **Tugas Akhir Mata Kuliah Kecerdasan Buatan (AI)**  
> Studi Replikasi dan Ekstensi Artikel Ilmiah Terakreditasi SINTA 2: *"Web Phishing Classification using Combined Machine Learning Methods"*.

---

## 👨‍💻 Identitas Mahasiswa
* **Nama**        : Muhamad Alif Farras Syakir
* **NIM**         : 241730009
* **Mata Kuliah** : Kecerdasan Buatan (AI)
* **Dosen**       : Ahmad Tabrani, MTI, ME.
* **Institusi**   : Universitas Islam Negeri Sultan Maulana Hasanuddin Banten

---

## 🎯 Deskripsi Proyek
Proyek ini merupakan pemenuhan tugas akhir berbasis eksperimen komputasional untuk mendeteksi ancaman keamanan siber (*Phishing*). Fokus utama proyek ini adalah mereplikasi kerangka kerja **K-Nearest Neighbors (KNN)** dan **Naive Bayes** dari artikel referensi utama, sekaligus melakukan ekstensi model menggunakan algoritma *Ensemble Learning*, yaitu **Random Forest**.

### ✨ Klaim Kriteria Bonus Poin
Proyek ini mengimplementasikan beberapa pengembangan ekstensif di luar spesifikasi dasar tugas:
1. **Penambahan Metode Pembanding:** Mengimplementasikan algoritma Random Forest untuk mengatasi masalah *underfitting* pada Naive Bayes.
2. **Evaluasi Metrik Lanjutan:** Menambahkan metrik *F1-Score* dan *Area Under the Curve* (AUC) untuk validasi probabilitas model.
3. **Visualisasi Hasil Eksperimen:** Menyertakan visualisasi *Confusion Matrix* secara dinamis menggunakan pustaka `Seaborn`.
4. **Peningkatan Performa:** Model ekstensi (Random Forest) berhasil melampaui performa akurasi metode pada paper asli.

---

## 📂 Struktur Direktori Artefak
Sesuai dengan pedoman tugas, seluruh artefak penelitian telah diorganisasikan dalam struktur berikut:

```text
Muhamad_Alif_Farras_Syakir_241730009_TugasReplikasiAI/
├── Paper_Utama/          # Jurnal orisinal yang direplikasi (SINTA 2)
├── Dataset/              # Phishing Website Dataset (phishing.csv)
├── SourceCode/           # Skrip murni Python (.py)
├── Notebook/             # Notebook interaktif Google Colab (.ipynb)
├── Hasil_Eksperimen/     # Laporan Proposal, Analisis Paper, dan Analisis Hasil (.docx)
├── Gambar_Grafik/        # Visualisasi Confusion Matrix dan Laporan Akurasi (.png)
├── Draft_Jurnal/         # Draft artikel ilmiah final sesuai template JCTA (.pdf & .docx)
├── Video_Demo/           # Rekaman demonstrasi eksekusi kode dan presentasi (.mp4)
└── README.md             # Dokumentasi teknis proyek
```

---

## 🚀 Panduan Eksekusi (Reproducibility)
Proyek ini menggunakan *environment* komputasi awan berbasis Python 3 (`Pandas`, `Scikit-Learn`, `Matplotlib`). Kode dapat direproduksi secara langsung melalui Google Colaboratory.

**Langkah-langkah Eksekusi:**
1. Buka layanan [Google Colab](https://colab.research.google.com/).
2. Pilih menu **File > Upload Notebook**, lalu unggah file `.ipynb` dari direktori `Notebook/`.
3. Pada panel sebelah kiri layar, pilih ikon **Files (Folder)**, kemudian unggah dataset `phishing.csv` dari direktori `Dataset/`.
4. Pastikan baris kode *preprocessing* `pd.read_csv('phishing.csv')` sudah sesuai dengan nama file yang diunggah.
5. Klik menu **Runtime > Run all** (atau gunakan pintasan `Ctrl + F9`).
6. Secara otomatis, sistem akan melatih ketiga model secara berurutan, mengeksekusi komparasi, dan merender grafik *Confusion Matrix*.

---

## 📈 Komparasi Hasil Eksperimen
Evaluasi dilakukan terhadap 2.211 sampel data pengujian (rasio 80:20). Hasil perhitungan metrik menunjukkan disparitas performa yang signifikan antara model mandiri dan model *ensemble*.

| Algoritma | Accuracy | Precision | Recall | F1-Score | AUC |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **K-Nearest Neighbors** | 94.03% | 0.94 | 0.94 | 0.94 | 98.37% |
| **Naive Bayes** | 58.30% | 0.75 | 0.63 | 0.55 | 96.55% |
| **Random Forest (Ekstensi)** | **96.70%** | **0.97** | **0.97** | **0.97** | **99.59%** |

---

### 🏆 Kesimpulan Analisis
Pendekatan *Ensemble Learning* melalui algoritma **Random Forest** sukses menjadi metodologi paling optimal dalam klasifikasi tautan berbahaya. Dengan tingkat akurasi **96.70%** dan metrik AUC menyentuh **99.59%**, model ini memiliki insting diskriminasi probabilitas yang nyaris sempurna, menjadikannya sangat ideal untuk diadopsi pada lapisan arsitektur *Intrusion Detection System* (IDS). 