# Data Analysis Dashboard Project

Project ini merupakan analisis data menggunakan Python untuk menghasilkan visualisasi serta insight dari beberapa dataset e-commerce.

---

## Struktur Folder

```
submission/
├── dashboard/
│   ├── main_data.csv
│   └── dashboard.py
├── data/
│   ├── customers_dataset.csv
│   ├── order_items_dataset.csv
│   ├── order_payments_dataset.csv
│   └── orders_dataset.csv
├── notebook.ipynb
├── README.md
├── requirements.txt
└── url.txt
```

---

## Dataset

Project ini menggunakan beberapa dataset e-commerce, yaitu:

* customers_dataset.csv
* order_items_dataset.csv
* order_payments_dataset.csv
* orders_dataset.csv

Dataset tersebut telah melalui proses pembersihan dan penggabungan menjadi satu file utama, yaitu `main_data.csv`, yang digunakan dalam pembuatan dashboard.

---

## Cara Menjalankan Dashboard

### 1. Setup Environment
Pastikan Python sudah terinstall, kemudian install dependencies dengan perintah:
```bash
pip install -r requirements.txt
```

### 2. Menjalankan Dashboard Streamlit
Jalankan dashboard langsung dari root directory dengan perintah berikut:
```bash
streamlit run dashboard/dashboard.py
```

---

## Notebook analisis dapat diakses melalui link berikut:
https://colab.research.google.com/drive/1uH00-PPZ3XX4bwIdEoDBaYyz9nigWjKw?usp=sharing

### Live Dashboard
https://public-ecommerce-dashboard---cdcmaulida-choirunnisa-utpjuupx9h.streamlit.app/

---

## Hasil Analisis

Beberapa hasil analisis yang diperoleh:

* Tren pertumbuhan pendapatan bulanan
* Identifikasi periode dengan lonjakan penjualan tertinggi
* Analisis distribusi metode pembayaran
* Insight berbasis data untuk pengambilan keputusan bisnis

---

## Insight Utama

* Pendapatan mencapai puncak tertinggi pada bulan November akibat momentum Black Friday
* Metode pembayaran Credit Card mendominasi sebagian besar transaksi

---

## Author

Maulida Choirunnisa
