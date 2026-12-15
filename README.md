# LatexCompanion

Repositori kode sumber dan templat penyusunan buku atau dokumen terstruktur berbasis LaTeX.

## Struktur Direktori
```text
LatexCompanion/
├── chapters/    # File konten bab-bab dokumen (.tex)
├── config/      # Konfigurasi paket, gaya halaman, dan makro kustom
├── figures/     # Aset gambar dan ilustrasi dokumen
├── main.tex     # File utama untuk menggabungkan seluruh bab dan konfigurasi
└── main.pdf     # Dokumen akhir hasil kompilasi
```

## Cara Kompilasi
Gunakan editor seperti **TeXstudio** atau kompilasi langsung melalui terminal menggunakan `latexmk` agar daftar isi dan indeks (`makeidx`) terproses otomatis:

```bash
latexmk -pdf main.tex
```

*(Alternatif manual: jalankan `pdflatex main.tex`, diikuti `makeindex main.idx`, lalu `pdflatex main.tex` kembali).*

## Persyaratan Sistem
* Distribusi TeX (seperti **TeX Live** di Linux).
* Paket standar LaTeX (`babel`, `graphicx`, `booktabs`, `makeidx`, `csquotes`).
#