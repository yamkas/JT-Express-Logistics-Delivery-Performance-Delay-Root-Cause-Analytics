# 1. Background & Business Problems

Perusahaan logistik menghadapi tantangan dalam menjaga **ketepatan waktu pengiriman** di tengah variasi jarak, berat paket, kondisi lalu lintas, cuaca, jenis layanan, serta kompleksitas jalur distribusi.

Berdasarkan dataset yang dianalisis, terdapat **500.000 data pengiriman** dengan 20 variabel yang mencakup karakteristik paket, rute pengiriman, kondisi perjalanan, jenis layanan, informasi kurir, biaya pengiriman, serta status keterlambatan.

Observasi awal menunjukkan bahwa sekitar **27% shipment tercatat berstatus `Terlambat`**, sehingga terdapat indikasi bahwa delivery reliability masih menjadi area yang perlu dievaluasi.

Salah satu pola yang terlihat adalah tingginya tingkat keterlambatan pada kondisi lalu lintas tertentu. Shipment dengan kondisi **`Macet Total` memiliki delay rate sekitar 46,9%**, sedangkan kondisi `Lancar` berada di sekitar **17,0%**.

Kondisi cuaca juga menunjukkan pola serupa. Shipment pada kondisi **`Hujan` dan `Badai` memiliki delay rate sekitar 40%**, sementara kondisi `Cerah` dan `Berawan` berada di sekitar 20%.

Temuan awal tersebut menunjukkan bahwa performa pengiriman tidak hanya berkaitan dengan karakteristik shipment, tetapi juga dengan **operational conditions sepanjang perjalanan**.

Untuk mendiagnosis permasalahan tersebut, digunakan pendekatan **Framework 5 Whys**.

### 🔎 5 Whys Analysis

**Why 1 — Mengapa sebagian shipment mengalami keterlambatan?**

> Karena perjalanan distribusi menghadapi kondisi operasional yang tidak ideal, terutama kemacetan lalu lintas dan cuaca buruk.

**Why 2 — Mengapa kondisi lalu lintas dan cuaca meningkatkan keterlambatan?**

> Karena kondisi seperti `Macet Total`, `Hujan`, dan `Badai` berpotensi memperlambat mobilitas kurir serta meningkatkan actual travel time.

**Why 3 — Mengapa shipment pada kondisi tersebut tidak mampu mempertahankan SLA?**

> Karena target waktu pengiriman harus menghadapi variabilitas operasional yang berbeda antar-rute dan kondisi perjalanan.

**Why 4 — Mengapa performa pengiriman antar-rute dapat berbeda?**

> Karena setiap shipment memiliki karakteristik berbeda, seperti jarak, jumlah transit, jenis layanan, jenis kurir, karakteristik paket, serta kondisi perjalanan.

**Why 5 — Akar Masalah Utama**

> Permasalahan utama bukan hanya keterlambatan individual, tetapi **belum optimalnya pengelolaan risiko operasional berdasarkan kondisi rute dan shipment**.

Dengan demikian, analisis difokuskan untuk menemukan **faktor yang paling berkaitan dengan keterlambatan, rute berisiko tinggi, serta peluang peningkatan delivery reliability**.

---

# 2. Business Questions

Analisis difokuskan untuk menjawab lima pertanyaan bisnis strategis berikut.

### BQ 1 — Delivery Performance

**Seberapa besar tingkat keterlambatan pengiriman dan bagaimana performanya berdasarkan jenis layanan J&T?**

**Metrik:**

* `Status_Keterlambatan`
* `Jenis_Layanan`
* `Waktu_Pickup`
* `Waktu_Dikirim`
* `Estimasi_Waktu_Tiba`

---

### BQ 2 — Root Cause Keterlambatan

**Seberapa besar keterkaitan kondisi lalu lintas dan cuaca dengan keterlambatan pengiriman?**

**Metrik:**

* `Kondisi_Lalu_Lintas`
* `Cuaca_Rute`
* `Status_Keterlambatan`
* `Waktu_Pickup`
* `Waktu_Dikirim`

---

### BQ 3 — Geographic & Route Performance

**Rute dan kombinasi kota asal–tujuan mana yang memiliki tingkat keterlambatan paling tinggi?**

**Metrik:**

* `Kota_Asal`
* `Kota_Tujuan`
* `Jarak_Pengiriman_KM`
* `Status_Keterlambatan`
* `Biaya_Pengiriman`

---

