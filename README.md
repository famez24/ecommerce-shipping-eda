# Indonesia E-Commerce Sales & Shipping Analysis (2023–2025)

<p align="center">
  <img width="957" height="557" alt="E-Commerce Sales & Shipping Dashboard" src="https://github.com/user-attachments/assets/5e78d333-c5dd-4b06-80ba-85ba5fef9103" />
</p>

## Project Overview
Proyek ini menganalisis data penjualan dan pengiriman e-commerce di Indonesia selama periode **Desember 2023 hingga November 2025** untuk mengevaluasi tren pendapatan, performa kategori produk, kontribusi wilayah, serta preferensi metode pembayaran pelanggan. Alur pengerjaan meliputi pembersihan dan transformasi data (*imputation* serta pemecahan nilai multi-kategori menjadi baris terpisah), eksplorasi data, pembangunan *dashboard* interaktif, hingga penyusunan rekomendasi strategi bisnis berbasis data.

## Repository Contents
```text
ecommerce-shipping-eda/
├── cleaning_data.ipynb             # Notebook Python untuk pembersihan dan eksplorasi awal data
├── shipping_data.csv               # Dataset mentah penjualan & pengiriman e-commerce (20.849 baris, 19 kolom)
├── shipping_data_clean.xlsx        # Dataset bersih hasil preprocessing dan normalisasi kategori produk
├── dashboard.pbix                  # File dashboard interaktif Power BI
├── insight_and_recommendation.pdf  # Slide presentasi berisi metodologi, hasil visualisasi, dan rekomendasi bisnis
└── README.md                       # Dokumentasi utama proyek
```

## Key Objectives
1. **Evaluasi Tren Pertumbuhan:** Mengidentifikasi pola musiman dan fluktuasi pendapatan serta volume order bulanan selama periode Desember 2023 – November 2025 untuk mengevaluasi perkembangan bisnis.
2. **Penentuan Prioritas Produk:** Memetakan kategori produk dengan volume penjualan (*quantity*) dan nilai pendapatan (*revenue*) tertinggi guna mendukung pengelolaan stok dan strategi promosi.
3. **Pemetaan Potensi Wilayah:** Mengidentifikasi kota/kabupaten dengan kontribusi pendapatan terbesar untuk memfokuskan strategi pemasaran dan distribusi.
4. **Analisis Preferensi Transaksi:** Memahami pola penggunaan metode pembayaran pelanggan untuk meningkatkan efisiensi layanan dan menekan risiko transaksi.

## Dataset & Data Cleaning Summary
* **Sumber & Dimensi:** Dataset berasal dari Kaggle dengan total **20.849 baris** dan **19 kolom** (periode Desember 2023 – November 2025).
* **Variabel Utama:** `total_qty`, `product_categories`, `Status Pesanan`, `Metode Pembayaran`, `Kota/Kabupaten`, `Ongkos Kirim Dibayar oleh Pembeli`, `Estimasi Potongan Biaya Pengiriman`, `Total Pembayaran`, dan `Waktu Pesanan Dibuat`.
* **Proses Cleaning:**
  * Melakukan imputasi pada kolom waktu pesanan yang kosong dengan mengekstrak informasi bulan dan tahun dari kolom `source_file`.
  * Memecah sel `product_categories` yang berisi lebih dari satu kategori dalam satu pesanan menjadi baris-baris terpisah (*explode/split rows*) agar agregasi per kategori akurat.

## Key Insights & Recommendations

### 1. Tren Penjualan & Promosi Musiman
* **Insight:** Pendapatan dan total order memiliki pola lonjakan yang konsisten mulai **Juli** hingga mencapai puncaknya pada **September–Oktober**. Pendapatan tertinggi tercatat pada **September 2024 (~Rp72 juta)**, sedangkan terendah pada **Februari 2024 (~Rp21 juta)**.
* **Rekomendasi:** Maksimalkan anggaran kampanye pemasaran dan ketersediaan stok pada periode puncak permintaan (**Juli–Oktober**), serta rancang promo khusus awal tahun untuk mendongkrak penjualan di kuartal pertama.

### 2. Performa Kategori Produk (Volume vs. Revenue)
* **Insight:** **Nampan / Tray** menjadi produk terlaris secara kuantitas (**8.455 unit**), diikuti **Mangkok Sambal / Saus** (**7.538 unit**) dan **Celengan** (**7.449 unit**). Namun dari sisi nilai penjualan, **Seal / Baut / Roof** menyumbang revenue terbesar (**Rp276,01 juta**), disusul **Celengan** (**Rp151,86 juta**) dan **Mangkok Sambal / Saus** (**Rp134,17 juta**).
* **Rekomendasi:** Jaga ketersediaan stok (*safety stock*) pada produk berpermintaan tinggi (*Nampan / Tray*, *Mangkok Sambal*) sekaligus tingkatkan eksposur promosi pada kategori bernilai jual tinggi (*Seal / Baut / Roof*) untuk mengoptimalkan total revenue.

### 3. Distribusi Wilayah & Strategi Pasar
* **Insight:** Kawasan **Jabodetabek** mendominasi 10 besar wilayah penyumbang pendapatan terbesar, dipimpin oleh **Kab. Tangerang** (**Rp61,56 juta**), **Kab. Bogor** (**Rp58,70 juta**), dan **Kota Tangerang** (**Rp46,54 juta**).
* **Rekomendasi:** Pertahankan dominasi dan efisiensi distribusi di wilayah Jabodetabek sebagai pasar utama, sembari memperluas penetrasi pasar ke kota-kota potensial di luar Jabodetabek (seperti Palembang dan Banyumas).

### 4. Metode Pembayaran & Digitalisasi Transaksi
* **Insight:** **COD** mendominasi transaksi dengan **10.551 order**, terpaut jauh di atas **Saldo ShopeePay** (**3.990 order**) dan **Online Payment** (**2.978 order**).
* **Rekomendasi:** Dorong peralihan pelanggan ke metode pembayaran digital (*e-wallet* dan pembayaran instan) melalui insentif *voucher* atau *cashback* guna meningkatkan efisiensi transaksi dan menekan risiko pembatalan/retur pada pesanan COD.

---
📄 **[Lihat Slide Presentasi Lengkap (PDF)](insight_and_recommendation.pdf)**
