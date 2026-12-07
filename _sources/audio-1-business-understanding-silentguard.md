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

# Business Understanding – SilentGuard Lab

## 1. Latar Belakang

Laboratorium komputer dan laboratorium riset di lingkungan perguruan tinggi merupakan ruang kerja bersama yang menuntut tingkat konsentrasi tinggi untuk praktikum, pemrograman, diskusi teknis terarah, maupun pengujian sistem. Ketika tingkat kebisingan ruangan meningkat — misalnya akibat percakapan berlebih, keramaian kelompok, atau aktivitas non-praktikum — kualitas fokus mahasiswa, kelancaran penyampaian materi instruktur, serta kenyamanan kerja bersama menurun secara signifikan.

Selama ini, pengendalian ketertiban suara di laboratorium masih mengandalkan **pengawasan manual** oleh asisten praktikum atau petugas laboratorium. Pendekatan manual memiliki tiga keterbatasan mendasar:

1. **Bersifat subjektif dan tidak konsisten.** Persepsi "ramai" berbeda antar petugas dan mudah berubah seiring kelelahan atau kesibukan mengawasi kegiatan praktikum.
2. **Tidak dapat berjalan kontinu 24/7.** Petugas tidak selalu berada di ruang laboratorium sepanjang jam operasional.
3. **Tidak menghasilkan catatan historis.** Pengelola laboratorium tidak memiliki data objektif mengenai kapan jam-jam paling ramai terjadi, berapa lama kondisi gaduh berlangsung, atau apakah peringatan suara efektif menurunkan kebisingan.

Oleh karena itu, dibutuhkan sistem pemantauan kebisingan otomatis berbasis **pemrosesan sinyal audio** dan **pembelajaran mesin (*machine learning*)** yang mampu mengenali kondisi ruangan tenang (*non-berisik*) dan gaduh (*berisik*) secara *real-time*, memberikan peringatan bertahap secara sopan, serta merekam jejak kejadian keramaian untuk keperluan evaluasi dan riset lanjutan.

## 2. Mengapa Tidak Cukup Menggunakan Ambang Desibel (dB) Sederhana?

Secara intuitif, pemantauan kebisingan sering dianggap cukup menggunakan pengukur volume sederhana (misalnya menyalakan alarm jika amplitudo melewati ambang desibel tertentu). Dalam praktik ruangan laboratorium, pendekatan berbasis volume tunggal saja **rentan gagal** karena beberapa faktor akustik:

- **Derau latar stasioner (*stationary noise*).** Pendingin ruangan (AC), kipas server, dan proyektor menghasilkan tingkat energi desibel yang cukup konstan sepanjang hari. Mikrofon yang diletakkan dekat AC dapat mencatat dB tinggi meskipun ruangan sebenarnya sepi.
- **Sensitivitas perangkat dan jarak mikrofon.** Mikrofon berbeda (laptop, webcam, mikrofon eksternal) memiliki *gain* dan respons frekuensi yang berbeda pula. Percakapan gaduh di ujung ruangan mungkin memiliki dB puncak yang mirip dengan dengungan AC dekat mikrofon.
- **Impuls sesaat (*transient spikes*).** Suara benda jatuh, kursi tergeser, atau batuk tunggal dapat melampaui ambang dB sesaat, memicu alarm palsu (*false alarm*) yang justru mengganggu suasana laboratorium.

Pendekatan *machine learning* berbasis **fitur akustik multidomain** menyelesaikan persoalan tersebut dengan membedakan **tekstur, spektrum frekuensi, dinamika naik-turun energi, dan pola vokal percakapan** dari derau latar ruangan yang stasioner.

## 3. Tujuan Proyek

Proyek **SilentGuard Lab** dirancang untuk mencapai lima tujuan utama yang terukur:

1. **Membangun model klasifikasi biner audio laboratorium yang akurat dan stabil** untuk membedakan rekaman kelas `non-berisik` (tenang) dan `berisik` (ramai/gaduh), dengan target presisi tinggi agar meminimalkan *false alarm* saat ruangan tenang.
2. **Merancang representasi fitur akustik yang tangguh terhadap variasi volume (*volume-invariant*)** dengan memadukan energi RMS-dB, fitur spektral, 20 koefisien MFCC, *noise-floor* Mel, *spectral contrast*, dan fitur rasio dinamis.
3. **Mengevaluasi perkembangan model secara bertingkat dan objektif** dari model tunggal (SVM RBF pada Model 1.0 dan 2.0) hingga arsitektur *Soft Voting Ensemble* (Model 3.0) serta eksperimen pembanding (Model 4.0 dan 5.0), menggunakan pengujian *holdout*, *Stratified 5-Fold Cross-Validation*, dan validasi segmen 5 detik berbasis grup.
4. **Mengimplementasikan sistem pemantauan web *real-time* yang responsif dan ramah privasi**, dengan latensi inferensi jauh di bawah 1 detik, penangkapan audio non-blocking melalui `AudioWorklet`, tanpa menyimpan berkas rekaman suara pengguna ke disk atau layanan pihak ketiga, serta dilengkapi mesin alarm berhisteresis dua tingkat.
5. **Menyediakan modul tata kelola admin dan perekaman telemetri kejadian keramaian** agar pengelola lab dapat menyesuaikan ambang alarm dan sensitivitas mikrofon secara langsung serta mengekspor riwayat 21 atribut kejadian ke format CSV.

