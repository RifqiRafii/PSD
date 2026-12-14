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

# Deployment Sistem (Web UI, Mode Jaga Lab, Docker, ESP32-CAM) & Kesimpulan Akhir

Setelah model mencapai ketahanan 100% baik pada foto ponsel tajam maupun foto simulasi kamera mikrokontroler (**Model 2.1**), tahap akhir proyek adalah membawa model keluar dari notebook menjadi sistem operasional laboratorium yang nyata manfaatnya (**ShoeSense Web UI + Mode Jaga Lab + Docker port 8087**) serta terhubung langsung dengan kamera perangkat keras **ESP32-CAM / ESP32-S3 CAM**.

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
  3. Integrasi kamera **ESP32-CAM** melalui tab **ESP32-CAM** dengan dua mode: **Jepret & Analisis (Manual)** dan **Mode Jaga Lab (Otomatis Berbasis Deteksi Orang Masuk)**.
- **Notifikasi PC Admin (Audio Rekaman MP3/WAV + Desktop Notification)**:
  - Admin lab dapat mengunggah rekaman suara peringatan sendiri (format `.mp3`, `.wav`, `.ogg`, `.m4a`, `.webm`, maks 5 MB—misalnya rekaman *"Perhatian, tolong sepatu dirapikan terlebih dahulu"*), mengujinya lewat tombol **Tes Suara**, atau kembali ke bunyi *chime* bawaan.
  - Dilengkapi **Desktop Notification** (pop-up sistem operasi tetap muncul meski browser diminimalkan), banner peringatan merah di dashboard, toggle *Mute/Unmute*, dan *cooldown* anti-spam.
- **Dashboard Statistik & Laporan Ketertiban Lab**:
  - Menampilkan 4 indikator harian secara langsung: **Kunjungan Hari Ini**, jumlah **Rapi**, jumlah **Berantakan**, dan **Skor Kerapian Lab (%)**.
  - Riwayat kejadian disimpan persisten ke `webapp/data/guard_log.json` (lengkap dengan label pemicu `Jaga Auto` vs `Manual`) serta dapat diunduh sebagai laporan **CSV (UTF-8 BOM)** yang siap dibuka langsung di Microsoft Excel.
- **Deteksi Ketajaman/Blur Otomatis & Sampel Validasi**: Backend menghitung varians Laplacian (*blur sharpness threshold* `45.0`) untuk memberi peringatan foto buram, serta menyediakan 6 sampel acak dari `model2.0/dataset_yolo_cls/val`.

### 1.2 Daftar Endpoint REST API

| Method | Endpoint | Fungsi |
|:---:|:---|:---|
| `GET` | `/` | Menampilkan halaman utama Web UI ShoeSense |
| `GET` | `/api/health` | Pemeriksaan kesehatan layanan, ketersediaan model sepatu, `yolov8n.pt`, dan audio admin |
| `GET` | `/api/info` | Metadata model aktif, daftar model tersedia, dan skor benchmark |
| `GET` | `/api/samples` | Mengembalikan daftar 6 gambar contoh acak dari data validasi |
| `POST` | `/api/predict` | Menerima gambar (`multipart/form-data`), menjalankan inferensi, mengembalikan label, probabilitas, dan latensi (ms) |
| `GET` | `/api/esp32/discover` | Memindai perangkat ESP32-CAM via UDP broadcast (`port 4210`), AP `192.168.4.1`, dan mDNS `shoesense-cam.local` |
| `GET` | `/api/esp32/camera/status` | Mengambil telemetri ESP32 (ID perangkat, IP STA/AP, RSSI Wi-Fi, status kamera) |
| `GET` | `/api/esp32/camera/snapshot` | Mengambil pratinjau JPEG langsung dari kamera ESP32 |
| `POST` | `/api/esp32/camera/analyze` | Menarik foto bersih dari ESP32 → klasifikasi sepatu → perbarui LED ESP32 → simpan ke log & statistik |
| `POST` | `/api/esp32/guard/tick` | **Mode Jaga Lab (Tahap 1):** menarik 1 frame ringan dari ESP32 & menjalankan deteksi orang (`yolov8n.pt`) di PC Server |
| `GET` | `/api/esp32/guard/frame` | Menampilkan pratinjau frame pantau terakhir tanpa mengirim request tambahan ke ESP32 |
| `POST` | `/api/esp32/guard/test-person` | Pengujian deteksi orang Tahap 1 (`yolov8n.pt`) pada gambar unggahan |
| `GET` | `/api/esp32/latest` | Riwayat tangkapan terakhir, foto terbaru, dan statistik harian ketertiban lab |
| `GET` | `/api/esp32/stats` | Ringkasan statistik ketertiban harian (*total*, *rapi*, *berantakan*, *skor kerapian %*) |
| `GET` | `/api/esp32/history/export` | Mengunduh seluruh log ketertiban lab dalam format **CSV (UTF-8 BOM)** |
| `DELETE` | `/api/esp32/history` | Mereset riwayat log ketertiban lab tersimpan |
| `GET/POST/DELETE` | `/api/admin/alert-audio` | Memutar, mengunggah, atau menghapus file audio peringatan rekaman admin (`.mp3`/`.wav`/`.ogg`/`.m4a`) |
| `GET` | `/api/admin/alert-audio/meta` | Metadata file audio peringatan yang sedang aktif di server |

