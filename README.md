# LatexCompanion

Kumpulan templat, kode sumber, dan dokumentasi proyek berbasis LaTeX.

## Struktur Proyek
* `main.tex` — File utama dokumen LaTeX.
* `*.pdf` — Hasil kompilasi dokumen akhir.

## Cara Kompilasi
Proyek ini dapat dikompilasi menggunakan editor seperti **TeXstudio** atau langsung melalui terminal Linux:

```bash
pdflatex main.tex
```

*(Jika menggunakan indeks atau daftar pustaka, jalankan `makeindex` atau `bibtex` sebelum kompilasi ulang).*

## Persyaratan Sistem
* Distribusi TeX (seperti **TeX Live** di Linux).
* Paket pendukung standar (`babel`, `graphicx`, `booktabs`, `makeidx`, `csquotes`).
