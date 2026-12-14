# **SIMUTEH – Analisis Citra Daun Teh**

## **Deskripsi**

SIMUTEH merupakan proyek Computer Vision untuk melakukan analisis dan klasifikasi mutu citra daun teh (`sehat`, `ringan`, `berat`) berdasarkan kondisi kesehatan, karakteristik morfologi bercak, dan pembelajaran mendalam (*Deep Learning*).

## **Cara Menjalankan**

1. Buka notebook SIMUTEH menggunakan Google Colab atau lingkungan Jupyter lokal.  
2. Hubungkan Google Drive (jika menggunakan Colab) dan pastikan struktur folder `data/`, `src/`, dan `hasil/` tersedia.  
3. Jalankan seluruh sel notebook secara berurutan dari awal menggunakan **Runtime → Run all**.  
4. Hasil pengujian, grafik evaluasi, pedoman anotasi, dan model terlatih tersimpan otomatis pada folder `hasil/`.

## **SEED & Pembagian Dataset**

* **SEED pembangkitan & eksperimen:** `1091`.  
* **Dataset tahap 1 (P1–P10):** 60 citra sintetis ($640 \times 480$) dengan 5 kondisi pencahayaan (`normal`, `gelap`, `terang`, `kontras_rendah`, `bayangan`).  
* **Dataset tahap 2 (P11–P12):** 300 citra sintetis berstrata (100 `sehat`, 100 `ringan`, 100 `berat`), dibagi per objek fisik dengan rasio **60% Latih (180) / 20% Validasi (60) / 20% Uji (60)** (`hasil/pembagian_data.csv`).

## **Parameter Final Praproses**

* Resize: lebar 640 piksel.  
* Gamma: 1.0.  
* CLAHE: clip limit 2.0, tile 8×8.  
* Filter: median 3×3.  
* Penajaman: dinonaktifkan (`tajam_k = 0.0`).

---

## **Ringkasan Hasil P5 – Deteksi Tepi**

Pengujian deteksi tepi (Sobel, Prewitt, LoG, dan Canny) menunjukkan peningkatan Kontras Bercak (KB) pada empat kondisi pencahayaan:

* Bayangan: 5.84 menjadi 10.18.  
* Gelap: 8.94 menjadi 15.32.  
* Kontras rendah: 3.38 menjadi 4.60.  
* Normal: 8.95 menjadi 11.56.  

Pada kondisi terang, KB menurun dari 6.53 menjadi 5.79, dengan simpangan baku kanal R pada daun sehat meningkat 16.37%.

---

## **Praktikum P6 – Morfologi dan Analisis Bercak**

Praktikum P6 membahas segmentasi bercak daun teh menggunakan operasi morfologi, analisis komponen terhubung, pengukuran karakteristik bercak, dan klasifikasi mutu daun.

Tahapan yang dilakukan:
- Segmentasi awal daun dan bercak serta penerapan erosi, dilasi, opening, dan closing.
- Pengujian bentuk dan ukuran *structuring element*.
- Pengukuran luas, keliling, kebulatan, dan rasio aspek bercak pada modul `src/bercak.py` (`analisis_daun()`).

Contoh penggunaan modul analisis bercak:

```python
from praproses import praproses
from bercak import analisis_daun

img_pra = praproses(img, PARAM)
hasil = analisis_daun(img_pra)

print("Jumlah bercak:", hasil["jumlah_bercak"])
print("Persen bercak:", hasil["persen_bercak"], "%")
print("Kelas mutu:", hasil["kelas"])
```

### Hasil Evaluasi P6
- Galat absolut rerata persentase bercak: 0,622.  
- Korelasi persentase prediksi dan acuan: 0,909.  
- Akurasi klasifikasi awal (ambang statis): 85% (tertinggi pada kondisi `terang` 100%, terendah pada `kontras rendah` 67%).

---

## **Praktikum P7 – P10 – Segmentasi Daun, Geometri, dan Ekstraksi Fitur**

Tahapan praproses lanjutan sebelum klasifikasi pembelajaran mesin:
- **Segmentasi Daun & Pemotongan (*Cropping*):** Menghasilkan *mask* daun untuk memisahkan objek daun dari latar belakang serta memotong area daun (`kl.potong_daun_cnn`) agar proporsi bercak tetap terjaga.
- **Normalisasi Geometri & Warna:** Menyamakan orientasi/skala daun serta mengekstraksi fitur warna (ruang HSV & RGB) dan morfologi bercak.
- **6 Fitur Rekayasa Terpilih:** `persen_bercak`, `jumlah_bercak`, `persen_kuning`, `rerata_luas_bercak`, `simpang_H`, dan `simpang_R`.

---

## **Praktikum P11 – Klasifikasi KNN dan SVM (Fitur Rekayasa)**

Praktikum P11 membandingkan algoritma *K-Nearest Neighbors* (KNN) dan *Support Vector Machine* (SVM) menggunakan *pipeline* `StandardScaler` dengan validasi silang berstrata (`StratifiedKFold`) dan pencegahan kebocoran data berbasis ID objek (`StratifiedGroupKFold`).