---

## 2. Mode Jaga Lab — Arsitektur *Two-Stage Computer Vision* (Ramah Suhu ESP32)

Pada iterasi awal, mode otomatis masih berupa *timer* sederhana setiap 5 detik yang langsung memotret dan mengklasifikasikan rak sepatu meskipun ruangan sedang kosong—atau justru memotret saat kaki/badan pengunjung masih menghalangi rak. Berdasarkan hasil evaluasi asistensi, mekanisme tersebut diperbarui menjadi **Mode Jaga Lab berbasis deteksi kedatangan orang (*event-driven*)** menggunakan arsitektur **Two-Stage Computer Vision**:

1. **Tahap 1 — Deteksi Orang (`webapp/models/yolov8n.pt` di PC Server):**
   - Menggunakan bobot *pretrained* **YOLOv8n (COCO)** khusus kelas `person` (`classes=[0]`, `imgsz=320`, ambang batas default `35%`) yang dibundel lokal di proyek (~6,25 MB) sehingga berjalan **100% luring (*offline*)** tanpa perlu mencari dataset orang baru maupun melatih ulang.
   - **Keamanan Termal ESP32-CAM (*Anti-Panas*):** ESP32 tidak melakukan *video streaming* MJPEG (15–30 FPS) dan tidak menjalankan komputasi AI. PC Server hanya menarik 1 snapshot ringan tiap **2 detik** (0,5 FPS, ~50× lebih ringan daripada *streaming*), dan setiap 1 *tick* hanya memicu tepat 1 request `/capture` karena pratinjau UI dilayani ulang dari cache server (`/api/esp32/guard/frame`).
2. **Tahap 2 — Klasifikasi Sepatu (`Pure YOLO v2` / `Model 2.1`) Setelah Orang Masuk Lab:**
   - Saat orang terdeteksi di depan rak (ditampilkan *bounding box* kuning `Orang XX%` pada pratinjau), sistem **menahan capture** sampai orang selesai melepas sepatu dan masuk ke dalam lab (`person_count == 0` selama jeda stabilisasi default **3 detik**).
   - Klasifikasi sepatu dan pencatatan riwayat **hanya dijalankan 1 kali per kejadian masuk** pada foto rak yang sudah kosong dan bersih.

```{mermaid}
stateDiagram-v2
    [*] --> SIAGA
    SIAGA --> ORANG_TERDETEKSI: YOLOv8n mendeteksi person >= 1
    ORANG_TERDETEKSI --> ORANG_TERDETEKSI: Orang masih di depan rak (tahan capture)
    ORANG_TERDETEKSI --> MENUNGGU_MASUK: person = 0 (orang masuk lab)
    MENUNGGU_MASUK --> ORANG_TERDETEKSI: Muncul orang lagi sebelum jeda selesai
    MENUNGGU_MASUK --> MENGANALISIS: Area kosong selama N detik (default 3 dtk)
    MENGANALISIS --> PERINGATAN: Hasil = BERANTAKAN
    MENGANALISIS --> CATAT_RAPI: Hasil = RAPI
    PERINGATAN --> PENDINGINAN: Putar MP3/WAV + Desktop Notif + LED ON
    CATAT_RAPI --> PENDINGINAN: Catat log rapi + LED OFF
    PENDINGINAN --> SIAGA: Selesai cooldown (default 15 dtk)
```

