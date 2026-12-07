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

# Implementasi Web Real-Time, Deployment, & Kesimpulan – SilentGuard Lab

Setelah **Model 3.0 Soft Voting Ensemble** divalidasi dengan akurasi *holdout* **97,50%** dan 5-fold CV **95,00% ± 1,58%**, tahap terakhir kerangka kerja **CRISP-DM (*Deployment*)** mengintegrasikan model tersebut ke dalam aplikasi pemantau kebisingan laboratorium *real-time* berbasis web bernama **SilentGuard Lab**.

---

## 1. Arsitektur Sistem Web Real-Time

**SilentGuard Lab** memisahkan lapisan antarmuka pengguna (*frontend*) dari lapisan inferensi *machine learning* dan penyimpanan telemetri (*backend*) sehingga setiap komponen ringan, aman, dan mudah di-deploy melalui Docker Compose.

```{figure} images/arsitektur_silentguard.png
---
width: 100%
align: center
---
Arsitektur menyeluruh sistem pemantauan kebisingan real-time SilentGuard Lab: penangkapan audio non-blocking via AudioWorklet, inferensi Soft Voting Ensemble di FastAPI, mesin alarm histeresis dua tingkat, serta panel admin dan basis data SQLite.
```

### Alur Data End-to-End

```{mermaid}
flowchart TB
    MIC["Mikrofon Laboratorium<br/>getUserMedia (22.050 Hz Mono)"] --> AC["Browser Web Audio API<br/>(Next.js 16 + TypeScript)"]
    AC --> AN["AnalyserNode<br/>Waveform Canvas 60 FPS (< 2% CPU)"]
    AC --> AW["AudioWorklet (Dedicated Thread)<br/>Sliding Window 5,0 dtk / Hop 1,0 dtk"]
    AW -- "POST /api/predict<br/>Float32 PCM (110.250 sampel)" --> API["Backend FastAPI<br/>Validasi -> 107 Fitur -> Model 3.0"]
    API -- "{ noise_probability, label, processing_ms }" --> SM["Moving Average Smoothing (w=2)<br/>Skor Keramaian 0–100%"]
    SM --> UI["NoiseMeter & StatusCard"]
    SM --> ALM["Alarm State Machine (Histeresis)<br/>Peringatan 1 (60%) & 2 (75%)"]
    ALM --> SPK["Pemutar Audio Alarm<br/>alarm60%.mp3 / alarm80%.mp3"]
    ALM -- "Event Token Terautentikasi" --> DB[("SQLite (WAL Mode)<br/>settings & crowd_events")]
    ADM["Panel Admin (/admin)<br/>Cookie HttpOnly + scrypt"] <--> DB
```

### Ringkasan *Tech Stack*

| Lapisan | Teknologi & Versi | Peran Utama |
| :--- | :--- | :--- |
| **Frontend** | Next.js 16.4 (App Router), React 19, TypeScript (`strict`), Tailwind CSS v4, GSAP | Dashboard pemantauan *always-on*, visualisasi waveform 60 FPS, mesin alarm, dan Panel Admin (`/admin`). |
| **Audio Browser** | Web Audio API (`getUserMedia`, `AnalyserNode`, `AudioWorklet`) | Penangkapan audio *non-blocking* pada *thread* terdedikasi dan pengemasan *buffer* PCM mono 22.050 Hz. |
| **Backend API** | FastAPI 0.115, Uvicorn 0.34, Python 3.10+ | Validasi *payload* audio, ekstraksi 107 fitur, inferensi Model 3.0, autentikasi admin, dan ekspor CSV. |
| **Machine Learning** | scikit-learn 1.6.1, LightGBM, librosa 0.10.2, numpy, joblib | Ekstraksi fitur paritas penuh (`backend/features.py`) dan inferensi *Soft Voting Ensemble* (`backend/inference.py`). |
| **Basis Data** | SQLite 3 (mode *Write-Ahead Logging* / WAL) | Penyimpanan persisten akun admin, sesi login, 6 parameter pengaturan global, dan 21 atribut `crowd_events`. |
| **Deployment** | Docker (multi-stage, *non-root user*) & Docker Compose | Menjalankan container `frontend` (port publik `8007`) dan `backend` (port internal `8000`) + volume `silentguard-data`. |