### Ringkasan Hasil Evaluasi P11
- **Model Optimal:** `SVC(kernel='rbf', C=100, gamma=1)` dengan skor rata-rata F1 makro CV sebesar **$0{,}992 \pm 0{,}017$**.  
- **Kinerja Data Uji (60 citra) & Eksternal P1–P10 (60 citra):** Akurasi **$1{,}000$** dan F1 makro **$1{,}000$** pada seluruh kelas (`sehat`, `ringan`, `berat`).  
- **Analisis Sensitivitas & Ambang Keputusan:**
  - Pencahayaan `terang` (pantulan tulang daun) dan `gelap` (kontras bercak tipis menurun) menghasilkan tingkat keyakinan probabilitas paling rendah pada citra perbatasan.
  - Ambang rendah ($t = -1{,}0$, *recall* sakit $0{,}950$) direkomendasikan untuk skrining awal di kebun, sedangkan ambang tinggi ($t = 1{,}0$, presisi sakit $0{,}880$) direkomendasikan jika keputusan berdampak pada pemotongan harga jual petani.
- **Luaran P11:** Model `hasil/model_svm_p11.joblib`, parameter `hasil/param_klasifikasi.json`, dan dokumen `hasil/pedoman_anotasi.md`.

Contoh inferensi menggunakan model SVM P11:

```python
import joblib
paket = joblib.load("hasil/model_svm_p11.joblib")
kelas, peluang = kl.prediksi_citra(img, paket, PARAM, PB)
print(f"Prediksi: {kelas} | Peluang: {peluang}")
```

---

## **Praktikum P12 – CNN dan Transfer Learning (MobileNetV2)**

Praktikum P12 membandingkan pembelajaran mendalam ujung-ke-ujung (*end-to-end*) pada potongan daun berukuran $128 \times 128$ melawan pendekatan fitur rekayasa P11 pada pembagian data latih (180), validasi (60), dan uji (60) yang identik.

### Perbandingan Seluruh Pendekatan pada Data Uji (Langkah 5.1)

| Model / Pendekatan | F1 Makro Uji | Akurasi Uji | Recall Sehat | Recall Ringan | Recall Berat | F1 60 Citra P1–P10 | Parameter Dilatih | Waktu Latih |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **SVM Fitur Rekayasa (P11)** | **1,000** | **1,000** | **1,00** | **1,00** | **1,00** | **1,000** | 330 | 0,75 detik |
| **TL MobileNetV2 Fine-Tuning (`lr=1e-5`)** | **0,916** | **0,917** | 0,90 | 0,85 | 1,00 | **0,932** | 1.530.243 | 61,42 detik |
| **TL MobileNetV2 Kepala Saja** | 0,811 | 0,817 | 0,85 | 0,60 | 1,00 | 0,778 | 3.843 | 29,64 detik |
| **CNN Sederhana dari Awal** | 0,631 | 0,633 | 0,75 | 0,35 | 0,80 | 0,616 | 103.395 | 50,21 detik |
| **CNN + Augmentasi Geometri** | 0,167 | 0,333 | 0,00 | 1,00 | 0,00 | 0,167 | 103.395 | 17,73 detik |

### Temuan Utama P12 & Keputusan Pendekatan Akhir
- **Efisiensi Data & Komputasi:** Pada dataset terbatas (10–60 daun per kelas), **SVM Fitur Rekayasa** mencapai F1 makro $0{,}967\text{–}1{,}000$ hanya dalam $< 1$ detik di CPU. *Transfer Learning* MobileNetV2 dengan *fine-tuning* 30 lapisan teratas (`lr = 1e-5`) menjadi model *deep learning* terbaik (F1 uji $0{,}916$), sementara laju belajar terlalu besar (`lr = 1e-3`) memicu *catastrophic forgetting* (F1 validasi turun menjadi $0{,}795$).
- **Pentingnya Pemotongan Daun (*Cropping*):** Menggunakan citra utuh $128 \times 128$ tanpa pemotongan daun menurunkan F1 makro uji `TL fine-tuning` dari $0{,}916$ menjadi $0{,}835$ (*recall* sehat turun dari $0{,}90$ ke $0{,}70$) karena bercak ringan menyusut menjadi $1\text{–}4$ piksel.
- **Interpretabilitas (*Explainable AI*):** Analisis peta oklusi (`hasil/p12_peta_oklusi.png`) membuktikan bahwa `TL fine-tuning` memfokuskan keputusannya langsung pada area bercak penyakit, sedangkan `CNN + augmentasi` keliru berfokus pada latar belakang.
- **Keputusan Akhir Proyek:** **Ekstraksi Fitur Rekayasa + SVM RBF (`hasil/model_svm_p11.joblib`)** dipilih sebagai model utama karena unggul dalam akurasi pada data terbatas, efisiensi waktu latih (< 1 detik tanpa GPU), dan interpretabilitas fisik bagi petani/pengepul, sementara **MobileNetV2 Fine-Tuning (`hasil/model_tl_p12.keras`)** disiapkan untuk pengembangan lanjut ketika dataset citra lapangan berskala besar telah terkumpul.
- **Catatan Kejujuran Evaluasi:** Seluruh metrik di atas diperoleh dari dataset sintetis terkontrol dan tidak dapat langsung diklaim sebagai akurasi di kebun nyata tanpa pelatihan ulang dan validasi lapangan.