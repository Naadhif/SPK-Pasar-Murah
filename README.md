<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0e6b66,100:4fc3bb&height=180&section=header&text=SPK%20Pasar%20Murah&fontSize=45&fontColor=ffffff&animation=fadeIn&fontAlignY=40&desc=Prioritas%20Wilayah%20dengan%20K-Means%2C%20SAW%20%26%20TOPSIS&descAlignY=62&descSize=18" width="100%"/>

<a href="#"><img src="https://readme-typing-svg.demolab.com?font=Georgia&size=20&duration=2800&pause=900&color=0E6B66&center=true&vCenter=true&width=700&lines=Sistem+Pendukung+Keputusan+(SPK);Prioritas+Penerima+Program+Pasar+Murah;K-Means+%7C+SAW+%7C+TOPSIS;38+Provinsi+%E2%80%A2+514+Kabupaten%2FKota" alt="Typing SVG"/></a>

<br/>

![Python](https://img.shields.io/badge/Python-3.9%2B-0e6b66?style=for-the-badge&logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-f37626?style=for-the-badge&logo=jupyter&logoColor=white)
![HTML5](https://img.shields.io/badge/Dashboard-HTML%2FJS-c9791b?style=for-the-badge&logo=html5&logoColor=white)
![License](https://img.shields.io/badge/Lisensi-MIT-4fc3bb?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Aktif-1a7f4b?style=for-the-badge)

</div>

## 📌 Tentang Proyek

**SPK Pasar Murah** adalah Sistem Pendukung Keputusan untuk menentukan **wilayah prioritas penerima program pasar murah** di Indonesia, berdasarkan indikator sosial‑ekonomi (kemiskinan, PDRB, harapan hidup, rata‑rata lama sekolah, pengeluaran per kapita, dan tingkat partisipasi angkatan kerja).

Proyek ini memadukan tiga pendekatan:

| Komponen | Peran |
|---|---|
| 🧩 **K-Means Clustering** | Memberi profil/label kelompok wilayah (Prioritas Tinggi / Sedang / Rendah) — bersifat informatif, tidak menyaring alternatif |
| ⚖️ **SAW** (*Simple Additive Weighting*) | Menghitung skor kerentanan tiap wilayah dari seluruh kriteria berbobot |
| 🎯 **TOPSIS** | Menghitung kedekatan tiap wilayah terhadap solusi ideal, sebagai pembanding/validasi SAW |

Hasil akhir berupa **skor kompromi** `CS = α·SAW + (1−α)·TOPSIS` yang dapat diatur bobotnya secara interaktif lewat dashboard web.

> 📄 Berdasarkan penelitian *Muhammad Naadhif Ihdar* & *Febry Aulia Utami Ahmad* — Jurusan Teknik Komputer dan Informatika, Universitas Negeri Makassar. Dipublikasikan di **Jurnal SNATI Vol. 3 No. 2 (2024)**.

---

## 🎬 Alur Sistem

<div align="center">
<img src="./assets/pipeline-flow.svg" alt="Alur kerja sistem (animasi)" width="100%"/>
</div>

```mermaid
flowchart LR
    A[Dataset CSV<br/>514 kab/kota] --> B[Cleaning & Winsorization IQR]
    B --> C[Agregasi ke 38 Provinsi]
    C --> D[Min-Max Normalization]
    D --> E[K-Means++<br/>Elbow & Silhouette]
    D --> F[SAW]
    D --> G[TOPSIS]
    F --> H[Skor Kompromi CS]
    G --> H
    E -.label profil.-> H
    H --> I[Dashboard Interaktif]
```

---

## ✨ Fitur Utama

- 🧹 **Pembersihan data otomatis** — penanganan duplikat, nilai hilang (median), dan outlier (deteksi IQR + winsorization)
- 🗺️ **Agregasi kabupaten/kota → provinsi** (514 baris → 38 provinsi)
- 📈 **Evaluasi jumlah klaster** otomatis via *Elbow Method* dan *Silhouette Score*
- 🏷️ **Pelabelan klaster** (Prioritas Tinggi/Sedang/Rendah) tanpa menghilangkan alternatif ranking
- ⚖️ **Perankingan ganda SAW & TOPSIS** untuk seluruh 38 provinsi, dengan uji korelasi **Spearman**
- 🎚️ **Uji sensitivitas bobot α** (0–1) untuk melihat kestabilan peringkat
- 🖥️ **Dashboard web interaktif** — unggah data sendiri (CSV/TSV/XLSX), geser bobot kriteria secara *real-time*, dan lihat perubahan peringkat seketika
- 📤 **Ekspor hasil** ke Excel (`.xlsx`) dan CSV, siap dipakai untuk laporan

---

## 🗂️ Struktur Proyek

```
spk-pasar-murah/
├── App.ipynb                          # Notebook analisis lengkap (cleaning → clustering → ranking → ekspor)
├── index.html                         # Dashboard web interaktif (SAW & TOPSIS), 100% client-side
├── 2024socio_economic_indonesia.csv   # Dataset indikator sosial-ekonomi per kabupaten/kota
├── requirements.txt                   # Daftar pustaka Python yang dibutuhkan notebook
├── assets/
│   └── pipeline-flow.svg              # Diagram alur sistem (animasi)
└── README.md
```

---

## 📊 Tentang Dataset

File `2024socio_economic_indonesia.csv` berisi **514 baris** (tingkat kabupaten/kota) dengan kolom berikut:

| Kolom | Keterangan | Arah kerentanan |
|---|---|---|
| `province` | Nama provinsi | — |
| `cities_reg` | Nama kabupaten/kota | — |
| `poor_percentage` | Persentase penduduk miskin | semakin tinggi → semakin rentan |
| `reg_gdp` | PDRB regional | semakin rendah → semakin rentan |
| `life_expc_male` / `life_expc_female` | Harapan hidup laki-laki/perempuan | semakin rendah → semakin rentan |
| `avg_school_time` | Rata-rata lama sekolah | semakin rendah → semakin rentan |
| `exp_percap` | Pengeluaran per kapita | semakin rendah → semakin rentan |
| `labor_force_male` / `labor_force_female` | Tingkat partisipasi angkatan kerja | semakin rendah → semakin rentan |

> Dashboard web juga menerima dataset Anda sendiri selama formatnya sama: kolom pertama nama wilayah, kolom-kolom berikutnya berupa angka indikator.

---

## 🚀 Instalasi & Menjalankan

### A. Notebook Analisis (`App.ipynb`)

**Prasyarat:** Python 3.9+ dan `pip` sudah terpasang.

1. **Clone / unduh proyek ini**
   ```bash
   git clone https://github.com/username/spk-pasar-murah.git
   cd spk-pasar-murah
   ```

2. **(Opsional, disarankan) Buat virtual environment**
   ```bash
   python -m venv venv
   source venv/bin/activate      # Windows: venv\Scripts\activate
   ```

3. **Pasang dependensi**
   ```bash
   pip install -r requirements.txt
   ```

4. **Jalankan Jupyter Notebook**
   ```bash
   jupyter notebook App.ipynb
   ```
   Pastikan `2024socio_economic_indonesia.csv` berada di folder yang sama, lalu jalankan seluruh sel (**Run All**). Hasil otomatis diekspor sebagai `ranking_akhir.csv`, `hasil_cluster_provinsi.csv`, `hasil_sensitivitas_alpha.csv`, dan workbook Excel.

   > 💡 Bisa juga dijalankan langsung di **Google Colab** — jika CSV belum ada di direktori kerja, notebook akan otomatis meminta Anda mengunggahnya.

### B. Dashboard Web (`index.html`)

Dashboard bersifat **statis dan 100% berjalan di browser** (tanpa backend/database), jadi instalasinya sangat ringan:

- **Cara tercepat** — klik dua kali `index.html` untuk membukanya langsung di browser.
- **Disarankan (agar unggah file berjalan mulus)** — jalankan server lokal sederhana:
  ```bash
  python -m http.server 8000
  ```
  lalu buka `http://localhost:8000/index.html`.

**Cara memakai dashboard:**
1. Klik **"Pilih file"** untuk mengunggah dataset (CSV/TSV/XLSX), atau klik **"Pakai contoh data"**.
2. Atur **bobot tiap kriteria** lewat slider (total otomatis dijaga 100%), serta bobot **α** (keseimbangan SAW vs TOPSIS).
3. Lihat hasil pada tab **Dashboard**, **Peringkat**, dan **Data & K-Means** — semua terhitung ulang secara instan setiap slider digeser.

---

## 🧮 Ringkasan Metodologi

1. **Cleaning** — buang baris tanpa identitas wilayah & duplikat, isi nilai hilang dengan median.
2. **Outlier handling** — deteksi IQR, lalu *winsorization* (clip ke batas bawah/atas).
3. **Agregasi** — rata-rata per provinsi (514 kab/kota → 38 provinsi).
4. **Normalisasi Min-Max** — menyamakan skala seluruh indikator ke 0–1, lalu mengorientasikan seluruhnya sebagai "kerentanan" (semakin besar = semakin rentan).
5. **K-Means++** — dievaluasi dengan *Elbow Method* & *Silhouette Score*, final `K = 3` untuk pelabelan profil (tidak menyaring alternatif).
6. **SAW** — skor = Σ(bobot × nilai kerentanan), peringkat 1 = skor tertinggi.
7. **TOPSIS** — normalisasi vektor → pembobotan → jarak ke solusi ideal positif/negatif → `CC = D⁻ / (D⁺ + D⁻)`.
8. **Validasi** — korelasi **Spearman** antara peringkat SAW dan TOPSIS untuk mengukur keselarasan kedua metode.
9. **Skor kompromi & sensitivitas** — `CS = α·SAW_norm + (1−α)·CC_norm`, diuji untuk `α = 0 … 1`.

---

## 📤 Output yang Dihasilkan

| File | Isi |
|---|---|
| `ranking_akhir.csv` | Peringkat akhir 38 provinsi lengkap dengan skor SAW, TOPSIS, dan skor kompromi |
| `hasil_cluster_provinsi.csv` | Hasil klasterisasi K-Means per provinsi |
| `hasil_sensitivitas_alpha.csv` | Perubahan skor/peringkat untuk tiap nilai α |
| Workbook Excel (`.xlsx`) | Gabungan seluruh sheet di atas untuk pelaporan |

---

## 🤝 Kontribusi

Kontribusi sangat terbuka!

1. Fork repositori ini
2. Buat branch baru (`git checkout -b fitur-baru`)
3. Commit perubahan (`git commit -m 'Menambahkan fitur X'`)
4. Push ke branch (`git push origin fitur-baru`)
5. Buka Pull Request

---

## 📚 Sitasi

Jika proyek ini membantu riset Anda, mohon sertakan sitasi berikut:

```
Ihdar, M. N., & Ahmad, F. A. U. (2024). Sistem Pendukung Keputusan Prioritas Penerima
Pasar Murah Menggunakan Metode SAW dan TOPSIS. Jurnal SNATI, 3(2).
Jurusan Teknik Komputer dan Informatika, Universitas Negeri Makassar.
```

## 📄 Lisensi

Didistribusikan di bawah lisensi **MIT**. Lihat berkas `LICENSE` untuk detail lengkap.

<div align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:4fc3bb,100:0e6b66&height=120&section=footer"/>
</div>