---

## 2. Penangkapan Audio Non-Blocking (`AudioWorklet`) & Privasi

Pada sisi browser (`frontend/lib/audio-capture.ts`), perekaman suara dari mikrofon diproses melalui **`AudioWorklet`** dan bukan `ScriptProcessorNode` konvensional:

- **Bebas *jank* pada antarmuka:** `AudioWorklet` berjalan di *dedicated audio rendering thread*, sementara `AnalyserNode` merender grafik *waveform* di kanvas secara lokal pada **60 FPS** dengan beban CPU stabil di bawah **2%**.
- **Jendela geser (*sliding window*):** Setiap **1,0 detik** (`HOP_SECONDS = 1.0`), sistem mengambil potongan **5,0 detik** audio mono *float32* (`110.250 sampel` = `441.000 bytes` pada 22.050 Hz), menerapkan faktor penguatan sensitivitas mikrofon (`micGain`, default `2,5x`), lalu mengirimkannya melalui `POST /api/predict` (diteruskan Next.js rewrite ke FastAPI *same-origin*).
- **Penghalusan skor (*smoothing*):** Probabilitas mentah dari backend dihaluskan dengan rata-rata bergerak (`SMOOTHING_WINDOW = 2`) agar jarum persentase keramaian stabil dan nyaman dibaca.
- **Prinsip privasi (*privacy-by-design*):** Audio diproses sepenuhnya di memori sementara (*in-memory*), **tidak pernah ditulis ke disk, tidak dicatat ke log, dan tidak dikirim ke layanan pihak ketiga**.

---

## 3. Kontrak API Backend & Jaminan Paritas Model

Saat server FastAPI mulai berjalan (`lifespan` di `backend/main.py`), backend secara otomatis:
1. Menginisialisasi skema SQLite dan akun admin awal (jika `ADMIN_PASSWORD` diisi).
2. Memuat artefak `backend/models/MODEL_KLASIFIKASIV3-0.joblib` **satu kali ke memori**.
3. Memvalidasi versi (`3.0`), jumlah fitur (`107`), struktur `VotingClassifier(voting='soft')`, jumlah fitur terseleksi (`svm: 70, lgb: 60, et: 65`), serta *threshold* keputusan (`0.50`).
4. Menjalankan *warm-up dummy inference* agar latensi permintaan pertama langsung cepat.

### Endpoint Utama Inferensi & Kesehatan

| Metode | Endpoint | Deskripsi |
| :---: | :--- | :--- |
| `GET` | `/health` | Memverifikasi status server, versi model (`3.0`), nama artefak, jumlah fitur (`107`), seleksi fitur per estimator, dan *threshold* (`0.50`). |
| `POST` | `/predict` | Menerima `application/octet-stream` (`X-Audio-Format: float32le`, `X-Sample-Rate: 22050`), mengembalikan `noise_probability`, `label`, dan `processing_ms`. |

Contoh respons `POST /predict`:

```json
{
  "noise_probability": 0.73,
  "label": "berisik",
  "processing_ms": 48
}
```

### Uji Paritas Otomatis (*Training–Inference Parity*)
Agar tidak terjadi *training-serving skew*, proyek menyediakan rangkaian pengujian otomatis di `backend/tests/test_parity.py` yang memastikan:
1. **Identitas biner SHA-256:** Salinan `backend/models/MODEL_KLASIFIKASIV3-0.joblib` identik byte-per-byte dengan hasil pelatihan di `model3.0/MODEL_KLASIFIKASIV3-0.joblib`.
2. **Skema 107 fitur identik:** `backend/features.py` menghasilkan tepat 107 nama fitur yang cocok 100% dengan metadata bundle.
3. **Golden Reference Parity (`golden.json`):** Prediksi backend pada rekaman uji referensi wajib memiliki selisih probabilitas **`< 0,01`** terhadap keluaran notebook pelatihan.

---

## 4. Mesin Alarm Histeresis Dua Tingkat (`Alarm State Machine`)

