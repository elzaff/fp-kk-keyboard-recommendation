# Optimasi Prediksi Kata Keyboard Menggunakan Fuzzy Logic dengan GA dan PSO

**Final Project Kecerdasan Komputasional - Institut Teknologi Sepuluh Nopember**

## Demo dengan 1 Juta Train
[Link Demo](https://elzaff-keyboard-recommendation.hf.space/)

## Anggota Kelompok 15

| NRP | Nama |
| :--- | :--- |
| 5054241020 | Fazle Mawla Wahyuhanda |
| 5054241025 | Rafli Djanuar Anangsyah |
| 5054241035 | Nazhif Berlian Nashrullah |

---

## Deskripsi Proyek

Proyek ini mengimplementasikan sistem prediksi kata untuk keyboard virtual menggunakan pendekatan hybrid yang menggabungkan **N-Gram Probabilistic Model** dengan **Fuzzy Logic**. Parameter fuzzy dioptimasi menggunakan dua metode metaheuristik: **Genetic Algorithm (GA)** dan **Particle Swarm Optimization (PSO)**.

Sistem ini dirancang untuk mengatasi keterbatasan model N-Gram murni yang sering gagal ketika menghadapi konteks yang jarang muncul (sparse data) atau gaya bahasa informal (slang).

---

## Fitur Utama

- **N-Gram Language Model** dengan mekanisme backoff (Trigram → Bigram → Unigram)
- **Laplace Smoothing** untuk menangani zero-frequency problem
- **Fuzzy Logic (Metode Mamdani)** untuk menggabungkan probabilitas dan popularitas kata
- **Genetic Algorithm** untuk optimasi parameter membership function
- **Particle Swarm Optimization** sebagai alternatif metode optimasi
- **Preprocessing Pipeline** dengan normalisasi 5.898 kata slang Indonesia
- **Evaluasi 4 Skenario** pengujian yang komprehensif

---

## Struktur Notebook

| No | Section | Deskripsi |
|----|---------|-----------|
| 1 | Setup & Dependencies | Instalasi dan import library yang diperlukan |
| 2 | Load & Merge Dictionaries | Memuat kamus slang dari CSV dan TXT |
| 3 | Data Loading & Preprocessing | Load dataset Indo4B (10 juta baris) dan preprocessing |
| 4 | Model Base (N-Gram) | Implementasi model baseline probabilistik |
| 5 | Model Fuzzy Manual | Fuzzy Logic dengan parameter manual |
| 6 | Model Fuzzy GA | Optimasi parameter menggunakan Genetic Algorithm |
| 7 | Model Fuzzy PSO | Optimasi parameter menggunakan PSO |
| 8 | Pengujian 4 Skenario | Evaluasi komprehensif keempat model |
| 9 | Perbandingan Waktu | Benchmark kecepatan inferensi |
| 10 | Analisis Komprehensif | Perbandingan dan visualisasi hasil |
| 11 | Export Model | Menyimpan model untuk deployment Streamlit |

---

## Dataset

| Dataset | Deskripsi | Jumlah |
|---------|-----------|--------|
| Indo4B | Corpus bahasa Indonesia untuk training N-Gram | 10.000.000 baris |
| Colloquial Indonesian Lexicon | Kamus slang format CSV | ~15.000 entries |
| Slangwords TXT | Kamus slang format JSON | ~3.000 entries |
| **Total Slang Dictionary** | Gabungan kedua kamus | **5.898 entries** |

---

## Model yang Diimplementasikan

### 1. Base N-Gram Model
Model baseline menggunakan probabilitas statistik dengan formula Laplace Smoothing:

```
P(word|context) = (count(context, word) + 1) / (total(context) + V)
```

Mekanisme backoff: Trigram → Bigram → Unigram

### 2. Fuzzy Manual Model
Fuzzy Logic dengan parameter yang ditentukan secara manual:

**Variabel Input:**
- Probabilitas: Low (0.15), Medium (0.45), High (0.85)
- Popularitas: Rare (2.0), Common (4.5), Very Common (7.0) dalam skala log₁₀

**Fuzzy Rules:**
1. IF Prob=High AND Pop=Very_Common THEN Excellent (0.9)
2. IF Prob=Medium AND Pop=Common THEN Good (0.6)
3. IF Prob=Low BUT Pop=Very_Common THEN Fair (0.45)
4. OTHERWISE → Poor

**Final Score:**
```
Score = 0.6 × Probabilitas + 0.4 × Fuzzy_Score
```

### 3. Fuzzy GA Model
Parameter fuzzy dioptimasi menggunakan Genetic Algorithm:
- **Populasi:** 50 individu
- **Generasi:** 30
- **Crossover:** Two-Point (probability 0.7)
- **Mutasi:** Gaussian (probability 0.2)
- **Seleksi:** Tournament (size 3)
- **Fitness:** Top-3 Accuracy pada validation set

### 4. Fuzzy PSO Model
Parameter fuzzy dioptimasi menggunakan Particle Swarm Optimization:
- **Swarm Size:** 30 particles
- **Iterasi:** 30
- **Inertia Weight (w):** 0.5
- **Cognitive Parameter (c1):** 1.5
- **Social Parameter (c2):** 1.5

---

## Skenario Pengujian

| Skenario | Nama | Tujuan |
|----------|------|--------|
| S1 | Generalization Test | Menguji kemampuan prediksi pada data yang tidak pernah dilihat |
| S2 | Slang Robustness | Memvalidasi modul preprocessing normalisasi slang |
| S3 | Short Context | Menguji mekanisme backoff dengan konteks minimal (1 kata) |
| S4 | Rare Context Conflict | Menguji prediksi ketika konteks jarang tapi target populer |

---

## Hasil Eksperimen

### Performa Model pada Skenario 4 (Key Differentiator)

Skenario 4 adalah skenario kunci yang menunjukkan keunggulan Fuzzy Logic:
- **Kriteria:** Konteks bigram jarang (≤5 kali) + Target sangat populer (>50 kali) + Bukan stopword
- **Hasil:** Model Fuzzy (GA/PSO) secara signifikan mengungguli Base model karena bobot popularitas dapat "menyelamatkan" prediksi ketika probabilitas N-Gram lemah

### Trade-off Akurasi vs Kecepatan

- **Base Model:** Tercepat, akurasi baseline
- **Fuzzy Models:** Sedikit lebih lambat (~20-40% overhead), akurasi lebih tinggi pada edge cases

---

## Cara Menjalankan

### Prerequisites
```bash
pip install datasets scikit-fuzzy deap matplotlib seaborn pandas numpy tqdm ipywidgets
```

### Menjalankan Notebook
1. Upload notebook ke Kaggle atau Google Colab
2. Pastikan dataset tersedia:
   - `/kaggle/input/kamusalay/colloquial-indonesian-lexicon.csv`
   - `/kaggle/input/slangwords-and-stopwords-bahasa-indonesia/slangwords.txt`
   - `/kaggle/input/slangwords-and-stopwords-bahasa-indonesia/stopwords.txt`
3. Jalankan semua cell secara berurutan

### Output Files
- `brain_data_processor.pkl` - Data processor dengan N-Gram frequencies dan slang dictionary
- `brain_params.json` - Parameter hasil optimasi GA dan PSO

---

## Library yang Digunakan

| Library | Kegunaan |
|---------|----------|
| `datasets` | Load dataset Indo4B dari Hugging Face |
| `scikit-fuzzy` | Implementasi Fuzzy Logic |
| `deap` | Framework Genetic Algorithm |
| `pandas` | Manipulasi data |
| `numpy` | Komputasi numerik |
| `matplotlib` & `seaborn` | Visualisasi |
| `tqdm` | Progress bar |

---


## Referensi

- Dataset Indo4B: [Hugging Face - taufiqdp/indo4b](https://huggingface.co/datasets/taufiqdp/indo4b)
- Colloquial Indonesian Lexicon: [Kaggle Dataset](https://www.kaggle.com/datasets/ilhamfp31/colloquial-indonesian-lexicon)
- Slangwords Indonesia: [Kaggle Dataset](https://www.kaggle.com/datasets/setiawanwicaksono/slangwords-and-stopwords-bahasa-indonesia)

---

*Final Project Kecerdasan Komputasional - Semester Ganjil 2025/2026*
