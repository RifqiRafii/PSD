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

# Ekstraksi Fitur Handcrafted & Modeling Baseline (Model 1.0 & Hybrid)

Bab ini mendokumentasikan dua iterasi awal proyek yang berfokus pada **ekstraksi fitur citra tradisional (*handcrafted features*)** dan klasifikasi menggunakan **Machine Learning klasik**, sebelum proyek beralih ke arsitektur *deep learning* YOLOv8.

---

## 1. Iterasi 1 — Model 1.0: Fitur Warna RGB & Tekstur GLCM (14 Fitur)

Iterasi pertama (`model1.0/citra-sepatu.ipynb`) dibangun mengikuti spesifikasi PRD tugas dengan acuan rumus matematis dari jurnal **Hallur & Gavade (2025)**, *Image feature extraction techniques: A comprehensive review*, Franklin Open 12, 100366.

### 1.1 Ekstraksi 9 Fitur Warna RGB

Untuk setiap citra berukuran $M \times N$ piksel pada tiga kanal warna $c \in \{R, G, B\}$, dihitung tiga momen statistik warna:

| Fitur | Persamaan Jurnal | Rumus Matematis | Kolom CSV |
|:---|:---:|:---|:---|
| **Mean** | Eq. (2) | $\mu_c = \frac{1}{M \times N}\sum_{i=1}^{M}\sum_{j=1}^{N} C(i, j)$ | `mean_R`, `mean_G`, `mean_B` |
| **Standar Deviasi** | Eq. (3) | $\sigma_c = \sqrt{\frac{1}{N}\sum_{k=1}^{N} (x_k - \mu_c)^2}$ | `std_R`, `std_G`, `std_B` |
| **Skewness** | Eq. (4) | $\gamma_c = \frac{1}{M \times N}\sum_{i=1}^{M}\sum_{j=1}^{N}\left(\frac{I(i,j) - \mu_c}{\sigma_c}\right)^3$ | `skew_R`, `skew_G`, `skew_B` |

> **Catatan Implementasi:** Standar deviasi menggunakan pembagi populasi $N$ (`ddof=0`) dan skewness dihitung tanpa koreksi sampel. Apabila suatu kanal bernilai konstan ($\sigma_c = 0$), skewness ditetapkan `0.0` agar tidak menghasilkan `NaN`. Hasil tahap ini disimpan ke `fitur_warna.csv` berukuran **(194 baris × 11 kolom)**.

### 1.2 Ekstraksi 5 Fitur Tekstur GLCM

Dari citra *grayscale* ($L = 256$ tingkat keabuan), dibangun *Gray-Level Co-occurrence Matrix* (**GLCM**) dengan parameter: jarak $d = 1$, empat arah sudut $\theta \in \{0^\circ, 45^\circ, 90^\circ, 135^\circ\}$, simetris (`symmetric=True`), dan ternormalisasi sehingga $\sum_i \sum_j P(i, j) = 1$. Kelima fitur dihitung manual pada tiap sudut lalu dirata-ratakan:

| Fitur | Persamaan Jurnal | Rumus Matematis | Kolom CSV |
|:---|:---:|:---|:---|
| **Entropy** | Eq. (5) | $-\sum_i\sum_j P(i, j)\log_2 P(i, j)$ | `entropy` |
| **Contrast** | Eq. (6) | $\sum_i\sum_j (i - j)^2 P(i, j)$ | `contrast` |
| **Correlation** | Eq. (7) | $\sum_i\sum_j \frac{(i - \mu_i)(j - \mu_j)P(i, j)}{\sigma_i \sigma_j}$ | `correlation` |
| **Energy (ASM)** | Eq. (8) | $\sum_i\sum_j P(i, j)^2$ | `energy` |
| **Homogeneity** | Eq. (9) | $\sum_i\sum_j \frac{P(i, j)}{1 + |i - j|}$ | `homogeneity` |

**Mengapa dihitung manual dan bukan langsung memakai `graycoprops`?**
Hasil *sanity check* pada citra sampel pertama ($d=1, \theta=0^\circ$) membuktikan dua perbedaan definisi antara pustaka `scikit-image` dan jurnal acuan:

| Fitur | Hitungan Manual (Sesuai Jurnal) | `skimage.feature.graycoprops` | Keterangan |
|:---|---:|---:|:---|
| `contrast` | 218,505407 | 218,505407 | Identik |
| `energy (= ASM)` | 0,001445 | 0,001445 | `graycoprops('energy')` menghitung $\sqrt{\text{ASM}}$, sedangkan Eq. (8) adalah $\text{ASM}$ |
| `correlation` | 0,963696 | 0,963696 | Identik (fallback `1.0` bila $\sigma_i \sigma_j = 0$) |
| `homogeneity` | **0,424963** | **0,372190** | Jurnal memakai penyebut $1 + |i-j|$, `graycoprops` memakai $1 + (i-j)^2$ |

Penggabungan 9 fitur warna dan 5 fitur GLCM menghasilkan **`fitur_lengkap.csv`** berukuran **(194 baris × 16 kolom: `filename`, 14 fitur, `label`)** dengan **0 missing value**.

