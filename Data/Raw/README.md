# Sumber Data Mentah (Raw Data)

Folder ini berisi data mentah yang digunakan untuk analisis proyek UAS Enterprise Analytics.

## Informasi Dataset
- **Nama Dataset:** smv-eeff: Laporan keuangan ternormalisasi entitas yang diawasi SMV (Peru).
- **Sumber Asli:** Superintendencia del Mercado de Valores (SMV) - Portal Data Terbuka Peru.
- **Repository Sumber:** [https://github.com/AtlasLedger/smv-eeff](https://github.com/AtlasLedger/smv-eeff)
- **Lisensi:** Open Data Commons Open Database License (ODbL) 1.0
- **Tanggal Akses:** 10 Desember 2026

## File Utama yang Digunakan
1. `resumen_anual.csv` - Data laporan keuangan tahunan dan rasio.
2. `empresas.parquet` - Data master perusahaan.
3. `ratios.parquet` - Data rasio keuangan.

*(Catatan: File asli dikompresi ke dalam `Raw data .zip` agar ukuran repository tidak terlalu besar).*

## Catatan Kualitas Data (Quality Control)
File-file validasi dari pembuat dataset (AtlasLedger) disimpan di dalam folder `metadata/`. Beberapa catatan penting mengenai data mentah ini:
- Terdapat 3 laporan keuangan (balance) yang tidak seimbang (activo != pasivo + patrimonio) dari total ±48,000 laporan.
- Terdapat 5 anomali/discrepancies dari 210,323 perbandingan dengan indeks SMV.
- Data telah dibersihkan dari *encoding error* dan *scale issue* oleh AtlasLedger sebelum digunakan.
