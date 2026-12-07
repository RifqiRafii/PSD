---
jupytext:
  formats: md:myst
  text_representation:
    extension: .md
    format_name: myst
    format_version: 0.13
    jupytext_version: 1.11.5
kernelspec:
  display_name: Python 3
  language: python
  name: python3
---

# Deployment Sistem (Web UI, Docker, ESP32-S3 CAM) & Kesimpulan Akhir

Setelah model mencapai ketahanan 100% baik pada foto ponsel tajam maupun foto simulasi kamera mikrokontroler (**Model 2.1**), tahap akhir proyek adalah membawa model keluar dari notebook menjadi sistem produksi lokal yang mudah dijalankan (**ShoeSense Web UI + Docker**) dan terhubung langsung dengan kamera perangkat keras **ESP32-S3 CAM**.

---

## 1. Arsitektur Aplikasi Web — ShoeSense (FastAPI)

Aplikasi web dibangun di folder `webapp/` menggunakan backend **FastAPI** (`webapp/app.py`) dan antarmuka responsif berbasis HTML/CSS/JavaScript (`webapp/static/`).

### 1.1 Fitur Utama Antarmuka Web
- **Multi-Model Registry (3 Model Dapat Dipilih)**: Pengguna dapat berpindah secara langsung antar tiga model terlatih dengan default otomatis ke model paling tangguh:
  1. `pure_yolo_v2` *(default)* — **Pure YOLO v2 (ESP32-Ready)** (`pure_yolo_v2_best.pt`)
  2. `model21_ml` — **Model 2.1 ML (SVM RBF)** (`yolov8n-cls.pt` + `best_model21_ml.pkl`)
  3. `model20_ml` — **Model 2.0 Lama (Logistic Regression)** (`yolov8n-cls.pt` + `best_model2_ml.pkl`)
- **Tiga Sumber Input Citra**:
  1. Unggah berkas (*drag & drop*, batas 10 MB, sisi terpanjang otomatis dibatasi 1.600 px).
  2. Kamera langsung dari browser (*webcam* laptop atau kamera ponsel, termasuk tombol ganti kamera).
  3. Integrasi langsung kamera **ESP32-S3 CAM** melalui tab **ESP32-CAM** (mode jepret manual maupun pantau otomatis berkala).
- **Deteksi Ketajaman/Blur Otomatis**: Backend menghitung skor ketajaman (*blur sharpness threshold* `45.0`) untuk memberi informasi kualitas fokus gambar kepada pengguna.
- **Contoh Gambar Validasi**: Menyediakan sampel acak dari folder `model2.0/dataset_yolo_cls/val` agar pengguna dapat menguji sistem seketika tanpa menyiapkan foto sendiri.

### 1.2 Daftar Endpoint REST API

| Method | Endpoint | Fungsi |
|:---:|:---|:---|
| `GET` | `/` | Menampilkan halaman utama Web UI ShoeSense |
| `GET` | `/api/health` | Pemeriksaan kesehatan layanan & ketersediaan berkas artefak model |
| `GET` | `/api/info` | Metadata model aktif, daftar model tersedia, dan skor benchmark |
| `GET` | `/api/samples` | Mengembalikan daftar 6 gambar contoh acak dari data validasi |
| `POST` | `/api/predict` | Menerima gambar (`multipart/form-data`), menjalankan inferensi, mengembalikan label, probabilitas, dan latensi (ms) |
| `GET` | `/api/esp32/discover` | Memindai perangkat ESP32-S3 CAM via UDP broadcast (`port 4210`), AP `192.168.4.1`, dan mDNS `shoesense-cam.local` |
| `GET` | `/api/esp32/camera/status` | Mengambil telemetri ESP32 (ID perangkat, IP STA/AP, RSSI Wi-Fi, status kamera) |
| `GET` | `/api/esp32/camera/snapshot` | Mengambil pratinjau JPEG langsung dari kamera ESP32 |
| `POST` | `/api/esp32/camera/analyze` | Menarik foto dari ESP32 → menjalankan klasifikasi → mengirim perintah LED peringatan ke ESP32 |
| `GET` | `/api/esp32/latest` | Riwayat prediksi dan foto terakhir dari ESP32 |

---

## 2. Kontainerisasi dengan Docker & Docker Compose

Agar sistem berjalan konsisten di berbagai sistem operasi tanpa masalah konflik versi Python/PyTorch, aplikasi dikemas dalam `Dockerfile` berbasis **`python:3.11-slim-bookworm`** dan `docker-compose.yml`:

- Menggunakan **PyTorch CPU-only** untuk menjaga ukuran *image* tetap ringkas.
- Menyertakan seluruh artefak model terlatih (`yolov8n-cls.pt`, `best_model2_ml.pkl`, `best_model21_ml.pkl`, `pure_yolo_v2_best.pt`) dan sampel validasi di dalam container.
- Berjalan pada port **8087** dilengkapi `HEALTHCHECK` otomatis ke `http://127.0.0.1:8087/api/health` setiap 30 detik.

```bash
# Membangun dan menjalankan layanan ShoeSense di port 8087
docker compose up -d --build
```

---

## 3. Integrasi Perangkat Keras IoT — ESP32-S3 CAM (Flash 1x Universal)

Integrasi perangkat keras di folder `esp32/` dirancang menggunakan arsitektur **Pull Mode + Auto-Discovery** agar firmware **cukup di-flash satu kali** ke papan **ESP32-S3 CAM (OV2640)** dan dapat langsung dipakai oleh banyak kelompok di laptop masing-masing tanpa memodifikasi kode Arduino maupun mengubah pengaturan Windows Firewall.

```{mermaid}
sequenceDiagram
    participant UI as Laptop (Web UI ShoeSense + FastAPI)
    participant ESP as ESP32-S3 CAM (OV2640 · Flash 1x)

    UI->>ESP: 1. Cari Otomatis (UDP :4210 / mDNS / AP 192.168.4.1)
    ESP-->>UI: Balas device_id, IP aktif, status kamera
    UI->>ESP: 2. GET /capture (Tarik foto JPEG segar)
    ESP-->>UI: Kirim frame JPEG (VGA 640x480)
    Note over UI: 3. Inferensi Lokal (Model 2.1 / Pure YOLO v2)
    UI->>ESP: 4. GET /led?state=messy atau clean
    ESP-->>UI: Aktifkan/Matikan LED Peringatan (dan Buzzer opsional)
```

### Tiga Jalur Koneksi Anti-Gagal
1. **Hotspot Bawaan ESP32 (*Access Point*)**: ESP32 memancarkan Wi-Fi `ShoeSense-CAM` dengan IP tetap **`192.168.4.1`**. Jalur ini kebal terhadap *Client Isolation* Wi-Fi kampus dan berjalan 100% luring (*offline*) karena inferensi terjadi di laptop.
2. **UDP Broadcast Auto-Discovery (`port 4210`)**: Saat ESP32 dan laptop berada di jaringan Wi-Fi kelas yang sama, tombol **Cari Otomatis** pada Web UI menemukan alamat IP terbaru secara instan.
3. **mDNS Hostname (`shoesense-cam.local`)**: Menyediakan alamat tetap yang mudah diingat meski IP DHCP berubah, disertai portal konfigurasi Wi-Fi tersimpan di NVS (*Non-Volatile Storage*) tanpa *flash* ulang.

---

## 4. Ringkasan Evolusi Performa Lintas Iterasi

Tabel berikut merangkum seluruh perjalanan eksperimen proyek **Messy Shoe CV** dari awal hingga tahap produksi:

| Iterasi | Pendekatan & Representasi Fitur | Model Terbaik | Validasi CV (Train) | Holdout Asli (HP) | Simulasi Low-Res | Simulasi ESP32 (Blur+Abu) |
|:---|:---|:---|---:|---:|---:|---:|
| **Model 1.0** | Handcrafted **RGB (9) + GLCM (5)** = 14 fitur | K-NN Tuned (`k=11, p=1`) | 72,79% *(baseline 71,38% ± 6,73%)* | 75,00% *(baseline 83,33%)* | — | — |
| **Hybrid (`model.yolo`)** | Handcrafted **RGB + GLCM + HOG + LBP** = 33 fitur *(Ablation E5)* | SVM (RBF) (`C=100, γ=0.01`) | 81,94% ± 10,52% | 71,79% *(split 80/20, 39 uji)* | — | — |
| **Model 2.0 (ML)** | **YOLOv8 Deep Embeddings (256-dim)** + ML | Logistic Regression | **94,29% ± 3,12%** | **100,00%** (36/36) | 88,89% | 58,33% |
| **Pure YOLO v1** | **End-to-End YOLOv8n-cls** (158 train asli) | YOLOv8n-cls | — | **100,00%** (36/36) | **100,00%** | 61,11% |
| **Model 2.1 (ML)** | **YOLOv8 Deep Embeddings (256-dim)** pada 632 train multi-skenario | **SVM RBF (`C=2.0`)** | **92,90% ± 3,58%** *(GroupKFold)* | **100,00%** (36/36) | **100,00%** (36/36) | **100,00%** (36/36) |
| **Pure YOLO v2** | **End-to-End YOLOv8n-cls** fine-tuned pada 632 train multi-skenario | **YOLOv8n-cls v2** | — | **100,00%** (36/36) | **100,00%** (36/36) | **100,00%** (36/36) |

