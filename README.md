# Peramalan Time Series: International Airline Passengers (1949–1960)

Repositori ini berisi pengerjaan **Tugas Individu Peramalan Time Series** untuk mata kuliah **Sains Manajemen (KOM)**, mencakup pemodelan dengan metode statistik klasik, SARIMA (Box-Jenkins), serta metode *soft computing* (MLP dan LSTM).

## Disusun Oleh
* **Nama:** Diayu Nur Aini
* **NIM:** 24/537751/PA/22792
* **Program Studi:** Ilmu Komputer, Departemen Ilmu Komputer dan Elektronika, FMIPA Universitas Gadjah Mada

---

## Deskripsi Dataset
* **Nama Dataset:** International Airline Passengers (1949–1960)
* **Sumber Publik:** [GitHub — Jason Brownlee Datasets (`airline-passengers.csv`)](https://raw.githubusercontent.com/jbrownlee/Datasets/master/airline-passengers.csv)
* **Jumlah Observasi:** 144 observasi bulanan (Januari 1949 – Desember 1960)
* **Pembagian Data (Kronologis 80:20):**
  * **Data Latih:** 115 observasi (Januari 1949 – Juli 1958)
  * **Data Uji:** 29 observasi (Agustus 1958 – Desember 1960)
* **Karakteristik:** Memiliki tren naik jangka panjang dan pola musiman tahunan ($m = 12$) bersifat multiplikatif.

---

## Struktur Repositori
```text
.
├── Laporan_24537751PA22792_Diayu Nur Aini.pdf   # Laporan lengkap analisis dan interpretasi manajerial
├── Tugas_Time_Series_Diayu_Nur_Aini.ipynb       # Notebook Python (reproducible end-to-end)
├── airline-passengers.csv                       # Dataset (opsional; juga diunduh otomatis via notebook)
└── README.md                                    # Dokumentasi repositori
```

---

## Ringkasan Hasil Evaluasi (Data Uji)

Seluruh metode dievaluasi pada 29 periode data uji yang sama (Agustus 1958 – Desember 1960), diurutkan berdasarkan nilai RMSE terkecil:

| Peringkat | Metode | MAE (Ribu) | RMSE (Ribu) | MAPE (%) |
| :---: | :--- | :---: | :---: | :---: |
| 1 | **MLP (rata-rata 3 run, $w = 12$)** | **16.94** | **21.14** | **4.08%** |
| 2 | **Holt-Winters (Add Trend, Mul Seasonal)** | **21.96** | **26.04** | **4.82%** |
| 3 | LSTM (rata-rata 3 run, $w = 12$) | 24.69 | 31.17 | 5.87% |
| 4 | $\text{SARIMA}(1,1,1)(1,1,1)_{12}$ | 25.27 | 31.79 | 5.43% |
| 5 | Linear Trend Regression | 55.99 | 73.80 | 12.07% |
| 6 | Simple Exponential Smoothing (SES) | 81.45 | 93.13 | 20.20% |
| 7 | Naive Forecast (Baseline) | 81.45 | 93.13 | 20.20% |
| 8 | Moving Average ($n = 12$) | 71.78 | 96.83 | 14.65% |

**Kesimpulan Singkat:**
* **MLP ($w = 12$)** memberikan akurasi tertinggi untuk peramalan operasional jangka pendek (*1-step-ahead*).
* **Holt-Winters (Tren Aditif, Musiman Multiplikatif)** menjadi metode terbaik untuk peramalan *multi-step* jangka menengah hingga panjang (29 bulan sekaligus) tanpa pembaruan data aktual bulanan.

---

## Cara Menjalankan Notebook

### 1. Melalui Google Colab (Direkomendasikan)
Buka notebook secara langsung di Google Colab melalui tautan berikut, lalu jalankan seluruh sel secara berurutan (**Runtime → Run all**):
* [Buka di Google Colab](https://colab.research.google.com/drive/1kUPfGwUWXcsVH_F_5I2Cso6xUwDasPqi?usp=sharing)

### 2. Melalui Lingkungan Lokal (Jupyter Notebook)
1. Clone repositori ini:
   ```bash
   git clone <URL-REPOSITORI-ANDA>
   cd <NAMA-FOLDER-REPOSITORI>
   ```
2. Install dependensi Python yang diperlukan:
   ```bash
   pip install pandas numpy matplotlib statsmodels scikit-learn tensorflow jupyter
   ```
3. Jalankan Jupyter Notebook dan buka `Tugas_Time_Series_Diayu_Nur_Aini.ipynb`, lalu pilih **Restart & Run All**. Dataset akan diunduh otomatis dari sumber publik saat sel pertama dijalankan.
