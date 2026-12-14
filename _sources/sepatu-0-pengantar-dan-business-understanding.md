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

# Pengantar & Business Understanding — Klasifikasi Kondisi Susunan Sepatu (ShoeSense)

## 1. Latar Belakang

Kerapian ruang publik maupun ruang bersama—seperti area masuk ruang kelas, laboratorium, masjid, rumah tangga, hingga toko ritel—sering kali terganggu oleh susunan alas kaki yang berserakan di luar atau di sekitar rak sepatu. Pemantauan kondisi rak sepatu secara manual membutuhkan pengawasan berkala dan sering terlewat, sehingga penataan ulang baru dilakukan setelah kondisi sudah terlalu penuh atau menghalangi jalur lalu lintas orang.

Perkembangan teknologi **Computer Vision**, **Machine Learning**, dan perangkat **Internet of Things (IoT)** berkamera murah seperti **ESP32-CAM / ESP32-S3 CAM** membuka peluang untuk mengotomatisasi pemantauan kerapian rak sepatu secara nyata di lingkungan laboratorium. Melalui pendekatan **Two-Stage Computer Vision (*Mode Jaga Lab*)**, sistem terlebih dahulu mendeteksi kedatangan orang di pintu lab, menunggu hingga pengunjung selesai melepas sepatu dan masuk ke dalam ruangan agar rak tidak terhalang, lalu mengambil satu foto bersih untuk mengklasifikasikan apakah susunan sepatu berada dalam kondisi **`berantakan`** atau **`tidak_berantakan` (rapi)**. Apabila terdeteksi berantakan, **PC Admin** segera mengeluarkan **notifikasi suara peringatan (rekaman MP3/WAV)** dan **Desktop Notification**, menyalakan LED peringatan di ESP32, sekaligus mencatat statistik ketertiban harian.

Proyek **Messy Shoe CV (ShoeSense)** dikembangkan mengikuti kerangka kerja **CRISP-DM** (*Cross-Industry Standard Process for Data Mining*) secara iteratif—dimulai dari ekstraksi fitur citra tradisional berbasis rumus jurnal (*handcrafted features*), diperluas ke fitur *hybrid*, bertransformasi menuju representasi *deep learning* **YOLOv8**, diadaptasi agar tahan terhadap degradasi kamera mikrokontroler **ESP32-CAM**, hingga di-deploy menjadi aplikasi web **FastAPI + Docker (port 8087)** lengkap dengan **Mode Jaga Lab**, notifikasi suara PC Admin, statistik & ekspor laporan CSV, serta integrasi perangkat **ESP32-S3 CAM**.

---

## 2. Rumusan Masalah & Tujuan Proyek

Proyek ini dirancang untuk menjawab lima sasaran utama berikut:

1. **Membangun baseline ekstraksi fitur citra tradisional (Model 1.0)** sesuai acuan jurnal Hallur & Gavade (2025) yang menggabungkan statistik warna **RGB** (9 fitur) dan tekstur **GLCM** (5 fitur) serta mengevaluasinya pada 5 algoritma klasifikasi Machine Learning klasik.
2. **Menguji kontribusi fitur tambahan (*Hybrid Feature Extraction*)** berupa bentuk/gradien **HOG** (9 fitur), tekstur lokal **LBP** (10 fitur), dan desain fitur deteksi objek **YOLO Geometric + Spatial** (16 fitur) melalui eksperimen *ablation* (E1–E6).
3. **Meningkatkan performa klasifikasi melalui paradigma Deep Learning YOLOv8 (Model 2.0)** dengan membandingkan dua pendekatan: ekstraksi *deep latent embeddings* (256 dimensi) + classifier Machine Learning melawan pelatihan *end-to-end* **Pure YOLOv8n-cls**.
4. **Mengatasi *domain shift* kamera perangkat keras (Model 2.1)** agar model tetap akurat saat menerima foto beresolusi rendah, terkompresi JPEG kuat, buram (*blur*), dan berona abu-abu khas sensor kamera **ESP32-CAM (OV2640/OV3660)**.
5. **Menyediakan sistem siap pakai yang bermanfaat nyata di laboratorium (*end-to-end deployment*)** berupa Web UI **ShoeSense** (FastAPI + **Docker port 8087**) yang dilengkapi **Mode Jaga Lab (*Two-Stage CV*: deteksi orang masuk dengan `YOLOv8n` + klasifikasi sepatu setelah area kosong)** yang ramah suhu ESP32, **notifikasi suara rekaman MP3/WAV & Desktop Notification di PC Admin**, **statistik ketertiban harian + ekspor CSV**, serta firmware universal **ESP32-S3 CAM** (*flash 1x*) dengan mekanisme *Pull Mode + Auto-Discovery*.

---

## 3. Manfaat dan Pemangku Kepentingan

Hasil dari proyek ini diharapkan memberikan manfaat bagi beberapa pihak:

- **Pengelola & asisten laboratorium / fasilitas umum kampus (lab, ruang kelas, musholla)**, sebagai sistem pemantau ketertiban rak sepatu otomatis dengan **peringatan suara langsung dari PC Admin** (*"tolong sepatu dirapikan"*) sesaat setelah pengunjung masuk ruangan, LED peringatan lokal, serta **dashboard skor kerapian harian (%) & laporan CSV** untuk evaluasi ketertiban.
- **Mahasiswa dan praktisi sains data**, sebagai studi kasus nyata evolusi pipeline *Computer Vision* dari fitur manual (*handcrafted*) hingga *deep learning*, termasuk praktik anti-*data leakage* (*Stratified Group Split*) dan mitigasi *domain shift* kamera IoT.
- **Pengembang sistem IoT/Edge AI**, sebagai referensi arsitektur komunikasi lokal yang stabil antara kamera mikrokontroler ESP32-S3 CAM dan server inferensi Python tanpa bergantung pada koneksi internet.

---

## 4. Definisi Kelas Target

Klasifikasi bersifat biner (*binary classification*) dengan pemetaan nama folder dataset ke label standar proyek:

| Folder Dataset | Label Standar | Deskripsi Kondisi |
|:---|:---|:---|
| `dataset/berantakan/` | `berantakan` | Sepatu berserakan, tidak sejajar, saling menumpuk, atau tidak tertata pada slot rak. |
| `dataset/rapi/` | `tidak_berantakan` | Sepatu tersusun rapi sejajar pada rak/area yang semestinya, termasuk kondisi slot rak kosong yang tertata. |

---

## 5. Peta Evolusi & Alur Kerja Proyek

Seluruh pekerjaan pada proyek ini berlangsung dalam **lima iterasi berurutan**, di mana setiap iterasi menjawab keterbatasan dari iterasi sebelumnya:

```{mermaid}
flowchart TD
    A["1. Data Understanding & Preprocessing<br/>194 citra (97 berantakan, 97 rapi)<br/>Stratified Group Split (Anti-Leakage)"]
    B["2. Model 1.0 (Baseline PRD)<br/>14 Fitur Handcrafted: RGB (9) + GLCM (5)<br/>Holdout: 75.00% (K-NN Tuned)"]
    C["3. Eksperimen Hybrid Features<br/>33 Fitur: RGB + GLCM + HOG + LBP<br/>Ablation E1-E5 · Test: 71.79% (SVM RBF)"]
    D["4. Model 2.0 (Paradigma YOLOv8)<br/>256 Deep Embeddings + LogReg vs Pure YOLO v1<br/>Holdout HP Asli: 100.00% (36/36)"]
    E["5. Model 2.1 (Adaptasi ESP32-CAM)<br/>Simulasi 4 Skenario (632 Train, 108 Val)<br/>Holdout Orig/LowRes/ESP32: 100.00%"]
    F["6. Deployment End-to-End & Mode Jaga Lab<br/>FastAPI + Docker :8087 · ESP32-CAM Universal<br/>Two-Stage CV (YOLOv8n Orang -> Klasifikasi Sepatu)<br/>Audio MP3/WAV PC Admin + Desktop Notif + Export CSV"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
```

---

## 6. Susunan Bab Dokumentasi

Dokumentasi proyek ini disusun menjadi lima bagian berurutan yang dapat ditampilkan sebagai satu bab utuh pada **Jupyter Book**:

1. **[Pengantar & Business Understanding](./sepatu-0-pengantar-dan-business-understanding.md)** *(halaman ini)* — Latar belakang, rumusan masalah, tujuan, pemangku kepentingan, definisi kelas, dan peta evolusi proyek.
2. **[Data Understanding & Preprocessing](./sepatu-1-data-understanding-dan-preprocessing.md)** — Profil 194 citra dataset, analisis resolusi dan rasio aspek, audit duplikat MD5, strategi *Stratified Group Split* anti-*data leakage*, serta prapemrosesan RGB dan grayscale.
3. **[Ekstraksi Fitur Handcrafted & Modeling Baseline](./sepatu-2-ekstraksi-fitur-dan-modeling-baseline.md)** — Pembahasan lengkap Model 1.0 (14 fitur RGB + GLCM mengacu pada Hallur & Gavade, 2025) dan Eksperimen Hybrid (33 fitur RGB + GLCM + HOG + LBP serta studi *ablation* E1–E6).
4. **[Modeling YOLOv8 (Model 2.0) & Adaptasi Ketahanan ESP32 (Model 2.1)](./sepatu-3-modeling-yolo-dan-adaptasi-esp32.ipynb)** — Notebook interaktif yang memuat pergeseran ke *deep embeddings* YOLOv8, visualisasi PCA/t-SNE, bukti degradasi pada kamera ESP32, simulasi multi-skenario, serta perbandingan *head-to-head*.
5. **[Deployment (Web UI, Mode Jaga Lab, Docker, ESP32-CAM) & Kesimpulan Akhir](./sepatu-4-deployment-webapp-esp32-dan-kesimpulan.md)** — Arsitektur aplikasi ShoeSense FastAPI, **Mode Jaga Lab** (*Two-Stage CV* ramah suhu ESP32), notifikasi suara MP3/WAV & Desktop Notification PC Admin, statistik harian + ekspor CSV, kontainerisasi Docker (port 8087), integrasi ESP32-S3 CAM, ringkasan evolusi performa, keterbatasan, dan kesimpulan akhir.
