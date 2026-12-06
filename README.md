<p align="center">
  <img src="https://raw.githubusercontent.com/adindaadeliafutri6-gif/jejak-tumbuh/main/jejak%20tumbuh%20(2).jpeg" alt="Logo JEJAK TUMBUH" width="220"/>
</p>

<h1 align="center">JEJAK TUMBUH</h1>
<h3 align="center">Aplikasi Web Posyandu Digital</h3>

<p align="center">
  Pencatatan tumbuh kembang balita berstandar WHO dan skrining risiko ibu hamil berstandar Kemenkes RI
</p>

---

## Tentang Proyek

JEJAK TUMBUH merupakan platform Posyandu Digital yang membantu kader dalam mencatat pemeriksaan balita dan ibu hamil, serta membantu orang tua dan ibu hamil memantau kondisi kesehatan secara mandiri.

Aplikasi ini dikembangkan sebagai proyek akhir mata kuliah pada Program Studi Sains Data, dengan tema antarmuka Cream Mocha.

---

## Link Web

Link Web JEJAK TUMBUH: 

---

## Pengembang

| No | Nama | NIM |
|:---:|---|:---:|
| 1 | Adinda Adelia Futri | 52250055 |
| 2 | Angelica Florentina | 52250064 |
| 3 | Kayla Aprilia | 52250057 |
| 4 | Adinda Maiza Isfahani | — |
| 5 | Naifah Edri Arta | — |

---

## Informasi Akademik

| Keterangan | Detail |
|---|---|
| Dosen Pengampu | Dr. Andi Pujo Rahadi, S.T., M.Sc. |
| Institusi | Institut Teknologi Sains Bandung |
| Program Studi | Sains Data |
| Fakultas | Fakultas Teknik dan Desain (FTD) |

---

## Fitur Utama

1. **Antarmuka Cream Mocha**: Tampilan konsisten pada versi Flask maupun Streamlit.
2. **Sidebar Interaktif**: Menu menyempit saat tidak aktif dan melebar saat disorot kursor. Menu menyesuaikan peran pengguna serta responsif pada perangkat seluler.
3. **Landing Page Tiga Tahap**: Pengenalan aplikasi, tata cara penggunaan, dan autentikasi dengan akun demo.
4. **Pemeriksaan Balita**: Input BB, TB, LK, vitamin A, dan imunisasi, dengan kalkulasi z-score WHO (BB/U dan TB/U) serta klasifikasi status gizi secara otomatis.
5. **Pemeriksaan Ibu Hamil**: Input usia kehamilan, LILA, tekanan darah, Hb, TFU, DJJ, dan tablet Fe, dengan skrining risiko maternal sesuai Kemenkes.
6. **Laporan dan Ekspor**: Rekap bulanan dengan filter periode, ekspor Excel (.xlsx) multi-sheet, dan PDF resmi lengkap dengan kop surat dan lembar pengesahan.
7. **Dashboard Orang Tua dan Ibu Hamil**: Kurva pertumbuhan KMS digital, riwayat penimbangan, buku KIA digital, kalender kunjungan, serta panduan MP-ASI dan tanda bahaya kehamilan.

---

## Teknologi

| Kategori | Teknologi |
|---|---|
| Backend | Python, Flask (Blueprints) |
| Antarmuka alternatif | Streamlit |
| Basis data | Supabase (PostgreSQL) |
| Visualisasi | Plotly |
| Pengolahan data | Pandas, NumPy |
| Ekspor dokumen | openpyxl (Excel), ReportLab (PDF) |
| Frontend | HTML, CSS, JavaScript |

---

## Struktur Proyek

```text
JEJAK_TUMBUH/
├── app.py                  # Aplikasi Flask dan route HTTP
├── run.py                  # Launcher Flask
├── app_streamlit.py        # Entry point Streamlit
├── config.py               # Konfigurasi aplikasi
├── backend/                # Decorator dan route (auth, kader, peserta, shared)
├── database/               # Koneksi Supabase dan akses data
├── services/               # Kalkulasi gizi, dashboard, laporan, ekspor
├── frontend/
│   ├── templates/          # Halaman HTML
│   ├── static/             # CSS, JavaScript, dan gambar
│   └── components/         # Komponen antarmuka
├── data/                   # Data CSV contoh
├── tests/                  # Pengujian unit dan route
├── tools/                  # Utilitas koneksi dan pengelolaan data
└── docs/                   # Dokumentasi instalasi dan penggunaan
```

---

## Akun Demo untuk Penguji

| Peran | Username | Password | Akses |
|---|---|---|---|
| Kader Posyandu | kader1 | kader123 | Dashboard posyandu, entri pemeriksaan, manajemen peserta, ekspor laporan |
| Orang Tua Balita | ort001 | demo123 | Dashboard tumbuh kembang, kurva KMS, riwayat penimbangan, edukasi MP-ASI |
| Ibu Hamil | ibu001 | demo123 | Dashboard kehamilan, buku KIA digital, riwayat ANC, tips kehamilan |

Pada halaman landing, pilih salah satu kartu peran untuk langsung masuk ke dashboard.

---

## Cara Menjalankan Secara Lokal

1. Masuk ke folder proyek.
   ```bash
   cd JEJAK_TUMBUH
   ```

2. Siapkan lingkungan virtual dan dependensi.
   ```bash
   python -m venv .venv
   .venv\Scripts\activate
   pip install -r requirements.txt
   ```

3. Atur konfigurasi. Salin `.env.example` menjadi `.env`, lalu isi `SUPABASE_URL`, `SUPABASE_KEY` (gunakan anon/publishable key, bukan service_role), dan `SECRET_KEY`. Tanpa kredensial Supabase, aplikasi dapat berjalan menggunakan data CSV lokal.

4. Jalankan aplikasi.
   ```bash
   python run.py
   ```
   Alternatif: `python app.py`

5. Buka di browser pada alamat berikut.
   ```text
   http://127.0.0.1:5000
   ```

---

## Pengujian

Jalankan dari folder `JEJAK_TUMBUH` dengan mode UTF-8:

```bash
python -X utf8 -m unittest tests.test_requested_fixes -v
python -X utf8 tests/test_web_app.py
python -X utf8 tests/test_suite.py
```

Pengujian mencakup route, autentikasi, formulir pemeriksaan, serta ekspor PDF dan Excel menggunakan fixture terisolasi. Pengujian ini belum memverifikasi kredensial Supabase produksi, kebijakan RLS, maupun tampilan pada browser dan perangkat nyata.

---

## Dokumentasi Lanjutan

Panduan instalasi dan penggunaan lengkap tersedia pada [docs/INSTALASI_DAN_PENGGUNAAN.md](docs/INSTALASI_DAN_PENGGUNAAN.md).

---

<p align="center">
  Sains Data · Institut Teknologi Sains Bandung · 2026
</p>
