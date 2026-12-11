# uas-2802402905-peruvian-banks-roa
# UAS Enterprise Analytics: Analisis Profitabilitas & Prediksi ROA Bank Peru

**Enterprise Analytics – Ujian Akhir Semester (UAS) Take-Home Project**

| | |
|---|---|
| **Nama** | Patricia Aurelia |
| **NIM** | 2802402905 |
| **Kelas** | LA18 |
| **Laporan** | [`Report/Report_2802402905_Patricia.docx`](Report/Report_2802402905_Patricia.docx) |
| **Notebook** | [`Notebook/2802402905_analysis.zip`](Notebook/2802402905_analysis.zip) (berisi `2802402905_analysis_fixed.ipynb`) |

## Ringkasan kasus

Sektor perbankan Peru memegang peranan sentral dalam perekonomian dan sangat terkonsentrasi. Proyek ini menganalisis kinerja profitabilitas (ROA dan ROE) dari 8 bank terpilih di Peru (BCP, BBVA, Scotiabank, Interbank, Mibanco, Pichincha, Falabella, dan Ripley) selama periode 2010–2025. Analisis dilakukan secara berlapis: **Deskriptif** (tren historis dan korelasi rasio keuangan), **Prediktif** (prediksi ROA 2026–2027 dengan Linear Regression dan Random Forest, dibandingkan dengan baseline naive), serta **Preskriptif** (rekomendasi strategis berdasarkan hasil analisis dan prediksi).

## Dataset

| | |
|---|---|
| **Dataset** | smv-eeff: laporan keuangan ternormalisasi entitas yang diawasi SMV (Peru) |
| **Sumber asli** | Superintendencia del Mercado de Valores (SMV) – Portal Data Terbuka Peru |
| **Repository data** | https://github.com/AtlasLedger/smv-eeff |
| **Lisensi** | Open Data Commons Open Database License (ODbL) 1.0 |
| **Periode digunakan** | 2010 – 2025 (laporan tahunan, individual, plan `F` = bank) |
| **File utama** | `resumen_anual.csv`, `empresas.parquet`, `ratios.parquet` |
| **Tanggal akses** | 10 Desember 2026 |

Detail data mentah dan catatan kualitas data ada di [`Data/Raw/README.md`](Data/Raw/README.md).

## Pertanyaan kunci

| # | Tipe | Pertanyaan |
|---|---|---|
| KQ1 | Deskriptif | Bagaimana perbandingan profitabilitas (ROA, ROE, NIM, cost-to-income) bank-bank terpilih di Peru pada periode 2010–2025? |
| KQ2 | Deskriptif / Diagnostik | Apa saja faktor kunci yang mendorong perbedaan ROA antar bank? |
| KQ3 | Prediktif | Dapatkah ROA diprediksi secara akurat untuk tahun 2026–2027? |
| KQ4 | Preskriptif | Rekomendasi strategis apa yang dapat diturunkan dari analisis komparatif dan prediktif tersebut? |

## Dashboard

- **Screenshots:** [`dashboard/screenshots/`](dashboard/screenshots/) (`page 1.jpeg`, `page 2.jpeg`, `page 3.jpeg`)
- Tabel yang dipakai dashboard ada di [`Data/processed/processed.zip`](Data/processed/processed.zip)

## Struktur repository

```
uas-2802402905-peruvian-banks-roa/
├── README.md
├── requirements.txt
├── Notebook/
│   └── 2802402905_analysis.zip        # 2802402905_analysis_fixed.ipynb + CSV output
├── dashboard/
│   └── screenshots/                   # page 1–3 dashboard
├── Data/
│   ├── Raw/
│   │   ├── README.md                  # sumber, lisensi, catatan kualitas data
│   │   ├── Raw data .zip              # resumen_anual.csv, ratios.parquet, empresas.parquet
│   │   └── metadata/
│   │       └── Meta data.zip          # file validasi dari AtlasLedger
│   └── processed/
│       └── processed.zip              # fact_profitability, forecast_roa, summary_by_bank,
│                                      # model_results, correlation_matrix (CSV)
└── pipeline/
    └── data_pipeline.png
```