Untuk menghindari alarm yang berkedip-kedip atau berbunyi impulsif akibat suara sesaat (kursi tergeser, batuk, benda jatuh), logika peringatan dikendalikan oleh **Alarm State Machine** (`frontend/lib/alarm-machine.ts`) yang diuji oleh **8 skenario unit test otomatis (`npm test`)**:

```{mermaid}
stateDiagram-v2
    [*] --> AMAN
    AMAN --> MENUNGGU_1 : skor >= threshold1 (60%)
    AMAN --> MENUNGGU_2 : skor >= threshold2 (75%) & jumpToAlarm2
    MENUNGGU_1 --> AMAN : skor < threshold1
    MENUNGGU_1 --> PERINGATAN_1 : bertahan >= confirmDelaySeconds (3 dtk) -> putar alarm1
    PERINGATAN_1 --> PERINGATAN_1 : tetap ramai >= alarmRepeatSeconds (10 dtk) -> ulang alarm1
    PERINGATAN_1 --> PERINGATAN_2 : skor >= threshold2 bertahan >= confirmDelaySeconds -> putar alarm2
    MENUNGGU_2 --> PERINGATAN_2 : bertahan >= confirmDelaySeconds -> putar alarm2
    PERINGATAN_2 --> PERINGATAN_2 : tetap ramai >= alarmRepeatSeconds -> ulang alarm2/alarm1
    PERINGATAN_1 --> AMAN : skor < threshold1 bertahan >= calmHoldSeconds (3 dtk)
    PERINGATAN_2 --> AMAN : skor < threshold1 bertahan >= calmHoldSeconds (3 dtk)
```

Mekanisme utama anti-*flapping*:
- **Jeda Konfirmasi (`confirmDelaySeconds`, bawaan 3 detik):** Skor harus bertahan di atas ambang selama 3 detik penuh sebelum alarm pertama kali dibunyikan.
- **Waktu Tahan Tenang (`calmHoldSeconds`, bawaan 3 detik):** Setelah alarm berbunyi, jeda diam singkat 1–2 detik tidak langsung mereset status ke `AMAN`; ruangan harus tenang konsisten minimal 3 detik.
- **Jeda Pengulangan (`alarmRepeatSeconds`, bawaan 10 detik):** Bila ruangan terus gaduh, peringatan diulang berkala setiap 10 detik secara teratur, tidak terus-menerus tanpa henti.
- **Eskalasi Langsung (`JUMP_TO_ALARM_2 = true`):** Lonjakan drastis $\ge 75\%$ langsung memicu jalur Peringatan 2 dengan halo visual merah dan prioritas interupsi tinggi.

---

## 5. Panel Admin, Keamanan, & Perekaman 21 Atribut Kejadian Keramaian

Modul tata kelola **Panel Admin** (`/admin`, `backend/admin_routes.py`, `backend/db.py`, `backend/security.py`) menyediakan kendali penuh bagi pengelola laboratorium:

### Keamanan Autentikasi
- Login menggunakan **`POST /auth/login`** dengan kata sandi di-*hash* memakai **`scrypt`**.
- Sesi dikelola melalui **cookie HTTP-only** (`sg_session`, masa berlaku 12 jam) dengan proteksi ***rate limiting*** (maksimal 5 kegagalan login per 5 menit).
- Perekaman kejadian keramaian dari dashboard menggunakan **token kejadian terautentikasi** (*hashed token* pada kolom `event_token_hash`) untuk mencegah manipulasi riwayat.

### Enam Parameter Operasional *Live* (Tanpa Restart Server)

| Parameter | Nilai Bawaan | Rentang Valid | Fungsi Operasional |
| :--- | :---: | :---: | :--- |
| `threshold1` | `60%` | 10% – 100% | Ambang skor pemicu Peringatan 1 (`alarm60%.mp3`). |
| `threshold2` | `75%` | 10% – 100% | Ambang skor pemicu Peringatan 2 (`alarm80%.mp3`). |
| `calmHoldSeconds` | `3 dtk` | 1 – 30 dtk | Durasi tenang berturut-turut sebelum status kembali `AMAN`. |
| `confirmDelaySeconds` | `3 dtk` | 0 – 30 dtk | Jeda konfirmasi sebelum alarm berbunyi (anti lonjakan sesaat). |
| `alarmRepeatSeconds` | `10 dtk` | 5 – 60 dtk | Interval pengulangan alarm selama ruangan masih ramai. |
| `micGain` | `2,5x` | 0,5x – 5,0x | Penguatan sensitivitas mikrofon sesuai akustik ruangan. |

