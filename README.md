# Santapan Nusantara Retail
### Customer Personality Analysis & BI Dashboard

![R](https://img.shields.io/badge/R-4.3+-276DC3?style=flat-square)
![Shiny](https://img.shields.io/badge/Shiny-bslib-0d6efd?style=flat-square)
![Analysis](https://img.shields.io/badge/Framework-Marketing_4P-2E7D32?style=flat-square)
[![License](https://img.shields.io/badge/License-See_LICENSE-6c757d?style=flat-square)](LICENSE)

Aplikasi *Business Intelligence* berbasis **R Shiny** untuk mengeksplorasi perilaku pelanggan, mengevaluasi bauran pemasaran **4P (People, Product, Promotion, Place)**, memetakan segmentasi, dan memantau kualitas data secara interaktif. Proyek analisis *end-to-end* ini disusun untuk studi kasus **PT Santapan Nusantara Retail** (skema Uji Kompetensi Data Analyst).

**[Buka Dashboard Interaktif](https://rahmadazmy.shinyapps.io/retail-marketing-4p-analytics-bnsp-project/)** · **[Laporan EDA (HTML)](https://rahzmy.github.io/retail-marketing-4p-analytics/)** · **[Laporan Analisis (PDF)](docs/Laporan%20Hasil%20Analisis%20Data%20-%20Customer%20Personality%20Analysis.pdf)**

---

**Daftar isi:** [Latar Belakang](#latar-belakang) · [Temuan & Rekomendasi](#temuan--rekomendasi) · [Fitur](#fitur-dashboard) · [Metodologi](#metodologi) · [Dataset](#dataset) · [Instalasi](#menjalankan-secara-lokal)

## Latar Belakang

Tanpa segmentasi yang jelas, anggaran promosi berisiko menyasar pelanggan yang kurang responsif. Proyek ini menjembatani proses dari audit data mentah hingga *insight* strategis mengenai demografi, preferensi produk, respons promosi, dan kanal belanja.

## Temuan & Rekomendasi

| Prioritas | Segmen | Temuan | Tindakan | Kanal | Target KPI |
|:---:|---|---|---|---|---|
| **P1** | VIP High-Spenders & Affluent Family | Mendominasi *revenue*, dengan preferensi pada `Wines` dan `MeatProducts` | Program *VIP Wine & Gourmet Club* dengan *bundling* tanpa diskon massal | Katalog, Toko Fisik | Retensi VIP ≥ 90% dan AOV naik 10–15% dalam 2 kuartal |
| **P2** | Budget / Deal-Oriented | Kunjungan web tinggi berkorelasi dengan pembelian diskon, bukan nilai belanja besar | *Minimum-spend bundle* dan *retargeting* pengunjung > 5×/bulan | Website, CRM | Konversi web naik 15–20% dalam 3 bulan |
| **P3** | Potential / Under-Monetized | Median belanja responden kampanye hampir 3× non-responden, tetapi kampanye seragam kurang efisien | *A/B testing* per segmen dengan pencatatan biaya per kontak | Omnichannel | Efisiensi biaya promosi hingga 25% dan *acceptance rate* naik ≥ 20% |

*Temuan bersifat korelasional. Target KPI adalah sasaran yang diusulkan, bukan hasil yang sudah dicapai.*

## Fitur Dashboard

| Menu | Fungsi |
|---|---|
| **Ringkasan 4P** | KPI utama (total pelanggan, median income, total belanja 2 tahun, *response rate*) dan ikhtisar 4P |
| **PB1: People** | Belanja menurut pendapatan, tanggungan anak, pendidikan, status pernikahan, dan usia |
| **PB2 & PB3: Product & Promo** | Kontribusi kategori produk, *acceptance rate* kampanye, responden vs non-responden, sensitivitas diskon |
| **PB4 & PB5: Place & Digital** | Perbandingan kanal (toko, web, katalog) dan hubungan kunjungan web dengan pembelian |
| **Segmentasi Bisnis** | Pangsa populasi vs *revenue*, proporsi produk, dan transaksi per kanal |
| **Insight & Rekomendasi** | Sintesis temuan, evaluasi korelasi vs kausalitas (*confounder*), dan rencana aksi |
| **PB6: Kualitas Data** | Audit dataset aktif, *Data Cleaning Log*, dan pratinjau data bersih |

**Filter global:** pendidikan, status pernikahan, tanggungan anak, rentang *income*, *recency*, respons kampanye, dan segmen. Tersedia tombol **Reset Filter** dan **Unduh CSV**. Seluruh visualisasi diperbarui secara dinamis.

## Metodologi

```mermaid
flowchart LR
    A[Data mentah] --> B[Audit dan cleaning] --> C[EDA 4P] --> D[Segmentasi] --> E[Dashboard dan rekomendasi]
```

### Pertanyaan Bisnis

| Kode | Fokus | Variabel utama |
|---|---|---|
| `PB1` | Profil demografi dengan nilai belanja tertinggi | `Year_Birth`, `Education`, `Marital_Status`, `Income`, `Kidhome`, `Teenhome` |
| `PB2` | Kategori produk penggerak pendapatan | `MntWines` sampai `MntGoldProds` |
| `PB3` | Penerimaan kampanye dan pengaruh diskon | `AcceptedCmp1`–`5`, `Response`, `NumDealsPurchases` |
| `PB4` | Volume dan nilai belanja per kanal | `NumStorePurchases`, `NumWebPurchases`, `NumCatalogPurchases` |
| `PB5` | Pola kunjungan website per kelompok pendapatan | `NumWebVisitsMonth` |
| `PB6` | Kualitas data | Seluruh kolom |

### Aturan Segmentasi

Segmentasi memakai median `Income`, median `Total_Spending`, dan `Total_Children`.

| Segmen | Belanja | Kriteria tambahan |
|---|---|---|
| **VIP High-Spenders** | ≥ median | Tanpa anak (`Total_Children == 0`) |
| **Affluent Family** | ≥ median | Memiliki anak (`Total_Children > 0`) |
| **Potential / Under-Monetized** | < median | *Income* ≥ median |
| **Budget / Deal-Oriented** | < median | *Income* < median |

Kelompok *income* rendah, menengah, dan tinggi memakai kuantil dari dataset penuh agar konsisten saat filter berubah.

## Dataset

**2.240 pelanggan unik**, setelah 2 baris duplikat dihapus dari 2.242 baris mentah.

| Kelompok | Variabel |
|---|---|
| Demografi | `ID`, `Year_Birth`, `Education`, `Marital_Status`, `Income`, `Kidhome`, `Teenhome`, `Dt_Customer`, `Recency` |
| Belanja produk (2 tahun) | `MntWines`, `MntFruits`, `MntMeatProducts`, `MntFishProducts`, `MntSweetProducts`, `MntGoldProds` |
| Kanal dan diskon | `NumDealsPurchases`, `NumWebPurchases`, `NumCatalogPurchases`, `NumStorePurchases`, `NumWebVisitsMonth` |
| Respons | `AcceptedCmp1`–`AcceptedCmp5`, `Response`, `Complain` |

**Pembersihan data:**
- `Education` diseragamkan (*Title Case*). Pada `Marital_Status`, `Alone` menjadi `Single`, sedangkan `Absurd` dan `YOLO` menjadi `Other`.
- *Income* ekstrem (≥ 200.000) dan usia tidak valid (< 18 atau > 100) ditangani agar tidak mendistorsi statistik.

Aplikasi membaca `marketing_campaign_prepared.csv` atau `marketing_campaign_clean.csv` di folder `output/`, dan beralih ke `marketing_campaign_peserta.csv` bila belum tersedia.

## Teknologi

| Kebutuhan | Paket R |
|---|---|
| Aplikasi dan antarmuka | `shiny`, `bslib`, `DT` |
| Pengolahan data | `dplyr`, `tidyr`, `tibble`, `readr`, `stringr`, `lubridate` |
| Visualisasi | `ggplot2`, `scales` |

## Menjalankan Secara Lokal

Prasyarat: **R 4.3+** (disarankan) dan RStudio.

```bash
git clone https://github.com/rahmadazmy/retail-marketing-4p-analytics-bnsp-project.git
cd retail-marketing-4p-analytics-bnsp-project
```

```r
packages <- c("shiny", "bslib", "dplyr", "tidyr", "ggplot2", "stringr",
              "tibble", "readr", "scales", "lubridate", "DT", "rmarkdown")
to_install <- setdiff(packages, rownames(installed.packages()))
if (length(to_install) > 0) install.packages(to_install)

# Opsional: buat ulang data bersih dan laporan
rmarkdown::render("eda_data_cleaning.Rmd")

# Jalankan dashboard
shiny::runApp("app.R")
```

## Struktur Repositori

```text
├── app.R                              # Dashboard R Shiny
├── eda_data_cleaning.Rmd              # Audit, cleaning, EDA, segmentasi
├── eda_data_cleaning.html             # Hasil render laporan
├── marketing_campaign_peserta.csv     # Dataset utama
├── output/                            # Data bersih, log audit, grafik
├── docs/                              # Laporan (PDF) dan presentasi (PPTX)
├── LICENSE
└── README.md
```

## Penulis

**Rahmad Azmy Rizkiyansyah D.**  
Program Studi Statistika, FMIPA, Universitas Negeri Jakarta
