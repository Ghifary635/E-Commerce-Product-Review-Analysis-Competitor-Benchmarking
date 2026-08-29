# 🛒 E-Commerce Product Review Analysis & Competitor Benchmarking
> **Analisis Sentimen, Aspek Bisnis, Voice of Customer (VoC), dan Indeks Kepercayaan Orisinalitas pada Ulasan Produk Tokopedia**

---

## Ringkasan Proyek

Proyek ini berfokus pada analisis teks (*Natural Language Processing* & *Text Mining*) terhadap ulasan pelanggan (*customer reviews*) pada platform e-commerce **Tokopedia** (menggunakan dataset publik ulasan produk Tokopedia). 

Studi kasus difokuskan pada kategori **Tinta & Cartridge Printer HP** dengan total **2.300+ ulasan terverifikasi** untuk menghasilkan perbandingan *apple-to-apple* yang akurat antara toko internal dan kompetitor pasar.

Melalui pendekatan berbasis data, proyek ini mengekstraksi persepsi pelanggan (*Voice of Customer*), mengidentifikasi masalah operasional (*pain points*), memetakan sentimen ke dalam 5 pilar aspek bisnis, serta mengukur tingkat kepercayaan pelanggan terhadap keaslian produk (*Authenticity Trust Index*).

---

## Entitas & Ruang Lingkup Data

Dari dataset ratusan kategori produk Tokopedia, dilakukan seleksi terhadap 30 produk bervolume ulasan tertinggi hingga mengerucut pada 3 SKU produk dalam kategori tinta printer yang memiliki relasi toko dan tipe spesifik:

| Entitas Analisis | Peran Analisis | Deskripsi SKU Mentah (Marketplace) | Volume Ulasan |
| :--- | :--- | :--- | :--- |
| **Internal Store** | **Primary SKU** | `TINTA / CATRIDGE HP 678 BLACK / COLOR ORIGINAL...` | **~791 ulasan** |
| **Internal Store** | **Secondary SKU** | `TINTA / CATRIDGE HP 680 BLACK / COLOR ORIGINAL...` | **~1.312 ulasan** |
| **Market Benchmark** | **Competitor SKU** | `HP Ink Cartridge 678 Black / Tinta HP 678 hita...` | **~252 ulasan** |

### Peran Analisis
- **Main Product (HP 678):** Objek utama untuk perbandingan langsung (*head-to-head*) dengan tipe identik dari toko kompetitor.
- **Secondary Product (HP 680):** Pembanding varian produk lain dari toko internal yang sama.
- **Competitor Product (HP 678 Black):** Tolok ukur eksternal (*benchmark*) dari toko kompetitor.

---

## Struktur Direktori

```text
├── data/
│   └── tokopedia-product-reviews-2019.csv   # Dataset mentah ulasan Tokopedia
├── delivery/
│   └── presentation.ppsx                   # Slideshow presentasi proyek
├── images/                                 # Visualisasi hasil analisis
│   ├── wordcloud.png
│   ├── Unigram.png
│   ├── Bigram.png
│   ├── Trigram.png
│   ├── Quadgram.png
│   ├── aspek bisnis.png
│   ├── Trust Index.png
│   └── pain points.png
├── notebook/
│   └── main.ipynb                          # Jupyter Notebook berisi workflow analisis lengkap
└── README.md                               # Dokumentasi proyek
```

---

## Alur Kerja & Metodologi Analisis

```
┌─────────────────┐     ┌─────────────────────┐     ┌────────────────────────┐
│  Data Sourcing  │ ──> │ Text Preprocessing  │ ──> │  Exploratory & N-Gram  │
│ (Kaggle Dataset)│     │(Cleaning, Stopwords)│     │(Wordcloud, 1 to 4 Gram)│
└─────────────────┘     └─────────────────────┘     └────────────────────────┘
                                                                 │
                                                                 ▼
┌─────────────────┐     ┌─────────────────────┐     ┌────────────────────────┐
│ Strategic Biz   │ <── │  Pain Point & Risk  │ <── │ Aspect & Trust Index   │
│ Recommendations │     │     Extraction      │     │  (5 Pillars Analysis)  │
└─────────────────┘     └─────────────────────┘     └────────────────────────┘
```