### BQ 4 — Shipment & Delivery Efficiency

**Bagaimana karakteristik paket dan kompleksitas proses distribusi berkaitan dengan performa pengiriman?**

**Metrik:**

* `Berat_Paket`
* `Dimensi_Paket`
* `Jumlah_Transit`
* `Jenis_Kurir`
* `Status_Keterlambatan`

---

### BQ 5 — Cost & Service Efficiency

**Bagaimana hubungan antara jarak, karakteristik shipment, biaya pengiriman, dan reliability layanan?**

**Metrik:**

* `Jarak_Pengiriman_KM`
* `Berat_Paket`
* `Biaya_Pengiriman`
* `Jenis_Layanan`
* `Status_Keterlambatan`

---

# 3. Stakeholder Identification

Hasil analisis dan dashboard ditujukan kepada stakeholder internal berikut:

### 👤 Head of Logistics & Operations

Menggunakan BQ 1 dan BQ 2 untuk mengevaluasi delivery performance serta mengidentifikasi faktor utama yang berkaitan dengan keterlambatan.

### 🗺️ Route Planning / Transportation Manager

Menggunakan BQ 3 untuk mengidentifikasi **high-risk routes**, menentukan prioritas monitoring, dan mengevaluasi kebutuhan optimalisasi jalur distribusi.

### 🚚 Fleet / Courier Operations Manager

Menggunakan BQ 4 untuk mengevaluasi kesesuaian jenis kurir atau kendaraan dengan karakteristik shipment dan kompleksitas perjalanan.

### 💰 Pricing / Commercial Manager

Menggunakan BQ 5 untuk mengevaluasi hubungan antara biaya pengiriman, jarak, dan service reliability.

### 🎧 Customer Experience / Service Quality Manager

Menggunakan indikator keterlambatan untuk mengidentifikasi area yang berpotensi menurunkan customer experience dan menentukan prioritas peningkatan SLA.

---

# 4. Scope of Work (SOW) & Data Selection

Untuk menjaga analisis tetap fokus dan menghindari **scope creep**, proyek dibatasi pada analisis performa operasional pengiriman.

Dataset terdiri dari:

| Dataset Attribute |                              Value |
| ----------------- | ---------------------------------: |
| Total Records     |                        **500,000** |
| Total Variables   |                             **20** |
| Dataset Type      |                          Synthetic |
| Analysis Type     | Descriptive & Diagnostic Analytics |
| Business Domain   |               Logistics & Delivery |

Analisis dikelompokkan ke dalam tiga area utama:

1. **Delivery Performance**
2. **Delay Root Cause**
3. **Cost & Operational Efficiency**

---

## 🟩 A. Scope of Variables Used

### 1. `Status_Keterlambatan`

Status akhir shipment:

* `Tepat Waktu`
* `Terlambat`

Digunakan sebagai **target utama** untuk mengukur delivery reliability.

### 2. `Jarak_Pengiriman_KM`

Jarak antara lokasi asal dan tujuan shipment.

Digunakan untuk menganalisis hubungan antara shipping distance, delivery performance, dan shipping cost.

### 3. `Berat_Paket`

Berat fisik shipment.

Digunakan untuk mengevaluasi apakah shipment dengan bobot tertentu memiliki karakteristik operasional yang berbeda.

### 4. `Dimensi_Paket`

Kategori ukuran shipment:

* Kecil
* Sedang
* Besar
* Sangat Besar

Digunakan untuk menganalisis hubungan karakteristik fisik shipment dengan delivery performance.

### 5. `Jenis_Layanan`

Jenis layanan pengiriman, seperti:

* Reguler
* Ekspres
* Sameday
* Kargo

Digunakan untuk membandingkan delivery reliability antar-service level.

### 6. `Kota_Asal`

Kota asal shipment.

Digunakan untuk geographic performance analysis.

### 7. `Kota_Tujuan`

Kota tujuan shipment.

Digunakan bersama `Kota_Asal` untuk membentuk route-level analysis.

### 8. `Waktu_Pickup`

Waktu ketika shipment diambil.

Digunakan untuk menghitung durasi proses pengiriman.

### 9. `Waktu_Dikirim`

Waktu shipment mulai dikirim.

Digunakan untuk mengevaluasi delivery duration.

### 10. `Estimasi_Waktu_Tiba`

Estimasi waktu kedatangan shipment.

Digunakan untuk mengevaluasi ketepatan waktu pengiriman dan SLA.