---

## 5. Keterbatasan & Rekomendasi Pengembangan Lanjutan

Meskipun hasil pada holdout test dan simulasi ESP32 mencapai akurasi 100%, beberapa keterbatasan penting perlu dicatat secara objektif:

1. **Ukuran Dataset Relatif Kecil (194 Citra Asli / 58 Grup)**: Ukuran holdout test hanya 36 citra (13 grup unik). Meskipun pembagian bebas kebocoran grup (*Stratified Group Split*) telah ditegakkan, performa di lingkungan rak sepatu yang benar-benar baru (pencahayaan ekstrem, sudut kamera dari atas, jenis rak berbeda) tetap perlu diuji dengan dataset lapangan yang lebih besar.
2. **Keberadaan 9 Grup Duplikat pada Dataset Mentah**: Audit hash MD5 mendeteksi 19 berkas duplikat dalam kelas yang sama; pada pengumpulan data versi berikutnya, deduplikasi sebaiknya dilakukan sebelum pelatihan.
3. **Evaluasi Kamera ESP32 Berbasis Simulasi Sintetis**: Ketahanan Model 2.1 dibuktikan pada simulasi degradasi OV3660/OV2640 (`val_lowres`, `val_esp32`). Langkah lanjutan yang disarankan adalah mengumpulkan minimal 100–200 foto langsung dari perangkat ESP32-S3 CAM nyata di lokasi rak sepatu sebagai set validasi lapangan (*real-world test set*).
4. **Klasifikasi Tingkat Citra vs Deteksi Objek Sepatu**: Sistem saat ini menilai kondisi keseluruhan rak (berantakan vs rapi). Apabila di masa depan diperlukan penghitungan jumlah sepatu atau penandaan posisi sepatu yang keluar dari rak, dataset perlu diberi anotasi *bounding box* kelas `shoe` agar Mode 2 YOLO Object Detection dapat diaktifkan.

---

## 6. Kesimpulan Akhir

1. **Keterbatasan Fitur Handcrafted Terbukti Secara Empiris**: Fitur tradisional warna RGB dan tekstur GLCM (Model 1.0, 14 fitur) maupun perluasannya dengan HOG dan LBP (Hybrid E5, 33 fitur) mencapai akurasi uji di kisaran **71,79%–75,00%**. Hal ini disebabkan warna dan tekstur lantai/rak yang sangat mirip antar kelas, sehingga informasi struktural dan orientasi objek sepatu tidak tertangkap optimal.
2. **Pergeseran ke YOLOv8 Meningkatkan Akurasi Secara Dramatis**: Memanfaatkan backbone *deep learning* **YOLOv8n-cls**—baik melalui ekstraksi 256 *deep latent embeddings* + Logistic Regression (**Model 2.0**, ukuran classifier hanya ~9,5 KB) maupun pelatihan *end-to-end* (**Pure YOLO v1**)—meningkatkan akurasi holdout test (36 citra bebas *data leakage*) menjadi **100,00% (Precision 100%, Recall 100%, F1 100%)**.
3. **Adaptasi *Domain Shift* Sangat Krusial untuk Deployment IoT**: Pengujian silang membuktikan bahwa model yang sempurna pada foto ponsel (100%) dapat anjlok drastis ke **58,33%–61,11%** saat menerima foto buram, beresolusi rendah, dan berona pucat khas kamera ESP32-CAM. Pelatihan ulang dengan simulasi 4 skenario degradasi pada **Model 2.1 ML (SVM RBF C=2.0)** dan **Pure YOLO v2** berhasil memulihkan ketahanan ke **100,00%** di seluruh skenario (`val_orig`, `val_lowres`, dan `val_esp32`) tanpa mengorbankan performa pada foto tajam.
4. **Sistem Siap Pakai *End-to-End***: Seluruh hasil pemodelan berhasil diintegrasikan ke dalam aplikasi web **ShoeSense (FastAPI + Docker port 8087)** dan firmware universal **ESP32-S3 CAM (Pull Mode + Auto-Discovery)**, sehingga proyek tidak berhenti pada eksperimen notebook melainkan terwujud menjadi purwarupa sistem pemantau kerapian rak sepatu otomatis yang utuh.
