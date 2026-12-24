# CekTeks AI — Pengecek Plagiat, Deteksi AI & Humanizer

Aplikasi web sederhana dan responsif (mobile & desktop) untuk menganalisis tingkat plagiat dan indikasi tulisan AI dalam persentase (%), lengkap dengan fitur **Humanize AI** serta dukungan unggah dokumen **PDF, Word, dan Excel**.

## ✨ Fitur Utama
- **Cek Tingkat Plagiat & Indikasi AI (%)**: Menampilkan skor persentase dalam bentuk grafik lingkaran (*circular gauge*) beserta ringkasan analisis.
- **Humanize AI**: Menulis ulang teks agar terdengar lebih natural, mengalir, dan lolos deteksi AI.
- **Unggah & Ekstraksi Dokumen Otomatis**: Mendukung fitur *drag & drop* maupun pemilihan file:
  - PDF (`.pdf`)
  - Word (`.docx`)
  - Excel (`.xlsx`, `.xls`, `.csv`)
- **Indikator Real-time**: Menghitung jumlah kata dan karakter secara langsung.
- **Responsif**: Tampilan otomatis menyesuaikan layar smartphone (1 kolom) dan desktop (2 kolom).

## 🛠️ Teknologi yang Digunakan
- **HTML5, CSS3 & JavaScript (Vanilla)**
- **[pdf.js](https://mozilla.github.io/pdf.js/)** — Ekstraksi teks dari file PDF
- **[mammoth.js](https://github.com/mwilliamson/mammoth.js)** — Ekstraksi teks dari file Word (`.docx`)
- **[SheetJS (xlsx)](https://sheetjs.com/)** — Ekstraksi teks dari file Excel (`.xlsx`, `.xls`, `.csv`)
- **Gemini API** — Mesin analisis dan *humanize* teks

## 🚀 Cara Menjalankan Secara Lokal
1. *Clone* repository ini:
   ```bash
   git clone [https://github.com/username-anda/cekteks-ai.git](https://github.com/username-anda/cekteks-ai.git)
