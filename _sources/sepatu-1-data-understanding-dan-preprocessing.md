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

# Data Understanding & Preprocessing

Tahap **Data Understanding** bertujuan memahami komposisi, variasi teknis, serta potensi cacat pada kumpulan citra mentah sebelum masuk ke tahap ekstraksi fitur dan pemodelan. Keputusan yang diambil pada tahap ini—terutama terkait **pencegahan kebocoran data (*data leakage*)**—berpengaruh langsung terhadap validitas seluruh angka akurasi pada iterasi berikutnya.

---

## 1. Struktur dan Komposisi Dataset

Dataset citra dikumpulkan secara kolektif menggunakan kamera ponsel pada berbagai lokasi rak sepatu dan disimpan dalam dua folder terpisah (`dataset/berantakan/` dan `dataset/rapi/`).

| Atribut Dataset | Nilai |
|:---|:---|
| Total citra terdaftar | **194 citra** |
| Jumlah citra valid (terbaca) | **194 citra** (0 gambar rusak / *corrupt*) |
| Jumlah kelas | **2 kelas** (seimbang sempurna 50% / 50%) |
| Kelas `berantakan` | **97 citra** |
| Kelas `tidak_berantakan` (folder `rapi/`) | **97 citra** |
| Format berkas | `.jpg`, `.jpeg` |
| Jumlah grup sesi pengambilan (`group_id`) | **58 grup unik** |

Nama berkas umumnya memuat awalan kode identitas kontributor/sesi foto berpola `XX-XXX` (contoh: `24-003 Berantakan 2.jpg`, `24-006 Rapi 1.jpg`), serta beberapa foto tambahan dengan pola `IMG_...` dan `kosong ...` (slot rak kosong).

![Contoh Citra Sepatu dari Dataset](images/dataset_sampel_sepatu.png)

---

## 2. Statistik Resolusi Asli dan Rasio Aspek

Karena foto diambil dari berbagai perangkat kamera ponsel yang berbeda, resolusi mentah citra sangat bervariasi. Berikut ringkasan statistik dimensi asli (dalam piksel) sebelum dilakukan penyeragaman ukuran (*resize*):

| Kelas | Dimensi | Mean | Std | Min | Median (50%) | Max |
|:---|:---|---:|---:|---:|---:|---:|
| `berantakan` (n=97) | Lebar (*width*) | 2.527,82 | 1.375,37 | 590 | 2.340 | 4.608 |
| `berantakan` (n=97) | Tinggi (*height*) | 2.252,39 | 1.034,72 | 899 | 2.160 | 4.608 |
| `berantakan` (n=97) | Rasio Aspek ($W/H$) | 1,14 | 0,47 | 0,45 | 1,33 | 1,78 |
| `tidak_berantakan` (n=97) | Lebar (*width*) | 2.781,67 | 1.388,88 | 590 | 3.060 | 4.608 |
| `tidak_berantakan` (n=97) | Tinggi (*height*) | 2.395,76 | 1.019,50 | 372 | 3.000 | 4.608 |
| `tidak_berantakan` (n=97) | Rasio Aspek ($W/H$) | 1,17 | 0,41 | 0,45 | 1,33 | 1,78 |

**Temuan penting dari statistik dimensi:**
- Rentang resolusi sangat lebar, dari **590×372 px** hingga **4.608×4.608 px**, dengan orientasi campuran antara *portrait* ($W/H \approx 0{,}45\text{–}0{,}75$) dan *landscape* ($W/H \approx 1{,}33\text{–}1{,}78$).
- Distribusi rasio aspek antara kelas `berantakan` dan `tidak_berantakan` sangat mirip, sehingga tidak terdapat bias orientasi kamera yang mencolok antar kelas.
- Penyeragaman ukuran citra (**resize ke 256×256**) menjadi langkah wajib agar nilai fitur tekstur (khususnya GLCM, HOG, dan LBP) tidak dipengaruhi oleh perbedaan jumlah piksel antar foto.

![Distribusi Jumlah Gambar per Kelas dan Rasio Aspek](images/eda_distribusi_kelas_rasio.png)

---

## 3. Audit Kualitas Data & Deteksi File Duplikat (MD5)

Pada tahap validasi kualitas dataset, dilakukan dua pemeriksaan otomatis:

1. **Uji Keterbacaan Citra (*Image Integrity Check*)**: Seluruh 194 file berhasil dibuka, didekode, dan dikonversi ke ruang warna RGB tanpa ditemukan satu pun berkas rusak (`failed_records = 0`).
2. **Audit Duplikat Berbasis Hash MD5** (dilakukan pada eksperimen `model.yolo`): Perhitungan hash MD5 pada biner file asli menemukan **9 grup file duplikat yang mencakup 19 berkas** di dalam kelas yang sama (misalnya `24-115 berantakan 1.jpg` identik secara byte dengan `24-131 berantakan 3.jpg`, serta `24-034 Rapi 2.jpg` identik dengan `24-031 Rapi1.jpg`).

> **Catatan Audit:** Seluruh duplikat yang ditemukan berada di dalam label kelas yang sama (tidak ada konflik label antar kelas). Pada eksperimen baseline, berkas duplikat dilaporkan secara transparan tanpa dihapus otomatis agar jumlah sampel tetap konsisten dengan kesepakatan kelompok (194 citra), dan dicatat sebagai salah satu keterbatasan dataset yang perlu dibersihkan pada pengumpulan data lanjutan.

---

## 4. Strategi Pencegahan *Data Leakage*: Stratified Group Split

Salah satu risiko terbesar pada dataset foto yang diambil per sesi adalah ***data leakage* (kebocoran data)**. Satu kontributor/sesi foto (misalnya ID `24-006`) umumnya memotret rak sepatu yang sama sebanyak 3 kali dari sudut yang sedikit berbeda. Jika pembagian *train/test* dilakukan secara acak biasa (*random split*), foto ke-1 bisa masuk ke data latih sementara foto ke-2 dari rak yang sama masuk ke data uji, sehingga akurasi terlihat tinggi secara semu karena model menghafal latar belakang.

Untuk mencegah hal tersebut, proyek ini mengekstrak `group_id` dari awalan nama file (`^(\d{2}-\d{3})`) dan menerapkan **`StratifiedGroupKFold(n_splits=5, shuffle=True, random_state=42)`**:

- Seluruh foto dengan `group_id` yang sama **dipastikan hanya berada di salah satu sisi** (semuanya di `train` atau semuanya di `test`), dengan irisan grup `train ∩ test = ∅`.
- Proporsi kedua kelas tetap dijaga seimbang (*stratified*).

| Split | Jumlah Citra | Jumlah Grup Unik | `berantakan` | `tidak_berantakan` |
|:---|---:|---:|---:|---:|
| **Train** (~81,4%) | **158** | **45 grup** | 77 | 81 |
| **Holdout Test** (~18,6%) | **36** | **13 grup** | 20 | 16 |
| **Total** | **194** | **58 grup** | **97** | **97** |

Pembagian anti-leakage resmi ini disimpan ke `model2.0/outputs/features/dataset_splits.csv` dan dipakai ulang secara konsisten pada **Model 1.0**, **Model 2.0**, dan **Model 2.1** agar perbandingan performa antar iterasi berlangsung adil (*apples-to-apples*).

---

## 5. Pipeline Preprocessing Citra

Setiap citra mentah melewati langkah prapemrosesan terstandar sebelum diekstraksi fiturnya:

1. **Koreksi Orientasi EXIF**: Memanggil `ImageOps.exif_transpose()` agar foto hasil kamera ponsel tidak terputar 90°/180°.
2. **Konversi Ruang Warna RGB**: Memastikan seluruh citra memiliki tepat 3 kanal (`R, G, B`) bertipe 8-bit (`uint8`, rentang 0–255).
3. **Penyeragaman Dimensi (`256 × 256`)**:
   - Pada **Model 1.0**, *resize* dilakukan memakai `ImageOps.contain(..., method=LANCZOS)` dengan *padding* agar rasio aspek asli sepatu tidak terdistorsi.
   - Pada **Eksperimen Hybrid (`model.yolo`)**, *resize* dilakukan langsung ke `256 × 256` dengan interpolasi Lanczos agar jumlah *cell/block* HOG seragam di seluruh gambar.
   - Pada **Model 2.0 & 2.1 (YOLOv8)**, prapemrosesan internal backbone otomatis mengubah skala masukan ke resolusi input YOLO (`224 × 224` / `256 × 256`).
4. **Konversi Grayscale (untuk fitur tekstur GLCM, HOG, LBP)**: Dihitung mengikuti rumus *luminance* standar ITU-R BT.601:

$$\text{Gray}(i, j) = 0{,}299\,R(i, j) + 0{,}587\,G(i, j) + 0{,}114\,B(i, j)$$

![Contoh Hasil Preprocessing Citra RGB dan Konversi Grayscale](images/preprocessing_rgb_grayscale.png)

Dengan selesainya tahap pemahaman data dan prapemrosesan ini, data siap memasuki tahap ekstraksi fitur dan pemodelan baseline pada bab berikutnya.