### 11. `Cuaca_Rute`

Kondisi cuaca selama perjalanan:

* Cerah
* Berawan
* Hujan
* Badai

Digunakan untuk menganalisis weather-related delivery risk.

### 12. `Kondisi_Lalu_Lintas`

Kondisi lalu lintas:

* Lancar
* Padat
* Macet Total

Digunakan sebagai variabel utama dalam delay root-cause analysis.

### 13. `Hari_Pengiriman`

Hari pengiriman shipment.

Digunakan untuk mengidentifikasi pola performa berdasarkan hari operasional.

### 14. `Jam_Pengiriman`

Jam pengiriman shipment.

Digunakan untuk menganalisis apakah waktu tertentu memiliki risiko keterlambatan yang lebih tinggi.

### 15. `Jenis_Kurir`

Jenis kendaraan atau kurir yang digunakan.

Digunakan untuk mengevaluasi performa delivery berdasarkan moda transportasi.

### 16. `Jumlah_Transit`

Jumlah titik transit yang dilewati shipment.

Digunakan untuk mengukur kompleksitas proses distribusi.

### 17. `Keterlambatan_Sebelumnya`

Indikator apakah shipment memiliki riwayat keterlambatan sebelumnya.

Digunakan sebagai variabel tambahan untuk mengevaluasi delivery risk.

### 18. `Status_Pelanggan`

Segmentasi pelanggan:

* Reguler
* Silver
* Gold
* Platinum

Digunakan untuk mengevaluasi perbedaan service performance berdasarkan customer segment.

### 19. `Biaya_Pengiriman`

Biaya yang dikenakan untuk shipment.

Digunakan dalam analisis cost efficiency dan hubungan antara biaya, jarak, dan reliability.

### 20. `ID_Pengiriman`

Unique identifier setiap shipment.

Tidak digunakan sebagai variabel analitis, tetapi digunakan untuk memastikan setiap shipment dapat ditelusuri secara individual.

---

## 🟥 B. Out of Scope

### No Real-Time Monitoring

Analisis menggunakan dataset statis (*snapshot dataset*).

Dashboard tidak terhubung dengan sistem tracking J&T secara real-time sehingga:

* Live shipment location
* Live ETA
* Real-time tracking status

tidak termasuk dalam proyek.

### No Customer Sentiment Analysis

Dataset tidak menyediakan teks ulasan pelanggan sehingga analisis sentiment atau NLP terhadap customer complaints berada di luar scope.

### No Internal Financial Analysis

`Biaya_Pengiriman` digunakan untuk analisis shipping cost, tetapi proyek tidak menghitung:

* Net Profit
* Gross Margin
* COGS
* Operational Expense
* Courier Salary
* Warehouse Cost

### No Advanced Predictive Modeling

Fokus proyek dibatasi pada:

* **Descriptive Analytics**
* **Diagnostic Analytics**

Model seperti:

* Predictive Delay Model
* ETA Prediction
* Machine Learning Classification
* Route Optimization Algorithm

berada di luar scope utama proyek.

---

# 5. KPI Utama Bisnis & Target Sukses

> **Note:** Target berikut merupakan *proposed business benchmarks* untuk kebutuhan analisis portofolio, bukan target resmi J&T.

| Business Question                        | KPI                                          | Target / Success Criteria                                                                                       |
| ---------------------------------------- | -------------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| **BQ 1: Delivery Performance**           | **On-Time Delivery Rate (OTD)**              | Mempertahankan tingkat pengiriman tepat waktu **≥ 90%** sebagai benchmark operasional.                          |
| **BQ 2: Root Cause Keterlambatan**       | **Delay Rate by Traffic & Weather**          | Mengidentifikasi kondisi dengan **delay rate ≥ 35%** sebagai high-risk operational condition.                   |
| **BQ 3: Geographic & Route Performance** | **Route Delay Rate**                         | Mengidentifikasi rute dengan delay rate **≥ 30%** sebagai prioritas evaluasi operasional.                       |
| **BQ 4: Shipment & Delivery Efficiency** | **Delivery Reliability by Shipment Profile** | Mengidentifikasi kelompok shipment atau kurir dengan delay rate konsisten **>30%** untuk evaluasi lebih lanjut. |
| **BQ 5: Cost & Service Efficiency**      | **Cost per KM & OTD**                        | Mengidentifikasi kombinasi layanan yang mampu mempertahankan **OTD ≥90%** dengan biaya pengiriman yang efisien. |