## 4. Manfaat dan Pemangku Kepentingan

| Pemangku Kepentingan | Manfaat Utama |
| :--- | :--- |
| **Pengelola & Asisten Laboratorium** | Mendapatkan alat bantu pengawasan ketenangan ruang secara otomatis, objektif, dan kontinu, lengkap dengan kendali ambang alarm tanpa perlu mengubah kode. |
| **Mahasiswa & Peserta Praktikum** | Mendapatkan suasana praktikum yang lebih kondusif serta pengingat visual dan suara bertahap sebelum ruangan menjadi terlalu gaduh. |
| **Dosen Pengampu & Institusi** | Memperoleh data historis objektif (CSV) mengenai pola kepadatan dan intensitas kebisingan laboratorium per hari dan jam operasional. |
| **Peneliti & Tim Pengembang** | Memperoleh *pipeline* sains data akustik yang dapat direproduksi, tolok ukur perbandingan lintas model, serta data kejadian (*crowd events*) untuk riset lanjutan. |

## 5. Definisi Masalah Klasifikasi dan Konsep Ambang Operasional

Secara pemodelan, masalah dirumuskan sebagai **klasifikasi biner terawasi (*supervised binary classification*)**:

- **Kelas `0` (`non-berisik`):** Kondisi laboratorium yang relatif sunyi/tenang, didominasi keheningan ruangan atau derau stasioner berintensitas rendah (dengung AC, kipas komputer).
- **Kelas `1` (`berisik`):** Kondisi laboratorium yang ramai/gaduh dengan aktivitas percakapan, kerumunan suara vokal, atau gangguan latar yang tinggi dan fluktuatif.

Model menghasilkan keluaran kontinu berupa **probabilitas kebisingan** $P(\text{berisik} \mid \mathbf{x}) \in [0, 1]$, yang pada tampilan antarmuka web dikonversi menjadi **skor keramaian (0%–100%)**.

Hal penting dalam desain **SilentGuard Lab** adalah **pemisahan yang tegas antara ambang klasifikasi model dan ambang pemicuan alarm operasional**:

| Lapisan Keputusan | Nilai Bawaan | Peran dalam Sistem |
| :--- | :---: | :--- |
| **Deteksi Model (Model 3.0)** | **50% ($P \ge 0{,}50$)** | Batas klasifikasi biner internal model (`berisik` vs `non-berisik`). Ditampilkan sebagai indikator deteksi pada dashboard, terpisah dari pemicuan bunyi alarm. |
| **Ambang Peringatan 1** | **60%** *(dapat diatur admin 10–100%)* | Memutar audio peringatan pertama (`alarm60%.mp3`) secara santun setelah skor bertahan melewati jeda konfirmasi (*confirm delay*). |
| **Ambang Peringatan 2** | **75%** *(dapat diatur admin 10–100%)* | Memutar audio peringatan kedua (`alarm80%.mp3`) dengan prioritas interupsi tinggi dan indikator visual merah tegas saat ruangan sangat ramai. |

Pemisahan ini memungkinkan model tetap terkalibrasi secara statistik pada $\tau = 0{,}50$, sementara pengelola lab memiliki keleluasaan menyesuaikan tingkat kepekaan alarm terhadap karakteristik akustik tiap ruangan.

## 6. Gambaran Konseptual 6 Kelompok Fitur Akustik

Untuk mengubah sinyal audio mentah (22.050 sampel per detik) menjadi representasi numerik yang dapat dipelajari algoritma *machine learning*, setiap audio diringkas menjadi **107 fitur numerik** yang terbagi ke dalam enam kelompok utama:

1. **Energi RMS dalam Skala Desibel (10 fitur):** Menangkap keras-lemahnya suara pada berbagai persentil ($P_5, P_{10}, P_{25}, P_{50}, P_{75}, P_{90}, P_{95}$), rentang dinamika ($D = P_{95} - P_5$), estimasi *Signal-to-Noise Ratio* ($\text{SNR}_{\text{est}} = P_{95} - P_{10}$), dan simpangan baku energi.
2. **Deskriptor Spektral per Frame (15 fitur):** Mengukur warna dan tekstur frekuensi melalui *Spectral Flatness*, *Spectral Centroid*, *Zero-Crossing Rate* (ZCR), *Spectral Bandwidth*, dan *Spectral Rolloff* — masing-masing dihitung pada rata-rata, standar deviasi, dan bagian paling sunyi (*20% quiet-frame*).
3. **20 Koefisien MFCC / Timbre (60 fitur):** *Mel-Frequency Cepstral Coefficients* memetakan spektrum energi ke skala Mel yang meniru persepsi pendengaran manusia, sangat efektif menangkap karakteristik suara percakapan manusia. Setiap koefisien dirangkum dalam mean, std, dan nilai *quiet-frame*.
4. **Noise-Floor Mel Band (8 fitur):** Rata-rata energi pada 8 kelompok pita Mel yang diambil khusus pada 20% *frame* tersunyi untuk memetakan profil lantai derau ruangan.
5. **Spectral Contrast (7 fitur):** Mengukur selisih energi antara puncak spektrum (*peak*) dan lembah spektrum (*valley*) pada 7 sub-pita frekuensi — membedakan suara harmonik/vokal (kontras tinggi) dari derau datar (*white/pink noise* ber-kontras rendah).
6. **Rasio Dinamis Invarian-Volume (7 fitur baru Model 3.0):** Tujuh fitur turunan berbasis perbandingan (seperti `dyn_ratio`, `snr_dyn_ratio`, `hf_energy_ratio`, `cent_bw_ratio`, `roll_cent_ratio`, `flat_cent_prod`, dan `snr_ratio_p95_p5`) yang menjaga daya pisah antara percakapan ramai dan derau datar meskipun jarak sumber suara ke mikrofon berubah-ubah.

## 7. Ruang Lingkup dan Tahapan CRISP-DM

| Tahap CRISP-DM | Aktivitas yang Dikerjakan dalam Proyek SilentGuard Lab |
| :--- | :--- |
| **1. Business Understanding** | Analisis masalah kebisingan lab, penetapan metrik keberhasilan (presisi tinggi / 0 *false alarm*, latensi < 1 dtk), serta spesifikasi sistem pemantauan & panel admin. |
| **2. Data Understanding** | Pengumpulan korpus 200–201 rekaman MP3 laboratorium Universitas Trunojoyo Madura (kelas `berisik` & `non-berisik`), EDA durasi & waveform, serta audit duplikasi MD5 & kemiripan Mel. |
| **3. Data Preparation** | Penyeragaman sinyal audio menjadi mono *float32* 22.050 Hz, transformasi STFT ($N_{\text{FFT}}=2048$, *hop*=512), ekstraksi 107 fitur akustik, serta pembagian data terstratifikasi 80:20 dan 1.197 segmen 5 detik. |
| **4. Modeling** | Eksperimen bertingkat Model 1.0 → Model 2.0 → **Model 3.0 (Soft Voting Ensemble SVM + LightGBM + Extra Trees)** → Model 4.0 & 5.0 (Pure SVM RBF pembanding), dengan `StandardScaler` + `SelectKBest` internal. |
| **5. Evaluation** | Evaluasi *holdout* (Akurasi, Precision, Recall, F1, Confusion Matrix), *Stratified 5-Fold CV*, validasi segmen 5 detik berbasis `StratifiedGroupKFold`, serta analisis kasus batas (`24-168_Berisik2.mp3`). |
| **6. Deployment** | Integrasi Model 3.0 ke aplikasi web Next.js + FastAPI + SQLite, `AudioWorklet` 60 FPS, `Alarm State Machine` histeresis 2 tingkat, Panel Admin & ekspor CSV 21 atribut, uji paritas otomatis, dan containerisasi Docker Compose (port 8007). |

## 8. Kesimpulan Business Understanding

Masalah kebisingan di laboratorium tidak cukup ditangani secara manual ataupun dengan pengukur desibel sederhana karena sifat derau ruangan yang stasioner dan variasi perangkat mikrofon. Dengan memformulasikan masalah sebagai klasifikasi biner berbasis **107 fitur akustik** yang dipadukan dengan arsitektur *ensemble* terkalibrasi, sistem **SilentGuard Lab** tidak hanya mampu mendeteksi keramaian secara akurat, tetapi juga memisahkan batas deteksi statistik dari ambang peringatan operasional sehingga ramah digunakan di lingkungan akademik. Rincian data mentah, eksplorasi sinyal, dan proses ekstraksi 107 fitur dibahas pada bab berikutnya: **[Data Understanding & Ekstraksi 107 Fitur Akustik](./audio-2-data-understanding-ekstraksi-fitur.ipynb)**.