### Pengaturan Operasional PC Admin
- **Interval Cek ESP32:** `1.5` / `2` *(default, aman & dingin)* / `3` detik *(ekstra dingin)*.
- **Waktu Tunggu Orang Masuk (*Settling*):** `2` / `3` *(default)* / `5` / `8` detik.
- **Cooldown Suara & Re-trigger:** `10` / `15` *(default)* / `30` detik agar peringatan tidak berulang terlalu cepat.
- **Sensitivitas Deteksi Orang:** `30%` *(Tinggi)* / `35%` *(Normal)* / `45%` *(Ketat)*.
- **Output Suara Kompatibel Docker:** Karena aplikasi berjalan di dalam container Docker Linux yang tidak terhubung langsung ke speaker host, pemutaran file MP3/WAV dan *Desktop Notification* dijalankan langsung melalui browser di **PC Admin** (otomatis membuka izin audio dan notifikasi saat tombol **Mulai Mode Jaga Lab** ditekan).

---

## 3. Kontainerisasi dengan Docker & Docker Compose (Port 8087)

Agar sistem mudah di-deploy dan berjalan konsisten di berbagai sistem operasi tanpa konflik versi Python/PyTorch, proyek menyediakan file **`Dockerfile`**, **`docker-compose.yml`**, **`requirements.txt`**, dan **`.dockerignore`** di root proyek:

- **Base Image & PyTorch CPU-Only:** Berbasis `python:3.11-slim-bookworm` dengan pustaka sistem OpenCV (`libgl1`, `libglib2.0-0`, `libgomp1`, dll.) serta instalasi `torch` & `torchvision` versi **CPU-only** agar ukuran *image* tetap ringkas.
- **Kompatibilitas Serialisasi Model:** `requirements.txt` mengunci `scikit-learn==1.6.1` dan `numpy>=2.0.0,<3` sesuai format serialisasi berkas `.pkl` (`numpy._core`) agar seluruh model bebas dari galat *unpickling*.
- **100% Siap Luring (*Offline-Ready*):** Membundel seluruh artefak model sepatu (`yolov8n-cls.pt`, `best_model2_ml.pkl`, `best_model21_ml.pkl`, `pure_yolo_v2_best.pt`), detektor orang Tahap 1 (`webapp/models/yolov8n.pt`), serta sampel validasi; `.dockerignore` memangkas *build context* dari ~2,6 GB menjadi ~125 MB.
- **1 Port Terbuka & Volume Persisten:** Mengekspos 1 port saja (**`8087:8087`**) lengkap dengan `HEALTHCHECK` ke `http://127.0.0.1:8087/api/health` setiap 30 detik, serta volume persisten **`shoesense_data:/app/webapp/data`** sehingga rekaman audio MP3/WAV dan log ketertiban harian (`guard_log.json`) tetap tersimpan saat container di-restart.

```bash
# Membangun dan menjalankan layanan ShoeSense di port 8087
docker compose up -d --build
```

---

## 4. Integrasi Perangkat Keras IoT — ESP32-S3 CAM (Flash 1x Universal)

Integrasi perangkat keras di folder `esp32/` dirancang menggunakan arsitektur **Pull Mode + Auto-Discovery** agar firmware **cukup di-flash satu kali** ke papan **ESP32-CAM / ESP32-S3 CAM (OV2640/OV3660)** dan dapat langsung dipakai tanpa memodifikasi kode Arduino maupun membuka port masuk di Windows Firewall.

```{mermaid}
sequenceDiagram
    participant Admin as PC Admin (Web UI + FastAPI + Docker :8087)
    participant ESP as ESP32-CAM (Pull Mode · Flash 1x)

    Admin->>ESP: 1. Cari Otomatis (UDP :4210 / mDNS / AP 192.168.4.1)
    ESP-->>Admin: Balas device_id, IP aktif, status kamera
    loop Mode Jaga Lab (tiap 2 dtk · ramah suhu)
        Admin->>ESP: 2. GET /capture (frame pantau ringan)
        ESP-->>Admin: Kirim 1 frame JPEG (VGA 640x480)
        Note over Admin: Tahap 1: Deteksi Orang (YOLOv8n offline)
    end
    Note over Admin: Orang terdeteksi -> Tunggu orang masuk lab (3 dtk)
    Admin->>ESP: 3. GET /capture (foto bersih area rak kosong)
    ESP-->>Admin: Kirim frame JPEG bersih
    Note over Admin: Tahap 2: Klasifikasi Sepatu (Pure YOLO v2 / Model 2.1)
    Admin->>ESP: 4. GET /led?state=messy atau clean
    ESP-->>Admin: Aktifkan/Matikan LED Peringatan (dan Buzzer opsional)
    Note over Admin: Jika BERANTAKAN: Putar MP3/WAV + Desktop Notif + Catat Log CSV
```