### Skema 21 Atribut Kejadian Keramaian (`crowd_events`) & Ekspor CSV
Setiap kali kondisi ramai terjadi, sistem secara otomatis mencatat riwayat ke tabel `crowd_events` di SQLite (diperbarui tiap 5 detik selama berlangsung, dan otomatis ditandai `Terputus` jika tidak ada pembaruan > 30 detik). Admin dapat memfilter berdasarkan rentang tanggal, level, atau status, lalu mengunduhnya melalui **`GET /admin/events/export`** dalam format **CSV RFC 4180** maupun **CSV Excel Indonesia** (pemisah `;` dan koma desimal).

| Kelompok Atribut | Nama Kolom pada `crowd_events` | Informasi yang Direkam |
| :--- | :--- | :--- |
| **Waktu & Kalender (5)** | `tanggal`, `hari`, `jam_mulai`, `jam_selesai`, `jam_puncak` | Tanggal, nama hari (zona waktu lab WIB/WITA/WIT), waktu mulai, selesai, dan puncak keramaian. |
| **Durasi (2)** | `durasi_ramai_detik`, `durasi_sangat_ramai_detik` | Lama total kondisi ramai ($\ge$ Ambang 1) dan sangat ramai ($\ge$ Ambang 2). |
| **Skor & Energi (4)** | `skor_puncak`, `skor_rata_rata`, `rms_dbfs_rata_rata`, `rms_dbfs_maksimum` | Skor keramaian puncak/rata-rata (0–100) serta energi sinyal rata-rata & maksimum (dBFS). |
| **Respons Alarm (4)** | `alarm_1`, `alarm_2`, `jam_alarm_pertama`, `detik_ke_alarm_pertama` | Jumlah pemicuan alarm level 1 & 2, waktu alarm pertama, dan selisih detik dari awal kejadian. |
| **Status & Level (2)** | `level_tertinggi`, `status_kejadian` | Level puncak (`Menunggu`, `Peringatan 1`, `Peringatan 2`) dan status akhir (`Selesai`, `Berlangsung`, `Terputus`). |
| **Snapshot Konfigurasi (3)** | `ambang_1`, `ambang_2`, `mic_gain` | Rekaman konfigurasi yang berlaku saat kejadian (penting agar analisis historis tetap akurat meski setelan diubah). |
| **Audit Internal (1)** | `id` *(+ timestamp & token hash)* | Identitas unik kejadian pada tabel SQLite. |

---

## 6. Evaluasi Kinerja Operasional & Latensi Real-Time

Pengujian *benchmark* pada server backend FastAPI untuk setiap jendela audio 5 detik (110.250 sampel *float32*) menunjukkan profil latensi sebagai berikut:

| Tahap Pemrosesan per Jendela 5 Detik | Waktu Komputasi |
| :--- | :---: |
| 1. Pembacaan *buffer* PCM & validasi sinyal | **1,2 ms** |
| 2. Ekstraksi 107 fitur akustik (`librosa` STFT, RMS, 20 MFCC, spektral, 7 rasio dinamis) | **41,5 ± 4,2 ms** |
| 3. Seleksi fitur internal & inferensi *Soft Voting Ensemble* (SVM + LightGBM + Extra Trees) | **8,3 ± 1,1 ms** |
| **Total Latensi Backend** | **~51,0 ms** |
| **Total Siklus End-to-End di LAN Laboratorium (+5–12 ms jaringan)** | **< 70 ms** |

Karena total waktu siklus (**< 70 ms**) jauh di bawah interval pengiriman jendela audio (**1.000 ms**), sistem beroperasi penuh secara *real-time* tanpa penumpukan antrean (*backpressure*).

---

## 7. Containerisasi & Deployment Docker Compose

Untuk mempermudah pemasangan di komputer server laboratorium, seluruh stack dikemas dalam `Dockerfile` *multi-stage* dan `docker-compose.yml`:

```bash
docker compose up --build --detach
```

