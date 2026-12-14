
# Perbandingan SARIMA dan SVR untuk Peramalan Suhu Udara Rata-Rata Bulanan Kota Surabaya

Proyek akhir mata kuliah Analisis Deret Waktu, Program Studi Sains Data, UPN "Veteran" Jawa Timur.

Nama: [Fahrudin ali akbar]
NPM: [24083010087]

## Tujuan
Membandingkan SARIMA dan Support Vector Regression (SVR) dalam meramalkan suhu udara rata-rata bulanan Kota Surabaya. Naif musiman dipakai sebagai tolok ukur dasar.

## Data
- Suhu udara rata-rata bulanan Kota Surabaya, Januari 2022 sampai Desember 2024 (36 data)
- Data latih: Januari 2022 sampai Juni 2024 (30 bulan)
- Data uji: Juli sampai Desember 2024 (6 bulan)
- Sumber: [SUMBER DAN TAUTAN DATA]

## Metode
- Uji stasioneritas dengan ADF dan KPSS
- SARIMA(0,0,1)(1,1,0)12 dengan konstanta, dipilih berdasarkan AICc
- SVR kernel RBF dengan fitur 3 lag selisih suhu dan bulan (C = 1, gamma = 0,03, epsilon = 0,2)
- Evaluasi dengan MAE, RMSE, dan MASE

## Hasil pada data uji
- Naif musiman: MAE 0,52; RMSE 0,68; MASE 0,68
- SARIMA: MAE 1,03; RMSE 1,09; MASE 1,35
- SVR: MAE 0,70; RMSE 0,81; MASE 0,92

SVR lebih akurat daripada SARIMA, tetapi keduanya belum mengalahkan naif musiman. Urutan SARIMA dan SVR berubah saat data uji diperpanjang menjadi 12 bulan.

## Progres
1. Cek stasioneritas: notebooks/01_cek_stasioneritas.ipynb
2. Eksplorasi dan pembagian data: notebooks/02_eksplorasi_dan_pembagian_data.ipynb
3. Pemodelan SARIMA: notebooks/03_pemodelan_sarima.ipynb
4. Pemodelan SVR: notebooks/04_pemodelan_svr.ipynb
5. Evaluasi dan perbandingan: notebooks/05_evaluasi_perbandingan.ipynb
6. Poster akhir: poster/Poster_ADW_SARIMA_SVR_A1_v2.pdf

## Cara menjalankan
1. Pasang pustaka: pip install -r requirements.txt jupyter
2. Jalankan notebook 01 sampai 05 secara berurutan
