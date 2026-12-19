# deteksi-pembukaan-lahan-merauke
Tugas besar Pengolahan Citra Digital tahun ajaran 2026/2027. Program Studi Informatika Institut Teknologi Kalimantan. Repo ini membahas tentang deteksi pembukaan lahan food estate Merauke dari citra Sentinel-2 (2023 vs 2026)

Kelompok 5
- Christian Imanuel Admojo (11241022)  Tahap 1–3: akuisisi, eksplorasi, prapemrosesan
- Muhammad Iqbal Ferhan    (11241056)  Tahap 4–6: segmentasi, ekstraksi fitur, representasi
- Lisa Sapitri             (11241041)  Tahap 7  : analisis, evaluasi, diskusi

## Pertanyaan
Berapa hektare lahan yang dibuka untuk food estate di AOI Merauke antara September 2023 dan Agustus 2026, dan apakah pola petaknya beraturan?

## Isi repositori
| Berkas | Keterangan |
|---|---|
| `deteksi_pembukaan_lahan_merauke.ipynb` | Notebook utama, tahap 1–7 dari data mentah sampai angka akhir |
| `model_random_forest_merauke.ipynb` | Model ML tambahan (Random Forest) pembanding Otsu tahap 4; dijalankan setelah notebook utama karena membaca berkas di `processed/` |
| `aoi.geojson` | Batas AOI (WGS84), ±20,1 × 20,1 km |

## Data
Citra tidak disimpan di repo karena ukurannya besar. Unduh dari folder Drive berikut:
**Tautan data:** https://drive.google.com/drive/folders/1yM-iPBz2bygeXjm6sq-D_BkE_levHWFZ?usp=sharing

| | Scene 2023 | Scene 2026 |
|---|---|---|
| Misi | Sentinel-2A | Sentinel-2B |
| ID produk | S2A_MSIL2A_20230902T010731_N0510_R045_T54MUS_20240914T190150 | S2B_MSIL2A_20260812T010729_N0512_R045_T54MUS_20260812T025841 |
| Tanggal & jam (UTC) | 2023-09-02 01:09:21 | 2026-08-12 01:09:14 |
| Level | L2A | L2A |
| Awan di AOI | 0% | 0% |
| Kanal | B2, B3, B4, B8, B11, B12, SCL, AOT | B2, B3, B4, B8, B11, B12, SCL, AOT |
| Ukuran piksel | 10 m (B11, B12 di-resample dari 20 m) | 10 m |
| Sistem koordinat | EPSG:32754 (UTM 54S) | EPSG:32754 (UTM 54S) |
| Nama berkas | `Merauke_S2_20230902.tif` | `Merauke_S2_20260812.tif` |

## Cara menjalankan
1. Simpan kedua berkas `.tif` di Google Drive, misalnya pada folder `MyDrive/PCD Tubes Kelompok 5/Citra/`.
2. Buka notebook di Google Colab (File → Upload notebook, atau buka dari Drive).
3. Jalankan semua sel (*Runtime → Run all*) dan izinkan akses Drive. Notebook mencari berkas `.tif` secara otomatis; jika tidak ditemukan, berkas bisa diunggah manual.
4. Hasil antara dan akhir (citra prapemrosesan, mask, peta label, tabel fitur, kode rantai, titik kebenaran dasar, peta hasil) tersimpan di subfolder `processed/`.

## Versi pustaka
Dijalankan di Google Colab (Python 3).

| Pustaka | Versi |
|---|---|
| numpy | 2.4.6 |
| pandas | 2.2.3 |
| rasterio | 1.5.2 |
| opencv-python | 4.14.0 |
| scikit-image | 0.25.2 |
| scipy | 1.16.3 |
| matplotlib | 3.10.0 |
| scikit-learn | 1.6.1 |

## Benih acak
- `np.random.default_rng(42)`: sampling terstratifikasi 160 titik kebenaran dasar (tahap 7)
- `np.random.default_rng(0)`: subsampel 5.000 piksel untuk grafik normalisasi (tahap 3)

## Hasil utama
- Luas pembukaan lahan: **3.875,81 ha** (45 petak), ambang Otsu ΔNDVI = 0,2661
- 32 dari 44 petak lepas berbentuk beraturan
- Evaluasi 160 titik: akurasi 95%, presisi 90%, recall 100%, IoU 90%

## Atribusi
Contains modified Copernicus Sentinel data 2023, 2026.

| `model_random_forest_merauke.ipynb` | Model ML tambahan (Random Forest) pembanding Otsu tahap 4; dijalankan setelah notebook utama karena membaca berkas di `processed/` |