### 1.3 Eksplorasi 14 Fitur (EDA)

Perbandingan rata-rata seluruh 14 fitur antara kedua kelas menunjukkan nilai yang sangat berdekatan:

| Fitur | Rata-Rata `berantakan` | Rata-Rata `tidak_berantakan` | Std Global |
|:---|---:|---:|---:|
| `mean_R` / `mean_G` / `mean_B` | 137,73 / 127,56 / 118,77 | 138,27 / 128,62 / 121,96 | ~18,4 |
| `std_R` / `std_G` / `std_B` | 58,68 / 59,55 / 59,74 | 56,08 / 59,44 / 61,79 | ~8,5 |
| `entropy` | 12,304 | 12,390 | 0,586 |
| `contrast` | 442,401 | 441,808 | 175,083 |
| `correlation` | 0,935 | 0,933 | 0,022 |
| `homogeneity` | 0,347 | 0,343 | 0,051 |

Terlihat pula multikolinearitas tinggi antar kanal RGB (korelasi `mean_R`, `mean_G`, `mean_B` mendekati 1) dan antara `entropy`–`homogeneity`–`contrast`. Hal ini mengindikasikan sejak awal bahwa statistik warna dan tekstur global saja memiliki tumpang tindih (*overlap*) yang lebar antar kelas.

![Matriks Korelasi Pearson 14 Fitur RGB dan GLCM](images/eda_korelasi_14fitur.png)

### 1.4 Perbandingan 5 Model Baseline & Evaluasi Holdout (Model 1.0)

Kelima algoritma baseline dievaluasi menggunakan **Stratified Group 5-Fold Cross-Validation** hanya pada data latih (**158 citra, 45 grup**). `StandardScaler` dibungkus di dalam `Pipeline` untuk SVM, Logistic Regression, dan K-NN agar tidak terjadi kebocoran skala antar fold.

| Peringkat | Model Baseline | Konfigurasi | Mean Accuracy CV (Train) | Std CV |
|:---:|:---|:---|---:|---:|
| **1** | **K-NN (k=5)** *(Terbaik)* | `StandardScaler` + `KNeighborsClassifier(5, weights='distance')` | **71,38%** | ±6,73% |
| 2 | Extra Trees | `ExtraTreesClassifier(n_estimators=500)` | 68,47% | ±6,27% |
| 3 | Random Forest | `RandomForestClassifier(n_estimators=500)` | 68,28% | ±3,48% |
| 4 | SVM (RBF) | `StandardScaler` + `SVC(C=10, gamma=0.01)` | 58,27% | ±8,63% |
| 5 | Logistic Regression | `StandardScaler` + `LogisticRegression(C=0.5, max_iter=5000)` | 57,03% | ±5,63% |

![Perbandingan Akurasi CV Lima Model Baseline Model 1.0](images/model10_perbandingan_5model.png)

**Hasil Tuning (`GridSearchCV` pada data train) & Evaluasi Holdout (36 citra, 13 grup):**
- **Extra Trees Tuned**: CV naik dari 68,47% → **69,95%** (`max_depth=15, min_samples_leaf=1, n_estimators=500`).
- **K-NN Tuned (Model Final Model 1.0)**: CV naik dari 71,38% → **72,79%** (`n_neighbors=11, p=1 [Manhattan], weights='distance'`).
- **Evaluasi Holdout Test (36 citra)**:
  - K-NN baseline (`k=5`): **83,33%** (30/36 benar)
  - **K-NN hasil tuning (model final berdasarkan CV)**: **75,00%** (27/36 benar) — Precision `berantakan` 76,2%, Recall 80,0%, F1 78,0%; Precision `tidak_berantakan` 73,3%, Recall 68,8%, F1 71,0%.
- **Eksperimen Opsional HOG & LBP di Model 1.0**: Penambahan vektor HOG mentah (1.778 fitur) justru menurunkan CV K-NN ke **66,23% ± 7,48%** (*curse of dimensionality*), dan penambahan LBP (24 fitur) menghasilkan CV **60,88% ± 5,78%**.

![Confusion Matrix Model 1.0 pada Data Holdout](images/model10_confusion_matrix.png)

---

## 2. Iterasi 2 — Eksperimen Hybrid Feature Extraction (`model.yolo`)

Untuk menguji apakah penambahan deskriptor bentuk dan tekstur lokal yang teragregasi rapi dapat menembus batas akurasi Model 1.0, dilakukan iterasi kedua (`model.yolo/citra-sepatu.ipynb`) yang memperkaya fitur menjadi **33 fitur baseline** dan merancang **Mode 2 Hybrid YOLO (49 fitur)**.

### 2.1 Kelompok Fitur yang Diekstrak

