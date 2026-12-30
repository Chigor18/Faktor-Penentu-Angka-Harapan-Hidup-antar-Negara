# Faktor Penentu Angka Harapan Hidup antar Negara: Praktikum Aljabar Linear dengan Python

Proyek ini menerapkan konsep aljabar linear, yaitu matriks, least squares, nilai dan vektor eigen, PCA, dan SVD, untuk menganalisis faktor sosial-ekonomi dan kesehatan yang berkaitan dengan angka harapan hidup. Analisis dilakukan pada data WHO dan World Bank versi updated.

Proyek ini dibuat sebagai studi kasus mata kuliah **Aljabar Linear**.

## Pertanyaan Penelitian

1. Variabel sosial-ekonomi dan kesehatan mana yang paling berasosiasi dengan harapan hidup?
2. Apakah beberapa indikator saling tumpang tindih?
3. Berapa dimensi "pembangunan kesehatan" yang tersembunyi di balik belasan indikator?
4. Dapatkah komponen utama pertama dipakai sebagai indeks untuk memeringkat negara?
5. Apakah model linear mampu memprediksi harapan hidup tahun-tahun terakhir dari data tahun-tahun sebelumnya?

## Data

- **Sumber:** [Life Expectancy (WHO) Updated, Kaggle (lashagoch)](https://www.kaggle.com/datasets/lashagoch/life-expectancy-who-updated)
- **Ukuran:** 2864 baris (179 negara × periode 2000–2015), 21 kolom, tanpa nilai kosong.
- **Target:** `Life_expectancy`.
- **Fitur:** 16 variabel numerik, termasuk status ekonomi (`Economy_status_Developed`).

Berkas CSV tidak disertakan di repository ini. Unduh dari tautan di atas, lalu letakkan di folder yang sama dengan notebook dengan nama `Life-Expectancy-Data-Updated.csv`.

## Struktur Repository

```
.
├── Praktikum_Aljabar_Linear_Life_Expectancy.ipynb   # Notebook utama (A1–A6 + Tugas 2–4)
├── Life-Expectancy-Data-Updated.csv                 # Diunduh dari Kaggle (tidak disertakan)
├── grafik/                                          # Gambar hasil analisis (PNG)
│   ├── heatmap_korelasi.png
│   ├── aktual_vs_prediksi_residual.png
│   ├── indeks_pc1_2015.png
│   ├── vif_tugas2.png
│   ├── gdp_vs_log_gdp.png
│   └── loading_pc1_maju_vs_berkembang.png
└── README.md
```

## Kebutuhan

- Python 3.10 atau lebih baru
- `numpy`, `pandas`, `matplotlib`

Pasang pustaka dengan perintah berikut:

```bash
pip install numpy pandas matplotlib
```

Notebook juga bisa dijalankan di Google Colab. Unggah CSV ke sesi Colab sebelum menjalankan sel.

## Cara Menjalankan

1. Clone repository dan letakkan CSV di folder yang sama dengan notebook.
2. Buka notebook dengan Jupyter atau Colab.
3. Pilih **Run All**, atau jalankan sel dari atas ke bawah.

Sel saling bergantung satu sama lain, jadi urutan eksekusinya penting. Jika ada sel yang dilewati, sel berikutnya akan error.

## Alur Kerja

Program dibagi menjadi tahap-tahap yang masing-masing menjawab satu konsep aljabar linear.

| Tahap | Isi | Konsep | Keluaran |
|---|---|---|---|
| **A1** | Memuat data, membentuk matriks `X` dan `y`, membagi data menurut waktu, standardisasi | Rank, matriks dummy | Bukti jebakan dummy (rank 2, bukan 3) |
| **A2** | Matriks kovarians `C = ZᵀZ/(n−1)`, korelasi tiap fitur dengan target, pasangan fitur yang tumpang tindih | Perkalian matriks, kovarians | Barplot dan heatmap korelasi |
| **A3** | Regresi least squares, R², RMSE, diagnostik VIF dan condition number | Least squares, multikolinearitas | Aktual vs prediksi, residual |
| **A4** | Nilai dan vektor eigen dari `C`, proporsi variansi, loading | Eigen, PCA | Scree plot, tabel loading |
| **A5** | SVD, teorema Eckart-Young, regresi komponen utama (PCR) | SVD, low-rank | Galat rank-k, kurva PCR |
| **A6** | Indeks PC1 untuk memeringkat negara | Interpretasi | Peringkat negara tahun 2015 |
| **Tugas 2** | Membuang `Under_five_deaths` | Multikolinearitas | Perbandingan VIF dan R² |
| **Tugas 3** | Transformasi log(GDP per kapita) | Transformasi data | Perbandingan korelasi dan RMSE |
| **Tugas 4** | PCA terpisah untuk negara maju dan berkembang | PCA per kelompok | Perbandingan loading PC1 |

### Detail Tahap

**A1 — Memuat data dan membentuk matriks.** Kolom status ekonomi berbentuk dummy. Karena dua dummy dan intersep saling bergantung, hanya satu dummy (`Economy_status_Developed`) yang dipakai. Data dibagi menurut waktu: 2000–2012 untuk latih (2327 baris) dan 2013–2015 untuk uji (537 baris). Standardisasi memakai statistik data latih saja agar tidak ada kebocoran informasi ke data uji.

**A2 — Kovarians dan korelasi.** Matriks korelasi `C` dihitung dari data latih. Korelasi tiap fitur dengan target dihitung sekaligus dengan perkalian matriks-vektor, lalu dicek terhadap `np.corrcoef`.

**A3 — Least squares dan diagnostik.** Regresi diselesaikan dengan `np.linalg.lstsq`. Kode mengecek bahwa residual tegak lurus terhadap ruang kolom (`Aᵀr ≈ 0`). VIF dihitung dari diagonal `C⁻¹`.

**A4 — Eigen dan PCA.** Vektor eigen dari `C` bersifat ortonormal. Jumlah komponen yang dibutuhkan untuk 90% variansi dihitung dari proporsi kumulatif.

**A5 — SVD dan PCR.** Kode membuktikan bahwa `λ = s²/(n−1)`, yaitu PCA dapat dihitung langsung dari SVD. Galat rank-k yang terukur dicocokkan dengan galat teoretis dari nilai singular yang dibuang. PCR dilakukan untuk k = 1 sampai p.

**A6 — Indeks PC1.** Skor PC1 dihitung untuk setiap baris. Tanda vektor eigen diluruskan agar nilai tinggi berarti kondisi lebih baik.

## Hasil Utama

- **Korelasi:** Schooling berkorelasi positif terkuat dengan harapan hidup (r = 0.725). Adult_mortality berkorelasi negatif terkuat (r = −0.944).
- **Multikolinearitas:** Infant_deaths dan Under_five_deaths berkorelasi 0.985. VIF maksimum 45.24. Membuang Under_five_deaths menurunkan VIF maksimum menjadi 14.54.
- **Prediksi:** R² uji 0.9678, RMSE uji 1.440 tahun.
- **Dimensi:** PC1 menjelaskan 47.2% variansi. Dibutuhkan 8 komponen untuk mencapai 90%.
- **PCR:** R² uji 0.9095 dengan k = 4, dan 0.9545 dengan k = 12.
- **Transformasi log:** korelasi GDP dengan harapan hidup naik dari 0.579 menjadi 0.793.

## Catatan dan Batasan

- Korelasi bukan hubungan sebab-akibat.
- Data berada pada tingkat negara, sehingga kesimpulan tidak boleh diterapkan untuk individu (ecological fallacy).
- Observasi negara yang sama pada tahun berdekatan saling bergantung. Akibatnya, R² cenderung optimistis.
- Dataset versi updated memuat nilai hasil imputasi, yang dapat memengaruhi kovarians.

## Penulis

- Rangga Putra Sugiarto (5054261043)
- Farras Rasikh Nurdiana (5054261046)
- Igor Hanggoro Danishwara (5054261021)
- Farrel Imtinan Ramadhan (5054261039)

## Lisensi

Tentukan lisensi sebelum repository dipublikasikan. Dataset yang dipakai tunduk pada lisensi Kaggle dan sumber aslinya.