1. **Text Preprocessing:**
   - *Case folding* (konversi huruf kecil).
   - Pembersihan noise teks: URL, mention (`@`), hashtag (`#`), karakter spesial, angka, dan spasi berlebih menggunakan *Regular Expressions (Regex)*.
   - *Stopword Removal*: Menggunakan *NLTK Indonesian stopwords* ditambah korpus stopword khusus domain e-commerce (seperti *"gan"*, *"om"*, *"thanks"*, *"toko"*, dll).

2. **Eksplorasi Kata (Word Cloud):**
   - Mengidentifikasi kata-kata paling sering muncul untuk mendapatkan gambaran umum sentimen ulasan.

3. **Analisis Frasa Berulang (N-Gram Analysis):**
   - Ekstraksi unigram, bigram, trigram, dan quadgram untuk mendeteksi pola kombinasi kata kunci kepuasan maupun komplain.

4. **Pemetaan Aspek Bisnis (Aspect-Based Sentiment):**
   - Mengelompokkan ulasan ke dalam **5 pilar operasional e-commerce**:
     - *Keaslian & Kualitas Produk*
     - *Pengemasan (Packaging)*
     - *Logistik & Pengiriman*
     - *Pelayanan Penjual (Admin Service)*
     - *Harga & Value*

5. **Indeks Kepercayaan Keaslian (*Authenticity Trust Index*):**
   - Menghitung rasio penyebutan kata kunci orisinalitas murni (*original*, *segel*, *hologram*, *asli* vs *palsu*, *kw*) terhadap total ulasan untuk mengevaluasi persepsi keaslian produk.

6. **Identifikasi Masalah Operasional (*Pain Points Extraction*):**
   - Mendeteksi kata pemicu keluhan (*trigger words*) seperti *lama*, *salah*, *rusak*, *bocor*, *penyok*, dll.

---

## Visualisasi & Temuan Utama

### 1. Eksplorasi Word Cloud
Visualisasi kata menunjukkan dominasi sentimen positif yang kuat pada ketiga produk. Kata-kata seperti *"bagus"*, *"sesuai"*, *"original"*, *"mantap"*, dan *"cepat"* menjadi sorotan utama ulasan pelanggan.

![Wordcloud Visualisasi](images/wordcloud.png)

---

### 2. Analisis Frasa N-Gram (Unigram, Bigram, Trigram, Quadgram)
- **Unigram:** Kata *cepat*, *barang*, dan *sesuai* secara konsisten menduduki peringkat teratas di ketiga produk. Kecepatan respon dan kesesuaian pesanan menjadi kunci utama kepuasan pembeli.
- **Bigram & Trigram:** Frasa seperti *"respon cepat"*, *"pengiriman cepat"*, dan *"barang sudah diterima"* menegaskan keunggulan toko internal pada layanan admin dan kecepatan proses pesanan dibandingkan kompetitor.

| Unigram Analysis | Bigram Analysis |
| :---: | :---: |
| ![Unigram](images/Unigram.png) | ![Bigram](images/Bigram.png) |

---

### 3. Distribusi 5 Aspek Bisnis
Toko internal unggul di **4 dari 5 pilar aspek operasional**:
- ✅ **Pengiriman & Logistik** (Unggul)
- ✅ **Pelayanan Penjual / Admin** (Unggul signifikan)
- ✅ **Pengemasan (Packaging)** (Unggul)
- ✅ **Kualitas & Keaslian** (Unggul secara umum)
- ⚠️ **Harga & Value:** Satu-satunya pilar di mana **kompetitor lebih unggul** dari toko internal.