## Cara menjalankan notebook

Notebook memakai seed tetap (`random_state = 42`) dan mengambil data langsung dari repository AtlasLedger/smv-eeff, jadi data mentah tidak perlu diunduh manual.

**Google Colab (direkomendasikan)**

Notebook ditulis untuk Colab (memakai folder `/content` dan `google.colab.files`), jadi cara ini berjalan tanpa perubahan apa pun.

1. Unduh [`Notebook/2802402905_analysis.zip`](Notebook/2802402905_analysis.zip) dari repository ini, lalu ekstrak.
2. Buka https://colab.research.google.com → **File → Upload notebook** → pilih `2802402905_analysis_fixed.ipynb`.
3. Pilih **Runtime → Run all**.
   - Cell 1 meng-install library (`pandas`, `numpy`, `matplotlib`, `seaborn`, `scikit-learn`, `statsmodels`, `pyarrow`).
   - Cell 2 meng-clone https://github.com/AtlasLedger/smv-eeff ke `/content/smv-eeff` dan membaca `data/csv/resumen_anual.csv`.
   - Cell 11 menyimpan hasil ke folder `output/` dan otomatis mengunduhnya ke komputer (izinkan *multiple downloads* jika browser bertanya).

**Jupyter lokal**

```bash
git clone https://github.com/patriciaaurelia2508/uas-2802402905-peruvian-banks-roa.git
cd uas-2802402905-peruvian-banks-roa
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
pip install jupyter statsmodels pyarrow
cd Notebook
unzip 2802402905_analysis.zip                       # Windows: klik kanan → Extract All
cd 2802402905_analysis
jupyter notebook 2802402905_analysis_fixed.ipynb
```

Sebelum **Kernel → Restart & Run All**, ubah dua hal khusus Colab:

1. **Cell 2:** hapus baris `os.chdir("/content")` (folder itu hanya ada di Colab). `git` harus sudah ter-install, karena cell ini meng-clone smv-eeff ke folder notebook.
2. **Cell 11:** hapus baris `from google.colab import files` beserta loop `files.download(...)` di bawahnya. File hasil tetap tersimpan di `smv-eeff/output/`.

**Output:** grafik `roa_trend.png`, `roa_heatmap.png`, `correlation.png`, `roa_forecast.png`, dan lima tabel CSV di `output/` (`fact_profitability.csv`, `forecast_roa.csv`, `summary_by_bank.csv`, `model_results.csv`, `correlation_matrix.csv`). Tabel ini sama dengan isi [`Data/processed/processed.zip`](Data/processed/processed.zip) dan dipakai sebagai sumber dashboard.

**Tanpa clone (offline):** data mentah yang sama juga tersedia di [`Data/Raw/Raw data .zip`](Data/Raw/Raw%20data%20.zip). Ekstrak, lalu di Cell 3 ganti path `"data/csv/resumen_anual.csv"` dengan lokasi `resumen_anual.csv` hasil ekstrak, dan lewati Cell 2.

## Data berukuran besar

Data mentah (`resumen_anual.csv` ±4 MB, `ratios.parquet` ±2,8 MB) dan data olahan disimpan dalam bentuk `.zip` agar ukuran repository tetap kecil. Notebook tidak membutuhkan file zip ini karena mengambil data terbaru langsung dari repository smv-eeff; zip disertakan sebagai arsip snapshot data yang dipakai saat analisis.

## AI use statement

Gemini (Google AI) was used to assist with code debugging (e.g., fixing pandas DataFrame errors), brainstorming the Power BI dashboard layout, and refining the academic language of the final report. All numbers and results come from the notebook executed by the author; AI was not used to create or fabricate data. Every output and analytical insight was checked and validated by the author. The specific tools, example prompts, and what was changed are detailed in the Appendix A (AI Tool Disclosure) of the report.