### Tiga Jalur Koneksi Anti-Gagal
1. **Hotspot Bawaan ESP32 (*Access Point*)**: ESP32 memancarkan Wi-Fi `ShoeSense-CAM` dengan IP tetap **`192.168.4.1`**. Jalur ini kebal terhadap *Client Isolation* Wi-Fi kampus dan berjalan **100% luring (*offline*)** karena baik `yolov8n.pt` (Tahap 1) maupun model klasifikasi sepatu (Tahap 2) tersimpan lokal di PC/Docker.
2. **UDP Broadcast Auto-Discovery (`port 4210`)**: Saat ESP32 dan laptop berada di jaringan Wi-Fi lab yang sama, tombol **Cari Otomatis** pada Web UI menemukan alamat IP terbaru secara instan.
3. **mDNS Hostname (`shoesense-cam.local`)**: Menyediakan alamat tetap meski IP DHCP berubah, disertai portal konfigurasi Wi-Fi tersimpan di NVS (*Non-Volatile Storage*) tanpa *flash* ulang.

---

## 5. Ringkasan Evolusi Performa Lintas Iterasi

Tabel berikut merangkum seluruh perjalanan eksperimen model klasifikasi sepatu **Messy Shoe CV** dari awal hingga tahap produksi:

| Iterasi | Pendekatan & Representasi Fitur | Model Terbaik | Validasi CV / Epoch | Holdout Asli (HP) | Simulasi Low-Res | Simulasi ESP32 (Blur+Abu) |
|:---|:---|:---|---:|---:|---:|---:|
| **Model 1.0** | Handcrafted **RGB (9) + GLCM (5)** = 14 fitur | K-NN Tuned (`k=11, p=1`) | 72,79% *(baseline 71,38% ± 6,73%)* | 75,00% *(baseline 83,33%)* | — | — |
| **Hybrid (`model.yolo`)** | Handcrafted **RGB + GLCM + HOG + LBP** = 33 fitur *(Ablation E5)* | SVM (RBF) (`C=100, γ=0.01`) | 81,94% ± 10,52% | 71,79% *(split 80/20, 39 uji)* | — | — |
| **Model 2.0 (ML)** | **YOLOv8 Deep Embeddings (256-dim)** + ML | Logistic Regression | **94,29% ± 3,12%** *(5-Fold CV)* | **100,00%** (36/36) | 88,89% | 58,33% |
| **Pure YOLO v1** | **End-to-End YOLOv8n-cls** (158 train asli) | YOLOv8n-cls | 97,2% – 100% *(val)* | **100,00%** (36/36) | **100,00%** | 61,11% |
| **Model 2.1 (ML)** | **YOLOv8 Deep Embeddings (256-dim)** pada 632 train multi-skenario | **SVM RBF (`C=2.0`)** | **92,90% ± 3,58%** *(GroupKFold)* | **100,00%** (36/36) | **100,00%** (36/36) | **100,00%** (36/36) |
| **Pure YOLO v2** | **End-to-End YOLOv8n-cls** fine-tuned pada 632 train multi-skenario (6 epoch) | **YOLOv8n-cls v2** | **97,22% – 100,00%** *(top-1 val/epoch)* | **100,00%** (36/36) | **100,00%** (36/36) | **100,00%** (36/36) |

> **Catatan Detektor Orang Tahap 1 (`yolov8n.pt`):** Komponen deteksi kehadiran manusia pada *Mode Jaga Lab* menggunakan bobot *pretrained* resmi Ultralytics **YOLOv8n (COCO)** tanpa pelatihan ulang (patokan resmi COCO `val2017` sebesar `37,3% mAP50-95` pada 80 kelas, dijalankan khusus kelas `person` pada `imgsz=320`). Evaluasi akurasi *holdout* 100% di atas secara khusus mengukur performa **Tahap 2 (klasifikasi kondisi susunan sepatu)**.

---

## 6. Keterbatasan & Rekomendasi Pengembangan Lanjutan

Meskipun hasil pada holdout test dan simulasi ESP32 mencapai akurasi 100%, beberapa keterbatasan penting perlu dicatat secara objektif:

1. **Ukuran Dataset Relatif Kecil (194 Citra Asli / 58 Grup)**: Ukuran holdout test hanya 36 citra (13 grup unik). Meskipun pembagian bebas kebocoran grup (*Stratified Group Split*) telah ditegakkan, performa di lingkungan rak sepatu yang benar-benar baru (pencahayaan ekstrem, sudut kamera dari atas, jenis rak berbeda) tetap perlu diuji dengan dataset lapangan yang lebih besar.
2. **Keberadaan 9 Grup Duplikat pada Dataset Mentah**: Audit hash MD5 mendeteksi 19 berkas duplikat dalam kelas yang sama; pada pengumpulan data versi berikutnya, deduplikasi sebaiknya dilakukan sebelum pelatihan.
3. **Evaluasi Kamera ESP32 Berbasis Simulasi Sintetis**: Ketahanan Model 2.1 dibuktikan pada simulasi degradasi OV3660/OV2640 (`val_lowres`, `val_esp32`). Langkah lanjutan yang disarankan adalah mengumpulkan minimal 100–200 foto langsung dari perangkat ESP32-CAM nyata di lokasi rak sepatu lab sebagai set validasi lapangan (*real-world test set*).
4. **Polling Kamera Tahap 1 vs Sensor Fisik Kehadiran**: Meskipun polling 1 frame tiap 2 detik sudah jauh lebih ringan dibanding *video streaming*, kamera tetap bekerja ringan saat ruangan kosong. Untuk membuat beban kamera benar-benar 0% saat sepi, pengembangan lanjutan dapat menambahkan sensor fisik **PIR (HC-SR501/AM312)** atau **Ultrasonik (HC-SR04)** pada pin GPIO ESP32 sebagai pemicu kedatangan orang.
5. **Klasifikasi Tingkat Citra vs Deteksi Objek Sepatu**: Sistem saat ini menilai kondisi keseluruhan rak (berantakan vs rapi). Apabila di masa depan diperlukan penghitungan jumlah sepatu atau penandaan posisi sepatu yang keluar dari rak, dataset perlu diberi anotasi *bounding box* kelas `shoe`.

---

## 7. Kesimpulan Akhir

1. **Keterbatasan Fitur Handcrafted Terbukti Secara Empiris**: Fitur tradisional warna RGB dan tekstur GLCM (Model 1.0, 14 fitur) maupun perluasannya dengan HOG dan LBP (Hybrid E5, 33 fitur) mencapai akurasi uji di kisaran **71,79%–75,00%**. Hal ini disebabkan warna dan tekstur lantai/rak yang sangat mirip antar kelas, sehingga informasi struktural dan orientasi objek sepatu tidak tertangkap optimal.
2. **Pergeseran ke YOLOv8 Meningkatkan Akurasi Secara Dramatis**: Memanfaatkan backbone *deep learning* **YOLOv8n-cls**—baik melalui ekstraksi 256 *deep latent embeddings* + Logistic Regression (**Model 2.0**, CV **94,29%**, ukuran classifier ~9,5 KB) maupun pelatihan *end-to-end* (**Pure YOLO v1**)—meningkatkan akurasi holdout test (36 citra bebas *data leakage*) menjadi **100,00% (Precision 100%, Recall 100%, F1 100%)**.
3. **Adaptasi *Domain Shift* Sangat Krusial untuk Deployment IoT**: Pengujian silang membuktikan bahwa model yang sempurna pada foto ponsel (100%) dapat anjlok drastis ke **58,33%–61,11%** saat menerima foto buram, beresolusi rendah, dan berona pucat khas kamera ESP32-CAM. Pelatihan ulang dengan simulasi 4 skenario degradasi pada **Model 2.1 ML (SVM RBF C=2.0, CV 92,90%)** dan **Pure YOLO v2 (val/epoch 97,22%–100,00%)** berhasil memulihkan ketahanan ke **100,00%** di seluruh skenario (`val_orig`, `val_lowres`, dan `val_esp32`) tanpa mengorbankan performa pada foto tajam.
4. **Sistem Siap Pakai & Bermanfaat Nyata untuk Operasional Lab**: Seluruh pipeline berhasil diintegrasikan ke dalam **ShoeSense (FastAPI + Docker port 8087)** dan **ESP32-CAM Universal** dengan **Mode Jaga Lab (*Two-Stage CV*: deteksi orang masuk → tunggu area kosong → klasifikasi sepatu)**, **notifikasi suara rekaman MP3/WAV & Desktop Notification di PC Admin**, serta **statistik kerapian harian & ekspor laporan CSV**, sehingga proyek benar-benar memberi dampak nyata bagi ketertiban ruang laboratorium.
