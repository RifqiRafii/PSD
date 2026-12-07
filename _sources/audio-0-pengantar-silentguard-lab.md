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

# Klasifikasi Kebisingan Laboratorium Real-Time (SilentGuard Lab)

| Metadata Proyek | Informasi |
| :--- | :--- |
| **Mata Kuliah** | Proyek Sains Data A (PSD) |
| **Institusi** | Program Studi Teknik Informatika, Fakultas Teknik, Universitas Trunojoyo Madura |
| **Nama Sistem** | **SilentGuard Lab** – Pemantau Kebisingan Laboratorium Real-Time |
| **Tim Pengembang** | A. Choiril Anwar EL-Asfihani Risydan (240411100098), M. Hendrik Purwanto (240411100118), Rifqi Fairurrafi (240411100201) |
| **Model Aktif** | Model 3.0 – Soft Voting Ensemble (SVM RBF 50% + LightGBM 30% + Extra Trees 20%) |
| **Representasi Fitur** | 107 fitur akustik (RMS-dB, Spektral, 20 MFCC, Noise-Floor Mel, Spectral Contrast, 7 Rasio Dinamis) |
| **Capaian Utama** | Akurasi Holdout **97,50%** (39/40), Presisi Berisik **1,000** (0 *false alarm*), 5-Fold CV **95,00% ± 1,58%**, Latensi **< 70 ms** |

---

## Tentang Proyek

**SilentGuard Lab** adalah proyek sains data *end-to-end* yang membangun sistem pemantauan kebisingan laboratorium akademik secara otomatis dan *real-time* berbasis web. Sistem menangkap suara lingkungan laboratorium secara kontinu melalui mikrofon browser, mengekstraksi **107 fitur akustik**, lalu mengklasifikasikan kondisi ruangan ke dalam dua kelas — **non-berisik (tenang)** dan **berisik (ramai)** — menggunakan model *machine learning* terkalibrasi.

Seluruh tahapan pengembangan mengikuti kerangka kerja **CRISP-DM** (*Cross-Industry Standard Process for Data Mining*), mulai dari perumusan masalah operasional di laboratorium, pengumpulan 200 rekaman audio dari lingkungan laboratorium Universitas Trunojoyo Madura, eksplorasi sinyal dan rekayasa 107 fitur, eksperimen evolusi model dari Generasi 1.0 hingga 5.0, sampai implementasi aplikasi web lengkap (Next.js + AudioWorklet + FastAPI + SQLite + Docker Compose) dengan mesin alarm histeresis dua tingkat serta panel admin.

## Ringkasan Capaian Utama

| Aspek Evaluasi | Hasil Tercatat | Keterangan |
| :--- | :---: | :--- |
| **Akurasi Uji Holdout (Model 3.0)** | **97,50% (39/40)** | Meningkat dari 91,18% (Model 1.0) dan 92,68% (Model 2.0) |
| **Presisi Kelas Berisik** | **1,000** | Nol *false positive* (tidak memicu alarm palsu saat ruangan tenang) |
| **Recall Kelas Berisik** | **0,950** | Hanya 1 kasus batas bisikan sangat pelan (`24-168_Berisik2.mp3`) |
| **Stratified 5-Fold Cross-Validation** | **95,00% ± 1,58%** | Varians terendah antarmodel (skor fold: 95%, 95%, 92,5%, 95%, 97,5%) |
| **Validasi Segmen 5 Detik (GroupKFold)** | **95,98% ± 1,54%** | Evaluasi 1.197 segmen dari 199 file tanpa kebocoran antar-segmen |
| **Latensi Inferensi Backend** | **51,0 ms (< 70 ms LAN)** | Jauh di bawah interval kirim jendela 1.000 ms (penuh *real-time*) |
| **Tata Kelola & Telemetri** | **21 Atribut Kejadian** | Panel admin terautentikasi, 6 parameter live, ekspor CSV otomatis |

## Alur Kerja End-to-End (CRISP-DM)

```{mermaid}
flowchart LR
    A["1. Business Understanding<br/>Masalah Kebisingan Lab &<br/>Definisi Target"] --> B["2. Data Understanding<br/>200 Rekaman MP3 &<br/>Audit Kualitas Audio"]
    B --> C["3. Data Preparation<br/>Mono 22.050 Hz, STFT &<br/>Ekstraksi 107 Fitur"]
    C --> D["4. Modeling<br/>Evolusi Model 1.0–5.0 &<br/>Model 3.0 Soft Voting"]
    D --> E["5. Evaluation<br/>Holdout 97,5%, 5-Fold CV,<br/>Segmen 5s & Analisis Galat"]
    E --> F["6. Deployment<br/>Web Next.js + FastAPI +<br/>Alarm Histeresis + Docker"]
```

## Susunan Bab

Dokumentasi proyek **SilentGuard Lab** ini disusun secara berurutan dari pemahaman masalah hingga kesimpulan akhir ke dalam empat bab utama:

### 1. [Business Understanding – SilentGuard Lab](./audio-1-business-understanding-silentguard.md)
Membahas latar belakang kebisingan laboratorium akademik, rumusan masalah, tujuan proyek, manfaat bagi pemangku kepentingan, alasan mengapa ambang desibel sederhana tidak memadai, konsep fitur akustik, serta ruang lingkup kerangka kerja CRISP-DM.

### 2. [Data Understanding & Ekstraksi 107 Fitur Akustik](./audio-2-data-understanding-ekstraksi-fitur.ipynb)
Notebook komputasi interaktif yang memuat inventaris 200 file audio (100 berisik, 100 non-berisik), kebijakan *data cleaning* antar generasi, visualisasi gelombang & *Mel-spectrogram* dari rekaman nyata, implementasi penuh fungsi ekstraksi **107 fitur akustik** beserta rumus matematisnya, validasi kualitas tabel fitur, serta analisis daya pembeda fitur menggunakan uji **ANOVA F-score**, boxplot, profil *noise-floor*, dan korelasi Spearman.

### 3. [Modeling, Evolusi Model, & Evaluasi Menyeluruh](./audio-3-modeling-evaluasi-evolusi-model.ipynb)
Notebook pemodelan dan evaluasi yang menguraikan perjalanan eksperimen dari **Model 1.0** hingga **Model 5.0**, komparasi 7 algoritma pada Stratified 5-Fold CV, konfigurasi lengkap **Model 3.0 Soft Voting Ensemble** (SVM RBF + LightGBM + Extra Trees), evaluasi *holdout* (Confusion Matrix 97,50%), analisis *Out-of-Fold* 200 file, pembedahan kasus batas (`24-168_Berisik2.mp3`), validasi segmen 5 detik berbasis `StratifiedGroupKFold`, serta verifikasi artefak tersimpan `MODEL_KLASIFIKASIV3-0.joblib`.

### 4. [Implementasi Web Real-Time, Deployment, & Kesimpulan](./audio-4-implementasi-deployment-kesimpulan.md)
Menjelaskan arsitektur sistem web *real-time* (Next.js + `AudioWorklet` + FastAPI + SQLite), kontrak API `/predict` dan `/health`, uji paritas model, mesin histeresis alarm dua tingkat (`Alarm State Machine`), keamanan dan fitur **Panel Admin** (6 parameter *live* & 21 atribut `crowd_events` dengan ekspor CSV), tolok ukur latensi (< 70 ms), deployment dengan Docker Compose, keterbatasan, serta kesimpulan menyeluruh proyek.