| Kelompok Fitur | Jumlah | Metode & Konfigurasi |
|:---|---:|:---|
| **RGB Color** | 9 | Mean, Std (`ddof=0`), Skewness per kanal R, G, B |
| **GLCM Texture** | 5 | Energy (ASM), Entropy, Contrast, Correlation, Homogeneity (256 level, $d=1$, 4 sudut) |
| **HOG (Shape/Gradient)** | 9 | `orientations=9, pixels_per_cell=(8,8), cells_per_block=(2,2), L2-Hys`, dirata-ratakan lintas block lalu dinormalisasi L1 (`hog_bin_01..09`) |
| **LBP (Local Texture)** | 10 | `P=8, R=1, method='uniform'` → histogram 10 bin ternormalisasi (`lbp_bin_00..09`) |
| **Total Mode 1 (Baseline)** | **33** | Disimpan ke `model.yolo/outputs/features/fitur_lengkap.csv` & `hasil_ekstraksi_fitur.xlsx` |
| **YOLO Geometric + Spatial (Mode 2)** | 16 *(opsional)* | 8 fitur geometri bbox (`shoe_count`, area, aspect ratio, confidence) + 8 fitur spasial (nearest-neighbor, pairwise distance, horizontal/vertical alignment, dispersi, overlap IoU) |

### 2.2 Temuan Penting Terkait YOLO Object Detection (Mode 2)

Eksperimen ini mengungkap batasan krusial dari pendekatan *object detection* YOLO pada dataset yang tersedia:
1. **Model pretrained COCO tidak memiliki kelas `shoe`**, sehingga tidak dapat diasumsikan mampu mendeteksi sepatu secara akurat tanpa *fine-tuning*.
2. **Dataset hanya memiliki label tingkat citra (*image-level label*)**, bukan anotasi *bounding box* per pasang sepatu, sehingga detektor objek YOLO tidak dapat dilatih di dalam notebook ini.

Oleh karena itu, sesuai prinsip keterbukaan ilmiah, Mode 2 (eksperimen **E4** dan **E6**) secara otomatis ditandai **`skipped`** alih-alih menghasilkan kolom nol palsu.

### 2.3 Perbandingan 7 Model ML & Studi *Ablation* (E1–E6)

Tujuh algoritma ML klasik (SVM RBF, Extra Trees, Random Forest, K-NN, Gradient Boosting, LightGBM, Logistic Regression) dibandingkan pada 33 fitur gabungan (split 80/20: 155 train, 39 test):

| Eksperimen | Kombinasi Fitur | Jumlah Fitur | Model Terbaik | CV Mean (Default) | CV Mean (Tuned) | Test Accuracy | Status |
|:---:|:---|---:|:---|---:|---:|---:|:---:|
| **E1** | RGB + GLCM | 14 | Extra Trees | 75,48% ± 8,80% | 78,06% ± 8,75% | 66,67% | OK |
| **E2** | RGB + GLCM + HOG | 23 | Extra Trees | 74,19% ± 8,66% | 76,13% ± 8,80% | 66,67% | OK |
| **E3** | RGB + GLCM + LBP | 24 | Extra Trees | 79,35% ± 8,31% | 79,35% ± 8,31% | 71,79% | OK |
| **E4** | YOLO Geometric + Spatial | 16 | — | — | — | — | Skipped |
| **E5** | **RGB + GLCM + HOG + LBP** | **33** | **SVM (RBF)** | 75,48% ± 9,26% | **81,94% ± 10,52%** | **71,79%** | **Terbaik** |
| **E6** | Hybrid Lengkap (+ YOLO) | 49 | — | — | — | — | Skipped |

**Hasil Evaluasi Final Eksperimen E5 — SVM (RBF) (`C=100, gamma=0.01`):**
- **Test Accuracy**: **71,79%** (28/39 benar; `berantakan`: 16 benar, 4 salah; `tidak_berantakan`: 12 benar, 7 salah).
- **Macro F1-Score**: **71,50%** (`berantakan` F1 = 74,42%, `tidak_berantakan` F1 = 68,57%).

![Confusion Matrix Eksperimen Hybrid E5 (SVM RBF, 33 Fitur)](images/hybrid_confusion_matrix.png)

---

## 3. Analisis Kritis: Mengapa Fitur *Handcrafted* Mentok di ~72–75%?

Hasil dari Model 1.0 (75,00% holdout) dan Eksperimen Hybrid 33 fitur (71,79% test) memberikan wawasan ilmiah yang sangat jelas:

1. **Warna dan tekstur lantai/rak mendominasi statistik global**: Dua foto dari rak sepatu yang sama—satu tertata rapi, satu berantakan—memiliki palet warna lantai, dinding, dan sepatu yang hampir identik sehingga `mean/std/skew` RGB tidak mampu membedakannya.
2. **GLCM, HOG teragregasi, dan LBP bersifat lokal dan kehilangan struktur semantik**: Agregasi histogram global menghilangkan informasi **di mana posisi setiap sepatu relatif terhadap slot rak**, apakah sejajar berpasangan, atau menghadap ke arah acak.
3. **Solusi yang dibutuhkan**: Representasi fitur tingkat tinggi (*deep semantic features*) yang belajar memahami struktur spasial, bentuk objek sepatu, dan pola keteraturan susunan secara menyeluruh—yang menjadi dasar pergeseran paradigma menuju **Model 2.0 (YOLOv8)** pada bab berikutnya.