Konfigurasi produksi mencakup:
- **Dua layanan terisolasi:** `backend` (`silentguard-api:latest`, port internal `8000`, `healthcheck` memvalidasi versi Model 3.0 & 107 fitur) dan `frontend` (`silentguard-web:latest`, terekspos di **`http://localhost:8007`**, menunggu `backend` berstatus `service_healthy`).
- **Persistensi data aman:** Volume Docker **`silentguard-data`** dipasang ke `/app/data/silentguard.db`, sehingga pembaruan atau pembangunan ulang container tidak menghapus riwayat kejadian maupun akun admin.
- **Catatan akses lintas komputer:** Karena browser membatasi `getUserMedia()` pada konteks aman (*secure context*), akses mikrofon dari perangkat lain selain `localhost` memerlukan *reverse proxy* HTTPS.

---

## 8. Keterbatasan dan Arah Pengembangan Lanjutan

Secara objektif, beberapa keterbatasan yang dicatat dari hasil eksperimen ini adalah:

1. **Evaluasi per file vs per responden:** Sebagian responden mahasiswa menyumbang lebih dari satu rekaman. Evaluasi utama dilakukan pada level file (dan berbasis grup file pada uji segmen 5 detik); pengujian generalisasi lintas responden/ruangan baru dapat diperkuat dengan `StratifiedGroupKFold` berbasis ID responden dan penambahan korpus lintas ruang laboratorium.
2. **Subjektivitas pelabelan awal:** Label `berisik` dan `non-berisik` berasal dari anotasi persepsi manusia, bukan batas desibel terkalibrasi (SPL meter). Akibatnya, rekaman bisikan sangat pelan (`24-168_Berisik2.mp3`) berada di wilayah abu-abu secara akustik.
3. **Variasi perangkat keras & akustik ruang:** Karakteristik respons frekuensi mikrofon, jarak penempatan, dan gema ruangan dapat memengaruhi probabilitas langsung di lapangan, yang saat ini dikompensasi secara praktis lewat kalibrasi `micGain` dan ambang alarm di Panel Admin.
4. **Pemanfaatan data `crowd_events` untuk *active learning*:** Data historis 21 atribut kejadian yang terkumpul di laboratorium dapat dianalisis lebih lanjut (misalnya pola jam sibuk mingguan atau integrasi kalibrasi adaptif per ruangan).

---

## 9. Kesimpulan Akhir Proyek

Proyek **SilentGuard Lab** berhasil menuntaskan seluruh siklus **CRISP-DM** dari perumusan masalah hingga implementasi produksi untuk pemantauan kebisingan laboratorium secara *real-time*:

1. **Rekayasa 107 fitur akustik yang representatif:** Penggabungan 10 statistik energi RMS-dB, 15 fitur spektral, 60 koefisien MFCC, 8 *noise-floor* Mel band, 7 *spectral contrast*, serta **7 fitur rasio dinamis invarian-volume** mampu memisahkan fluktuasi percakapan gaduh dari derau latar ruangan yang stasioner.
2. **Peningkatan performa bertingkat yang terverifikasi:** Mempertahankan keragaman sampel audio tanpa *cleaning* agresif, dipadukan dengan 107 fitur dan arsitektur **Model 3.0 Soft Voting Ensemble (SVM RBF 50% + LightGBM 30% + Extra Trees 20%)**, meningkatkan akurasi *holdout* dari **91,18%** (Model 1.0) dan **92,68%** (Model 2.0) menjadi **97,50% (39/40)** dengan **presisi berisik 1,000 (nol *false alarm*)**, kestabilan 5-fold CV tertinggi (**95,00% ± 1,58%**), serta validasi segmen 5 detik sebesar **95,98% ± 1,54%**.
3. **Implementasi sistem web siap pakai di lingkungan laboratorium:** Model 3.0 terintegrasi penuh ke aplikasi **SilentGuard Lab** (Next.js + `AudioWorklet` + FastAPI + SQLite + Docker Compose) dengan latensi **< 70 ms**, jaminan paritas *training–inference*, prinsip privasi tanpa penyimpanan rekaman audio, mesin alarm histeresis dua tingkat, serta Panel Admin yang mendukung konfigurasi *live* dan ekspor CSV 21 atribut kejadian keramaian.
