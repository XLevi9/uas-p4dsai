# Evaluasi Random Forest, Support Vector Machine, dan Kalibrasi Probabilitas untuk Klasifikasi Status Putus Studi Mahasiswa

*English version: Evaluating Random Forest, Support Vector Machine, and Probability Calibration for University Dropout Classification.*

**Kelompok 6 (Program Studi Magister Kecerdasan Buatan, FMIPA, Universitas Syiah Kuala):**
- **Muhammad Ichsan** (NIM: `260820701100007`)
- **Oky Askal** (NIM: `260820701100009`)

## Link Repo Github 
```powershell
https://github.com/XLevi9/uas-p4dsai
```

## Link Presentasi Youtube
```powershell
https://www.youtube.com/watch?v=0BX9W9oJ6mM
```

## Data artikel

| Judul Artikel | Nama Jurnal | Tahun Terbit | Link Akses | Journal Rank |
|---|---|---:|---|---|
| **A.** Statistical and machine learning models for predicting university dropout and scholarship impact | PLOS ONE | 2025 | [Artikel](https://doi.org/10.1371/journal.pone.0325047) · [Predict Students’ Dropout and Academic Success — UCI](https://archive.ics.uci.edu/dataset/697/predict+students+dropout+and+academic+success) | [Q1 — Multidisciplinary, SJR 2025 = 0,726](https://www.scimagojr.com/journalsearch.php?q=10600153309&tip=sid) |
| **B.** Machine learning classifiers predict key genomic and evolutionary traits across the kingdoms of life | Scientific Reports | 2023 | [Artikel](https://doi.org/10.1038/s41598-023-28965-7) · [Dataset Codon Usage — UCI](https://archive.ics.uci.edu/dataset/577/codon+usage) | [Q1 — Multidisciplinary, SJR 2025 = 0,893](https://www.scimagojr.com/journalsearch.php?q=21100200805&tip=sid) |

Kedua jurnal terindeks Scopus. PLOS ONE diterbitkan oleh Public Library of Science, sedangkan Scientific Reports diterbitkan oleh Springer Nature melalui Nature Portfolio. [Indeks PLOS ONE](https://journals.plos.org/plosone/s/journal-information) · [Indeks Scientific Reports](https://www.nature.com/srep/about)

[PDF resmi Artikel A](https://journals.plos.org/plosone/article/file?id=10.1371%2Fjournal.pone.0325047&type=printable) · [PDF lokal Artikel A](artikel_a_romero_liao_2025.pdf) · [PDF lokal Artikel B](artikel_b_codon_2023.pdf)

Seluruh dataset proyek ini tersimpan mandiri di folder utama: [student_dropout_uci.zip](student_dropout_uci.zip) dan [codon_usage_uci.zip](codon_usage_uci.zip).

## Struktur & luaran utama

| File / Folder | Data / Cakupan | Deskripsi |
|---|---|---|
| [eksperimen_artikel_a.ipynb](eksperimen_artikel_a.ipynb) | [Mahasiswa UCI](student_dropout_uci.zip), *Graduate* & *Dropout* | **Notebook mandiri** replikasi lengkap Romero & Liao (2025): pembersihan kualifikasi 7 tingkat (*Sec. 2.2.1*), min–max & one-hot (*Sec. 2.2.2*), hapus *Enrolled* (*Sec. 2.2.3*), *feature screening* ke 25 variabel (*Sec. 2.2.4*), *propensity score matching* metode *subclass* pada data latih (*Sec. 2.2.5*), serta Random Forest (`n_estimators=500`) dengan *tuning* `max_features` $\in \{2,4,6,8,16\}$ via 5-fold CV (24 prediktor; `Inflation rate` hanya dipakai di PSM). |
| [eksperimen_artikel_b.ipynb](eksperimen_artikel_b.ipynb) | [Codon Usage](codon_usage_uci.zip), 5 Kingdom & 3 tipe DNA | **Notebook mandiri** replikasi lengkap Hallee & Khomtchouk (2023): 64 frekuensi kodon pada 12.962 observasi bersih, split terstratifikasi 80:20, 5-fold CV berbasis *accuracy* untuk SVM (`kernel` linear/RBF, `C`, `gamma`) pada Task 1 (Kingdom, 5 kelas) dan Task 2 (DNA-type, 3 kelas). |
| [eksperimen_gabungan_rf_svm.ipynb](eksperimen_gabungan_rf_svm.ipynb) | Data mahasiswa (679 data uji identik) | **Notebook mandiri utama integrasi & modifikasi** (berbahasa Indonesia): Baseline RF, SVM Artikel B, Modifikasi 1 (`class_weight="balanced"` + optimasi *threshold* OOF), Modifikasi 2 (*Soft-Voting Ensemble* RF+SVM), uji McNemar, tabel [hasil_perbandingan_model.csv](hasil_perbandingan_model.csv), dan grafik di [figures/](figures/). |
| [hasil_perbandingan_model.csv](hasil_perbandingan_model.csv) & [hasil_validasi_lanjutan.json](hasil_validasi_lanjutan.json) | Hasil evaluasi & validasi lanjutan | Rekap metrik 8 model pada 679 data uji serta hasil uji kalibrasi probabilitas, prediksi dini, subkelompok, dan *held-out courses*. |
| [figures/](figures/) & [figures_en/](figures_en/) | 7 grafik (ID) & 7 grafik (EN) | Visualisasi keseimbangan PSM, confusion matrix, kurva ROC, feature importance, perbandingan metrik, dan kurva kalibrasi probabilitas. |
| [paper_ieee/main.tex](paper_ieee/main.tex) · [paper_ieee/main.pdf](paper_ieee/main.pdf) | Seluruh hasil eksperimen (Bahasa Indonesia) | **Paper berformat IEEE** (LaTeX + [references.bib](paper_ieee/references.bib)), lengkap dengan abstrak, rumus, tabel perbandingan, uji McNemar, validasi lanjutan, dan grafik dari [figures/](figures/). |
| [paper_ieee/main_en.tex](paper_ieee/main_en.tex) · [paper_ieee/main_en.pdf](paper_ieee/main_en.pdf) | Seluruh hasil eksperimen (Bahasa Inggris) | **Versi Bahasa Inggris paper IEEE** beserta grafik dari [figures_en/](figures_en/). |
| [presentasi_uas_pdsai.pptx](presentasi_uas_pdsai.pptx) | Seluruh hasil eksperimen | **Slide presentasi widescreen 16:9 (15 slide)** berbahasa Indonesia lengkap dengan tabel dan grafik dari [figures/](figures/). |

## Hasil pengujian replikasi masing-masing artikel

### 1. Replikasi Artikel A — Random Forest (Romero & Liao, 2025)

- **Observasi:** 3.630 (*Graduate* & *Dropout*) → **3.395** setelah pembersihan kode kualifikasi `{12, 34}`; **2.716** latih / **679** uji.
- **PSM (*subclass*, 6 kuantil pada data latih, 140 kovariat ternumerik/one-hot):**
  - Sebelum *matching*: rata-rata `|SMD| = 0,1184` (`59,3%` kovariat `< 0,1`), rasio varians di `[0,8, 1,25]` sebesar `23,8%`.
  - Sesudah *matching*: rata-rata `|SMD| = 0,0301` (`97,9%` kovariat `< 0,1`), rasio varians di `[0,8, 1,25]` sebesar `71,3%`.
- **Parameter terbaik:** `max_features=16`, `n_estimators=500` (CV F1 *Dropout* = `0,8584`, waktu latih final `1,75` detik).

| Sumber | Accuracy | ROC-AUC | F1 (*Dropout*) | Recall (*Dropout*) | Precision (*Dropout*) |
|---|---:|---:|---:|---:|---:|
| **Replikasi Python (`eksperimen_artikel_a.ipynb`)** | **0,9028** | **0,9569** | **0,8619** | **0,8142** | **0,9156** |
| Acuan Paper (Tabel 3, R `randomForest` + `MatchIt`) | 0,8790 | 0,9350 | 0,9040 | 0,8720 | 0,9390 |

### 2. Replikasi Artikel B — SVM (Hallee & Khomtchouk, 2023)

- **Observasi:** **12.962** bersih (64 frekuensi kodon) → **10.369** latih / **2.593** uji.

| Tugas & Sumber | Parameter terbaik | Precision | Recall | Micro-F1 | Macro-F1 | Accuracy | ROC-AUC |
|---|---|---:|---:|---:|---:|---:|---:|
| **Task 1 — Kingdom (Replikasi)** | RBF, `C=10`, `gamma=100` | **0,9697** | **0,9695** | **0,9695** | **0,8911** | **0,9695** | **0,9882** |
| Task 1 — Kingdom (Tabel 1 Paper) | RBF, `C=144`, `gamma=50` | 0,9676 | 0,9676 | 0,9676 | 0,8936 | 0,9676 | 0,9406 |
| **Task 2 — DNA-type (Replikasi)** | RBF, `C=10`, `gamma=100` | **0,9981** | **0,9981** | **0,9981** | **0,9955** | **0,9981** | **0,9998** |
| Task 2 — DNA-type (Tabel 2 Paper) | RBF, `C=400`, `gamma=50` | 0,9942 | 0,9942 | 0,9942 | 0,9866 | 0,9942 | 0,9887 |

## Hasil pengujian integrasi dan modifikasi ([eksperimen_gabungan_rf_svm.ipynb](eksperimen_gabungan_rf_svm.ipynb))

Seluruh 8 konfigurasi model dievaluasi pada **679 data uji** yang sama (253 kasus *Dropout*, dari 3.395 observasi bersih hasil praproses Artikel A, 24 prediktor):

| Model | Accuracy | ROC-AUC | F1 (*Dropout*) | Recall (*Dropout*) | Precision (*Dropout*) | TP / FN (*Dropout*) |
|---|---:|---:|---:|---:|---:|---:|
| Baseline RF (Artikel A) | 0,9028 | **0,9569** | 0,8619 | 0,8142 | **0,9156** | 206 / 47 |
| SVM (Artikel B, Linear `C=10`) | 0,8999 | 0,9525 | 0,8595 | 0,8221 | 0,9004 | 208 / 45 |
| RF Balanced (`t=0,50`) | 0,8925 | 0,9536 | 0,8583 | **0,8735** | 0,8435 | **221 / 32** |
| **RF Balanced (`t*=0,60` OOF)** | **0,9043** | 0,9536 | **0,8682** | 0,8458 | 0,8917 | 214 / 39 |
| SVM Balanced (`t=0,50`, RBF `C=100, gamma=0,01`) | 0,8925 | 0,9476 | 0,8554 | 0,8538 | 0,8571 | 216 / 37 |
| SVM Balanced (`t*=0,39` OOF) | 0,8925 | 0,9476 | 0,8583 | **0,8735** | 0,8435 | **221 / 32** |
| Ensemble RF+SVM (`t=0,50`) | 0,8984 | 0,9555 | 0,8628 | 0,8577 | 0,8680 | 217 / 36 |
| Ensemble RF+SVM (`t*=0,48` OOF) | 0,8969 | 0,9555 | 0,8622 | 0,8656 | 0,8588 | 219 / 34 |

### Ringkasan Validasi Lanjutan ([hasil_validasi_lanjutan.json](hasil_validasi_lanjutan.json))

- **Kalibrasi probabilitas:** SVM Linear meraih kalibrasi terbaik (`Brier = 0,0724`, `ECE = 0,0142`), sementara penyeimbangan bobot kelas menurunkan mutu kalibrasi RF (`Brier = 0,0848`, `ECE = 0,0917`).
- **Prediksi dini (*early prediction*):** Performa pada Stage 0 (*Enrollment*, F1 Baseline RF = `0,7202`) meningkat tajam ketika nilai semester pertama tersedia pada Stage 1 (F1 Baseline RF = `0,8559`) hingga Stage 2 (Akhir Semester 2, F1 RF Balanced OOF = `0,8682`).
- **Analisis subkelompok:** Pada subkelompok penerima beasiswa (`Scholarship: Yes`, `n = 181`, 24 *Dropout*), akurasi Baseline RF mencapai `92,82%` namun *recall* masih rendah (`0,5833`).
- **Uji generalisasi *held-out courses*:** Evaluasi pada 4 program studi terpisah (`9238, 9147, 9254, 9085`; `n_train = 2.394`, `n_test = 1.001`) menghasilkan F1 *pooled* tertinggi pada SVM Linear (`0,8780`), diikuti RF Balanced OOF (`0,8631`), Baseline RF (`0,8619`), dan Ensemble RF+SVM OOF (`0,8462`).

## Cara menjalankan

Dari folder utama proyek (ketiga notebook bersifat mandiri dan tidak bergantung pada skrip `.py` eksternal):

```powershell
python -m pip install -r requirements.txt jupyter
jupyter notebook
```

Lalu buka dan jalankan notebook sesuai kebutuhan:
1. [eksperimen_artikel_a.ipynb](eksperimen_artikel_a.ipynb) — Replikasi Random Forest + PSM (Romero & Liao, 2025).
2. [eksperimen_artikel_b.ipynb](eksperimen_artikel_b.ipynb) — Replikasi SVM pada *Codon Usage* (Hallee & Khomtchouk, 2023).
3. [eksperimen_gabungan_rf_svm.ipynb](eksperimen_gabungan_rf_svm.ipynb) — Integrasi, modifikasi, uji McNemar, dan grafik perbandingan.