![Distribusi Aspek Bisnis](images/aspek%20bisnis.png)

---

### 4. Analisis Kepercayaan Orisinalitas (*Trust Index*)
Ketika analisis keaslian dipisahkan dari kata-kata umum (*bagus*, *mantap*) dan difokuskan murni pada sinyal verifikasi (*original*, *segel*, *hologram* vs *kw*, *palsu*):
- **Main Product (HP 678):** `3.4%`
- **Secondary Product (HP 680):** `2.7%` *(di bawah kompetitor)*
- **Competitor (HP 678):** `3.2%`

> 💡 **Insight:** Meskipun sentimen kualitas produk tinggi, keyakinan pembeli terhadap keaslian fisik segel/orisinalitas pada produk internal (khususnya HP 680) masih memerlukan penguatan *trust trigger*.

![Trust Index](images/Trust%20Index.png)

---

### 5. Analisis Masalah Operasional (*Pain Points*)
- **Kendala Waktu Pengiriman (*Lama*):** Mencakup 40%–50% dari total komplain di seluruh produk, menuntut evaluasi performa ekspedisi partner.
- **Akurasi Pengiriman (*Salah*):** Menyumbang ~20% komplain pada toko internal, mengindikasikan perlunya perbaikan SOP ketelitian varian warna/tipe saat *packing*.
- **Kondisi Fisik Barang (*Penyok/Jelek*):** Menjadi keluhan yang lebih sering ditemukan pada ulasan kompetitor.

![Pain Points](images/pain%20points.png)

---

## 💡 Rekomendasi Strategi Bisnis

1. **Strategi Pricing & Bundling (Menutup Celah Kompetitor):**
   - Luncurkan paket bundling hemat (contoh: *1 Set Black + Color Cartridge*) atau voucher diskon berkala untuk merebut pangsa pasar yang sensitif terhadap harga.
2. **Edukasi & Peningkatan Trust Orisinalitas:**
   - Sisipkan kartu panduan *"Cara Verifikasi Segel Hologram Resmi HP"* di dalam paket pengiriman.
   - Cantumkan label *Garansi 100% Original Resmi* dan foto detail segel pabrik pada etalase produk Tokopedia.
3. **Peningkatan SOP Quality Control & Packing:**
   - Terapkan mekanisme *double-check barcode / varian* sebelum paket disegel guna meminimalisir kesalahan kirim varian (Black vs Color).
4. **Mitigasi Logistik & Evaluasi Kurir:**
   - Pantau *SLA* waktu *pickup* dan pengiriman dari masing-masing kurir ekspedisi untuk menurunkan komplain pengiriman lama.
5. **Pertahankan Keunggulan Layanan Pelanggan:**
   - Jaga responsivitas admin dan kecepatan pemrosesan pesanan yang terbukti menjadi pembeda (*differentiator*) utama dibandingkan toko kompetitor.

---

## Panduan Instalasi & Menjalankan Proyek

### 1. Kloning Repositori
```bash
git clone https://github.com/username-kamu/product-review-analysis.git
cd product-review-analysis
```

### 2. Buat & Aktifkan Virtual Environment (Opsional tapi Direkomendasikan)
```bash
# Windows
python -m venv venv
venv\Scripts\activate

# macOS/Linux
python3 -m venv venv
source venv/bin/activate
```

### 3. Instalasi Dependensi
```bash
pip install pandas numpy matplotlib seaborn wordcloud nltk
```

### 4. Jalankan Jupyter Notebook
```bash
jupyter notebook notebook/main.ipynb
```

---

## Stack Teknologi & Library

- **Bahasa Pemrograman:** Python 3.x
- **Data Manipulation:** `pandas`, `numpy`
- **Natural Language Processing (NLP):** `nltk`, `regex`
- **Data Visualization:** `matplotlib`, `seaborn`, `wordcloud`
- **Interactive Environment:** `Jupyter Notebook`

---

