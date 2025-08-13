# BMW Car Sales Classification Dataset Analysis

## Repository Outline
P0M1_jyotis_sugata.ipynb 
Python Notebook ini adalah tempat dimana data di olah dan di analisis data

P0M1_jyotis_sugata_dataset_original.csv
Data asli yang di download dari kaggle

P0M1_jyotis_sugata_dataset.csv
Data yang telah ditambahkan beberapa kategori tambahan untuk mempermudah analisa

description.md
Penjelasan dari project ini

P0M1_jyotis_sugata.twb
File save tabeau disimpan disini untuk mempermudah update analisa jika diperlukan

Contoh:
```
1. README.md - Penjelasan gambaran umum project
2. notebook.ipynb - Notebook yang berisi pengolahan data dengan python
dst.
```

## Problem Background
Saya sebagai seorang data analyst yang bekerja di BMW, memperhatikan catatan penjualan mobil BMW dari tahun 2010 sampai 2024. Data ini mencakup spesifikasi mobil yang dijual (jenis bahan bakar, jenis mesin, harga, dan lainnya), data pelanggan (rentang umur, tingkat pendapatan, dan lainnya), dan volume penjualan. Saya ditugaskan untuk mencari cara untuk meningkatkan hasil penjualan mobil.

### SMART
- Specific: Meningkatkan penjualan mobil.
- Measurable: Penjualan mobil meningkat 5%.
- Achievable: Menentukan berbagai spesifikasi seperti Model, Color, Engine_Size_L dan lainnya.
- Relevant: Memilih spesifikasi yang banyak berhasil dijual akan meningkatkan penjualan mobil
- Time-Bound: Tercapai dalam waktu 2 tahun

### Problem Statement
Tujuannya adalah untuk meningkatkan penjualan mobil hingga 5% dengan cara menentukan berbagai spesifikasi seperti model, warna, ukuran mesin, yang banyak berhasil dijual, dalam waktu 2 tahun

## Project Output
Project ini akan menjawab beberapa pertanyaan menggunakan metode 5W1H. 
- Kapan (Year) mobil paling banyak terjual? (visualisasi data)
- Apakah tren penjualan ini konsisten di semua Region, atau hanya di wilayah tertentu? (visualisasi data)
- Di mana (Region) tingkat penjualan BMW paling tinggi? (visualisasi data)
- Apa spesifikasi mobil (Model, Engine_Size, Fuel_Type, Transmission) yang paling banyak terjual? (visualisasi data)
- Apa kombinasi warna (Color) dan model (Model) yang paling diminati pembeli? (visualisasi data)
- Berapa kisaran harga yang memiliki tingkat penjualan tertinggi? (visualisasi data)
- Bagaimana distribusi kapasitas mesin (Engine_Size_L) pada mobil yang terjual? (Statistik deskriptif)
- Apakah preferensi kapasitas mesin berbeda untuk mobil di kisaran harga tinggi dan rendah? (Statistik deskriptif)
- Bagaimana pengaruh spesifikasi mobil (Model, Engine_Size, Fuel_Type, Transmission) terhadap volume penjualan mobil? (Statistik inferensial)
- Berakapakah uang yang perlu anda persiapkan untuk membeli mobil BMW? berapa kisaran harga mobil BMW yang wajar? (Statistik inferensial)
Lalu menghasilkan sebuah dashboard yang mengambarkan hasil analisa data.
https://public.tableau.com/views/P0M1_jyotis_sugata/Dashboard1?:language=en-US&publish=yes&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link

## Data
Data diambil dari kaggle
https://www.kaggle.com/datasets/sumedh1507/bmw-car-sales-dataset/data

Total ada 11 Kolom:
RangeIndex: 50000 entries, 0 to 49999
 #   Column                Non-Null Count  Dtype  
---  ------                --------------  -----  
 0   Model                 50000 non-null  object 
 1   Year                  50000 non-null  int64  
 2   Region                50000 non-null  object 
 3   Color                 50000 non-null  object 
 4   Fuel_Type             50000 non-null  object 
 5   Transmission          50000 non-null  object 
 6   Engine_Size_L         50000 non-null  float64
 7   Mileage_KM            50000 non-null  int64  
 8   Price_USD             50000 non-null  int64  
 9   Sales_Volume          50000 non-null  int64  
 10  Sales_Classification  50000 non-null  object 
dtypes: float64(1), int64(4), object(6)

Model = Model spesifik mobil BMW
Year = Tahun penjualan mobil
Region = Region penjualan mobil
Color = Warna mobil
Fuel_Type = Jenis bahan bakar mobil
Transmission = Jenis transmisi mobil (Manual atau Automatic)
Engine_Size_L = Ukuran mesin
Mileage_KM = Jarak tempuh mobil
Price_USD = Harga jual mobil
Sales_Volume = Volume penjualan mobil
Sales_Classification = Klasifikasi penjualan mobil

total terdapat 50000 baris, semua kolom tidak memiliki nilai null, semua tipe data sudah sesuai dengan yang seharusnya.

## Method
Project ini mengenai analisa data sehingga metode yang dipakai adalah Visualisasi data, Statistik deskriptif, Statistik inferensial. Visualisasi data akan menggunakan berbagai graph seperti line, multiple line dan bar. Statistik deskriptif akan menggunakan mean, median, modus, standart deviation, skewness, kurtosis. Statistik inferensial akan menggunakan Anova test untuk mengetest hipotesis dengan nilai p-value, dan Confidence Interval untuk mengukur upper limit dan bottom limit supaya bisa mendapatkan nilai tengah yang sewajarnya.


## Stacks
Pandas dipakai untuk manipulasi dan analisis data dalam bentuk tabel, kolom, dan baris. NumPy untuk perhitungan numerik dan manipulasi array/matriks secara efisien. Scipy stats untuk perhitungan statistik lanjutan dan distribusi probabilitas. f_oneway untuk membantu menghitung menggunakan inferensial one-way ANOVA. Matplotlib pyplot untuk membuat visualisasi data statis (grafik 2D). Matplotlib ticker FuncFormatter untuk mengatur format angka di sumbu (axis) grafik Matplotlib. Seaborn untuk membuat visualisasi data yang estetis dan informatif dengan style yang bagus. sklearn.linear_model LinearRegression untuk membangun model regresi linier. sklearn.metrics r2_score untuk menghitung R-squared (koefisien determinasi)

## Reference
`Bagian ini berisi link pendukung seperti referensi, dashboard, atau deployment`

---

**Referensi tambahan:**
- [Basic Writing and Syntax on Markdown](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax)
- [Contoh readme](https://github.com/fahmimnalfrzki/Swift-XRT-Automation)
- [Another example](https://github.com/sanggusti/final_bangkit) (**Must read**)
- [Additional reference](https://www.freecodecamp.org/news/how-to-write-a-good-readme-file/)