# Pengaruh Jumlah Dataset terhadap Akurasi Algoritma OCSVM dan KNN dalam Deteksi Anomali pada BETH Dataset

Proyek data mining ini merupakan analisis eksperimental yang bertujuan untuk mengevaluasi dan membandingkan efek penskalaan jumlah baris data terhadap performa deteksi anomali siber. Pengujian dilakukan menggunakan **BETH Dataset** (data riil log audit Linux dan metrik keamanan sistem) dengan mengimplementasikan dua algoritma *machine learning*: **One-Class Support Vector Machine (OCSVM)** dan **k-Nearest Neighbors (k-NN)**.

---

## 🚀 Ringkasan Proyek (Overview)
Pada operasional Security Operations Center (SOC) atau sistem pemantauan keamanan siber, mendeteksi aktivitas anomali (mencurigakan/jahat) dari jutaan log sistem secara *real-time* membutuhkan efisiensi komputasi yang tinggi. 

Proyek ini mensimulasikan skenario tersebut dengan membagi volume data ke dalam tiga skala pengujian: **50.000 (50K)**, **250.000 (250K)**, dan **550.000 (550K)** baris data. Analisis difokuskan untuk melihat *trade-off* antara akurasi model dan beban ukuran data, serta efisiensi reduksi dimensi menggunakan *Principal Component Analysis* (PCA).

### Fitur Utama:
* **Pipeline Data Mining Lengkap:** Mulai dari memuat data (*concatenation*), pembersihan data (*handling missing values*), pemisahan fitur/label, hingga standarisasi nilai.
* **Reduksi Dimensi:** Mengintegrasikan **PCA** untuk mempercepat proses komputasi tanpa kehilangan variansi penting dari log siber.
* **Analisis Komparatif Skala Data:** Eksekusi pengujian secara terpisah di 3 volume data berbeda (**50K**, **250K**, dan **550K**).
* **Visualisasi Hasil:** Menyediakan *Grouped Bar Chart* untuk komparasi metrik evaluasi dan *Confusion Matrix Heatmap* untuk analisis detail deteksi.

---

## 📁 Struktur Dokumen & File
```text
├── dataminingFinal50K.py       # Skrip eksperimen untuk sampel 50.000 data
├── dataminingFinal250K.py      # Skrip eksperimen untuk sampel 250.000 data
├── dataminingFinal550K.py      # Skrip eksperimen untuk sampel 550.000 data
├── TUBES_Data Mining_...pdf    # Laporan Akhir Penelitian Tugas Besar (Bahasa Indonesia)
├── Logbook_Kelompok 10_...pdf  # Logbook dokumentasi progress & pembagian tugas tim
└── system_architecture.png     # Diagram visual alur pengerjaan sistem
